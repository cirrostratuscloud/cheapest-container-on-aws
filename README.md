# cheapest-container-on-aws

How cheap can an always-on, publicly-reachable container be on AWS? This is the
answer: an App Runner-ish stack with usage-based billing and no always-on
infrastructure tax. Runs a public nginx image, so there's nothing to build.

```
API Gateway HTTP API  (per-request)
  └─ VPC Link  (no NLB, no hourly fee on HTTP APIs)
       └─ Cloud Map service  (ECS service discovery, SRV records)
            └─ Fargate task, ARM64 + Spot, in a private DUAL-STACK subnet
                 ├─ egress over IPv6 only (egress-only IGW) — image pull, etc.
                 └─ private IPv4 (no internet route), used ONLY for the in-VPC VPC Link hop
```

**No NAT gateway. No load balancer. No PrivateLink interface endpoints.** The only
recurring costs are Fargate vCPU/memory-seconds and per-request API Gateway charges.

The task runs on **ARM64 (Graviton) + Fargate Spot** for the cheapest possible
always-on container. At the minimum size (0.25 vCPU / 0.5 GB) that's **~$2.71/mo**
regardless of traffic. See [COST.md](./COST.md) — the running site serves the same
breakdown at `/` (custom page injected via the container command; see `site/index.html`).
Toggle with the `cpu_architecture` and `use_spot` variables.

## The core trick: dual-stack subnet, IPv6-only egress

The goal is App Runner economics: pay for CPU/memory and per-request, with no
always-on NAT gateway (~$32/mo) or load balancer (~$16/mo). Getting there took
working around two hard AWS limits, both discovered the hard way:

1. **API Gateway's Cloud Map integration only resolves IPv4 targets.** An
   IPv6-only task registers only `AWS_INSTANCE_IPV6`, so `DiscoverInstances`
   returns "No target endpoints found" and every request 500s. The task therefore
   needs a private **IPv4** address for the VPC Link hop.
2. **A NAT gateway is the expensive part, not the IPv4 address itself.** So the
   task subnet is dual-stack, but its route table has **no IPv4 route to the
   internet** — no `0.0.0.0/0` via a NAT or internet gateway. (The automatic
   local route for the VPC's IPv4 CIDR is always there and can't be removed;
   that's fine, it's in-VPC only.) The only default route is IPv6, to an
   egress-only internet gateway. The private IPv4 is used purely for in-VPC
   traffic (the VPC Link reaching the task); all internet egress (pulling the
   image) goes over IPv6. No NAT, no cost.

So: dual-stack subnet, IPv4 reaches only within the VPC, IPv6 does the egress.

Other requirements:

- **Public ECR over IPv6** — pull from the dual-stack endpoint
  `ecr-public.aws.com/<alias>/<repo>`, **not** the classic `public.ecr.aws`, which
  is IPv4-only and fails with "network unreachable". (For a *private* ECR repo,
  reference the dual-stack endpoint `<acct>.dkr-ecr.<region>.on.aws/<repo>`.)
- **ECS dual-stack setting** — requires the account setting `dualStackIPv6 = enabled`,
  created by this stack in `ecs.tf`.
- **Cloud Map SRV records** — API Gateway needs IP *and* port from
  `DiscoverInstances`; A/AAAA records carry only the IP. SRV carries both, so ECS
  registers `AWS_INSTANCE_IPV4` + `AWS_INSTANCE_PORT`.

## Container logs via FireLens
The `awslogs` driver connects to CloudWatch over IPv4 on a dual-stack task, and this
subnet has no IPv4 egress, so the driver times out and the task never leaves PENDING
(`ResourceInitializationError: failed to validate logger args`).
Docker's `awslogs-endpoint` option would fix this, but ECS rejects it at registration
(`ClientException: Log driver awslogs disallows options: awslogs-endpoint`). This is a
long-standing request: https://github.com/aws/containers-roadmap/issues/73

Instead the task runs an `aws-for-fluent-bit` FireLens sidecar (`log_router`) whose
`cloudwatch_logs` output sets `endpoint = logs.<region>.api.aws`, the CloudWatch Logs
dual-stack endpoint, so log delivery works over IPv6 with no NAT or VPC endpoint.
The sidecar image must also come from `ecr-public.aws.com`.

Logs land in the `/ecs/<name>` log group. The ECS console's **Logs** tab stays empty
(container picker greyed out) because it only supports the `awslogs` driver; read the
log group in CloudWatch instead. The sidecar costs a little task CPU/memory.
## Deploy

Requires [OpenTofu](https://opentofu.org) and AWS credentials.

```sh
tofu init
tofu apply
```

Then open the URL:

```sh
curl "$(tofu output -raw url)"
```

A successful run serves the cost-estimate page, confirming the full path:
API Gateway -> VPC Link -> Cloud Map (IPv4 target) -> Fargate task.

## Teardown

```sh
tofu destroy
```

Note: `destroy` disables — but does not delete — the account-level `dualStackIPv6`
setting, and that setting is account/region-wide, not scoped to this stack.

## Known sharp edges

- **ECS Exec** is not supported in IPv6/dual-stack-only egress setups the same way;
  and with no IPv4 egress, anything the container calls at runtime must reach a
  **dual-stack (IPv6) endpoint**. An IPv4-only dependency would need DNS64 + NAT64
  (a NAT gateway), which defeats the cost goal.
- The replacement of the Cloud Map service (e.g. changing record type) fails while
  a task is still registered. Scale the ECS service to 0 first, then apply.
