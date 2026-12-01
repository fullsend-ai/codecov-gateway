# Upstream divergence tracking

This file tracks modifications to files originating from
[codecov/codecov-gateway](https://github.com/codecov/codecov-gateway) that must
be maintained during upstream syncs.

Additions that upstream has no use for — the UBI based `Containerfile`,
`.tekton/` and `deploy/` — live only on the `internal` branch of the GitLab
mirror, never on `main`, so they never take part in an upstream merge.

## haproxy: drop the admin TCP socket

**Files:**
- `config/0-haproxy.conf`
- `config/0-haproxy-no-chroot.conf`

**Reason:** Both configs enable an HAProxy admin stats socket on `ipv4@*:9999`,
listening on every interface. The deployment does not use it, and leaving an
unauthenticated admin API reachable inside the pod serves no purpose. The two
lines — and their comment — are removed; no other HAProxy setting changes.

**Upstream status:** Pending
**Upstream PR:** none yet
**Owner:** @psturc

**Rebase notes:** The block sits in the `global` section of both files. If
upstream rewrites its HAProxy configuration, check whether a stats socket is
introduced again and decide deliberately whether to keep it.
