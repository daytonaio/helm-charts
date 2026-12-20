# Daytona BYOC Upgrades

This is the supported upgrade process for BYOC regions deployed with the
`daytona-region` chart. Components are versioned independently — **do not
expect flat version parity** across runner, runner-manager, proxy,
snapshot-manager, and ssh-gateway. The chart's pinned defaults are the blessed
combination; upgrade by upgrading the chart, not by overriding individual image
tags.

## Image defaults (chart 0.2.11)

| Component | Image | Version |
|---|---|---|
| Runner | `daytonaio/daytona-runner` | `v0.244.0` (independent of `appVersion`) |
| Runner manager | `daytonaio/daytona-runner-manager` | chart `appVersion` (`v0.233.1`, amd64-only; same image as `v0.207.0`, so upgrading from chart 0.2.7 does not change runner-manager) |
| Proxy | `daytonaio/daytona-proxy` | chart `appVersion` (`v0.233.1`) |
| Snapshot manager | `daytonaio/daytona-snapshot-manager` | chart `appVersion` (`v0.233.1`) |
| SSH gateway | `daytonaio/daytona-ssh-gateway` | chart `appVersion` (`v0.233.1`) |

Do not select image tags from Docker Hub by version number — tags are not
comparable across components, and runner-manager tags are not comparable to
each other either. Some published runner-manager tags with higher version
numbers (e.g. `v0.174.0`) are older or incomplete builds that never launch a
runner. The matrix above is the only
supported combination; pairing anything else can break registration of new
runners.

## Upgrading the chart

```bash
helm repo update
helm upgrade <release> daytona/daytona-region -n <namespace> -f your-values.yaml
```

An empty `services.runner.image.tag` selects the chart's runner version for
new managed pods, the binary installer, the optional static runner and the
volume preflight job. A nonempty `services.runnermanager.env.RUNNER_POD_IMAGE`
overrides the image for managed pods only. Clear both overrides to upgrade
all four together. Check that your registry mirror has the new image first.

## Rolling runners to a new image

Upgrading the chart changes the image used for **new** runner pods; existing
runners keep running the old image until rolled. To roll without disrupting
sandboxes:

1. Scale up: create new runners on the new version (raise `MIN_RUNNERS`, or
   `POST /runners/add` on the runner-manager API).
2. Mark the old runners unschedulable — this drains them and starts sandboxes
   on the new runners.
3. Wait and verify no sandboxes remain on the old runners.
4. Delete the old runners.
5. Restore `MIN_RUNNERS` if you raised it.

## Checking what you are running

The image tag in your cluster is not authoritative for the runner version — the
runner reports its build version to Daytona Cloud. Ask Daytona support to
confirm the reported `appVersion` of your runners, or compare your deployed
tags against the matrix above:

```bash
kubectl get pods -n <namespace> -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'
```
