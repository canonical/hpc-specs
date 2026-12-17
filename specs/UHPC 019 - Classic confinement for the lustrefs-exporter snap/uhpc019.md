---
index: UHPC019
title: Classic confinement for the lustrefs-exporter snap
---

# Classic confinement for the lustrefs-exporter snap

## Abstract

This specification records the decision to publish the `lustrefs-exporter` snap with classic
confinement, and defines how that snap is packaged, configured and secured.

`lustrefs-exporter` exports Lustre filesystem and LNet metrics in Prometheus format. Eight of its
metrics come from `lnetctl`, which talks to the LNet kernel module by issuing ioctls on the
`/dev/lnet` character device. A strictly confined snap cannot open that device. The
`system-files` interface does not grant access to it, and no existing snapd interface udev-tags
it. Classic confinement is the only option that was determined to work.

The snap keeps the Lustre 2.17 tools bundled, so that it can return to strict confinement once
snapd grants access to `/dev/lnet`. It ships only the files the exporter needs, which brings it
down to about 5 MB. The decisions behind the design are recorded in [Decisions](#decisions).

## Rationale

### The exporter and who depends on it

`lustrefs-exporter` is a Prometheus exporter for Lustre, maintained by Whamcloud, the primary
open-source contributor to Lustre. The snap packages version 0.12.7 of the upstream project,
[`whamcloud/lustrefs-exporter`](https://github.com/whamcloud/lustrefs-exporter). It exports Lustre
filesystem and LNet metrics in Prometheus/OpenMetrics format at
`http://localhost:32221/metrics`.

In Charmed HPC, the snap is meant to be deployed on Lustre server nodes by the
[`lustre-server-operator`](https://github.com/canonical/lustre-server-operator) charm. That
charm's [pull request #20](https://github.com/canonical/lustre-server-operator/pull/20) currently
bundles a deb package of the exporter and contains a TODO to switch to the snap. The charm's
Grafana dashboard and alert rules consume the exporter's metrics:

- The dashboard uses `lustre_send_bytes_total` and `lustre_receive_bytes_total` for its LNet
  traffic panel.
- The alert rules use `lustre_health_healthy` and the capacity and inode metrics.

The confinement decision therefore affects:

- Charmed HPC users who deploy Lustre with the `lustre-server` charm. They rely on the LNet
  traffic, message-drop and LNet health metrics.
- The charm's maintainers, who need a snap that reports those metrics on every Lustre server node.
- The snap's maintainers, who must accept and document the security trade-off that classic
  confinement implies.

### How the exporter collects metrics

The exporter runs two Lustre command-line tools and parses their output.

- `lctl get_param ...` reads kernel parameter files under `/sys/fs/lustre` and
  `/sys/kernel/debug/{lustre,lnet}`. These are plain file reads.
- `lnetctl net show -v 4`, `lnetctl stats show` and `lnetctl global show` report LNet statistics.
  `lnetctl` opens the character device `/dev/lnet` read-write and issues ioctls through
  `liblnetconfig`.

Eight metrics come from `lnetctl`:

- `lustre_send_count`, `lustre_receive_count`, `lustre_drop_count` and `lustre_health_value`,
  each with one series per LNet interface.
- `lustre_send_bytes`, `lustre_receive_bytes`, `lustre_drop_bytes` and
  `lustre_health_sensitivity`.

The exporter registers these metrics under the names above. In the Prometheus exposition, the
counters carry a `_total` suffix, so `lustre_send_bytes` is exposed as `lustre_send_bytes_total`.
That is the form the charm's dashboard uses.

The exporter also accepts two optional query parameters: `jobstats=true` and
`reset_mdt_md_stats=true`. The second makes it reset the MDT statistics counters after reporting
them.

### Why strict confinement fails

Strict confinement was tested on Ubuntu 26.04 with snapd 2.78, `core26` and Lustre 2.17.58. It
fails because none of the interfaces available to the snap lets it open `/dev/lnet`.

- The `system-files` interface with `write: [/dev/lnet]` adds only an AppArmor rule,
  `"/dev/lnet"{,/,/**} rwkl,`. It does not put the device on the snap's device allow-list.
- Since `core24`, snapd always places a strictly confined snap in a device cgroup. That cgroup
  permits a small default set (`/dev/null`, `/dev/zero`, `/dev/random`, ttys and a few others)
  plus the devices that an interface has udev-tagged for the snap. This is implemented in
  snap-confine, in `device_cgroup_mode_for_snap` and `sc_setup_device_cgroup`.
- With the plug connected, `lnetctl` fails with `opening /dev/lnet failed: Operation not
  permitted`. In the same snap, `lctl get_param health_check` works, because it is a plain file
  read. A strictly confined snap therefore reports none of the eight LNet metrics, and the
  charm's LNet traffic panel stays empty.
- No existing snapd interface udev-tags `/dev/lnet`.
- The `custom-device` interface can tag devices, but it is designed for gadget snaps. Gadget 
  snaps are only usable on Ubuntu Core, not Ubuntu server images. `lustre-server-operator` runs on
  Ubuntu server images provisioned by Juju.
- Replacing `lnetctl stats show` with `lctl get_param stats` would recover only the three
  byte-total metrics. The other five metrics would be lost.

### Scope

This specification covers the confinement decision and the design of the snap itself. The
exporter's own code, and the way the `lustre-server-operator` charm installs and manages the snap,
are outside its scope.

## Evaluated alternatives

Five ways to keep strict confinement were evaluated against the evidence in
[Why strict confinement fails](#why-strict-confinement-fails). None of them was adopted for this
snap.

### Option 1: a `system-files` plug granting write access to `/dev/lnet`

The plug adds only an AppArmor rule, `"/dev/lnet"{,/,/**} rwkl,`. It does not put the device on
the snap's device allow-list, so the device cgroup still denies it. With the plug connected,
`lnetctl` fails with `opening /dev/lnet failed: Operation not permitted`, and the snap reports
none of the eight LNet metrics.

### Option 2: an existing snapd interface that udev-tags `/dev/lnet`

The device cgroup admits the devices that an interface has udev-tagged for the snap, but no
existing snapd interface udev-tags `/dev/lnet`. Setting bespoke udev-tags is not supported
by snapd.

### Option 3: a `custom-device` slot for `/dev/lnet`

The `custom-device` interface can tag devices, but it is designed for gadget snaps. An application snap
may carry its slot only with a store declaration that names the device, but this functionality is
only available for Ubuntu Core, not the server images that `lustrefs-exporter` runs on.

### Option 4: replace `lnetctl stats show` with `lctl get_param stats`

This would recover only the three byte-total metrics: `lustre_send_bytes`,
`lustre_receive_bytes` and `lustre_drop_bytes`. The other five LNet metrics would be lost.

### Option 5: a new snapd interface that udev-tags `/dev/lnet`

An interface that udev-tags `/dev/lnet` for the snap would let it keep strict confinement and
report all eight LNet metrics. It needs a change to snapd and a snapd release, and the exporter is
needed before that can happen. This option is deferred rather than rejected, however, at the moment,
it's impractical to consider updating snapd, a component installed on almost every Ubuntu system, to support 
an interface that's only used by a highly-specialized filesystem. 

### Decision

The `lustrefs-exporter` snap will only use classic confinement. Of the options available today, 
it is the only one  that lets the exporter run `lnetctl` against `/dev/lnet` and report all eight 
LNet metrics without changing how the exporter collects them. The tradeoff however is that the snap 
is not strictly confined. [Security posture](#security-posture) describes what that means, and
[Risks and trade-offs](#risks-and-trade-offs) records the risks of using classic instead of
strict confinement.

## Specification

### Overview of the snap package

- The snap pacakeg is named `lustrefs-exporter`.
- Confinement is `classic`. Installing the snap requires the `--classic` flag to be provided at install time:

  ```shell
  sudo snap install lustrefs-exporter --classic
  ```

- The base is `core26`.
- The snap declares no interfaces or plugs.
- The contact address is `hpc-ubuntu-group@canonical.com`. For the near term, the snap is
  published under a Canonical-managed account. The snap could be upstreamed, but it needs to
  be determined which organization the snap package should be listed under on the Snap Store.
- The snap packaging lives in the fork
  [`canonical/lustrefs-exporter`](https://github.com/canonical/lustrefs-exporter).
- The snap is about 5 MB. It ships only `lctl`, `lnetctl` and their two Lustre libraries from
  `lustre-client-utils`.

### Bundled Lustre CLI tools

The snap bundles `lctl` and `lnetctl` from the `lustre-client-utils` package of Ubuntu 26.04,
version 2.17.58, together with `liblustreapi` and `liblnetconfig`, the two libraries those tools
need. Nothing else from the package is included. The package's systemd unit, udev rules, manpages,
bash completions, and Python and Perl runtimes that its helper scripts depend on are all removed.
These resources can be removed from the snap because the exporter never runs those scripts during
the exporter service's lifecycle.  Every other library the bundled tools need comes from the base snap.

The tools are bundled rather than taken from the host so that the snap stays self-contained and
can return to strict confinement without further packaging changes if snapd ever gains the ability to
grant access to `/dev/lnet`.

A classic snap does not run inside the base snap's root filesystem, so Snapcraft's `enable-patchelf` 
utility is used to patch each bundled binary's library search path to include libraries inside the snap. 
Snapcraft's `classic` linter is used to check that the bundled tools are patched are the end of the
snap build process.

### Build-time patches

The build applies the patch from upstream pull request
[whamcloud/lustrefs-exporter#168](https://github.com/whamcloud/lustrefs-exporter/pull/168),
"Fix lnet global show parser". Some time after Lustre 2.14, the `max_intf` field in the output of
`lnetctl global show` was renamed to `max_interfaces`, which breaks the exporter's parser. The
patch accepts both names and makes `max_recovery_ping_interval` optional. The pull request is
open upstream at the time of writing, so the snap carries the patch itself. Upstream pull
request [#175](https://github.com/whamcloud/lustrefs-exporter/pull/175) supersedes it with the
same commit.

The build applies the patch to the directory that is compiled, not to the directory the source
was downloaded into. Snapcraft compiles a copy of the source, so a patch applied anywhere else
has no effect. A patch that is already present in the source, for example after it merges
upstream, is skipped.

### Exposed apps

The snap exposes two apps.

| App                 | Kind    | Purpose                                                        |
|---------------------|---------|----------------------------------------------------------------|
| `lustrefs-exporter` | Daemon  | Runs the exporter, which listens on port `32221` by default.  |
| `lustre-collector`  | Command | Runs the upstream diagnostic command-line tool.               |

The `lustre-collector` app is run as `lustrefs-exporter.lustre-collector`.

### Configuration

The snap has one configuration option, `port`, which sets the port the exporter listens on:

```shell
sudo snap set lustrefs-exporter port=<n>
```

A configure hook validates the value. It rejects a value that is not an integer, and it restarts
the daemon so that a valid change takes effect.

### Host runtime requirements

- The Lustre 2.17 kernel modules must be loaded.
- `debugfs` must be mounted, because `lctl get_param` reads parameters under
  `/sys/kernel/debug/{lustre,lnet}`.

### Security posture

The exporter and the tools it runs have the access of an unconfined process on the
host. Two consequences follow:

- `lnetctl` can open `/dev/lnet`, which is what makes the eight LNet metrics available.
- The scrape parameter `reset_mdt_md_stats=true` works without any opt-in. This means that
  at process that has access to the exporter's service endpoint can reset the MDT statistic counters.

Independently of confinement, the daemon listens on all network interfaces. Only the port the exporter
service uses for responding to requests is configurable. Any host that can reach the port can scrape metrics 
and can request the statistics reset described above.

## Risks and trade-offs

- **No isolation.** The trade-off for full metric coverage is that the snap is not confined. A
  defect or a compromise in the exporter or in the bundled tools has the reach of any unconfined
  process on a Lustre server node. Strict confinement would limit that reach, but it cannot
  support the exporter's use of `lnetctl`.
- **Statistics reset without opt-in.** Any client that can reach the metrics endpoint can send
  `reset_mdt_md_stats=true` and make the exporter reset the MDT statistics counters after
  reporting them. The `lustrefs-exporter` service endpoint doesn't provide an authentication mechanism,
  so anything with access to the service endpoint can reset the MDT statistics counters .
- **Patch not merged upstream.** The build depends on a patch whose upstream pull request is
  still open. If the pull request changes before it merges, the patch carried by the snap must be
  updated to match.
- **Tools tied to one Lustre version.** The bundled tools are version 2.17.58, and the snap is
  intended to be published under a track or channel pinned to Lustre 2.17. This specification
  does not define how the snap behaves on a host that runs another Lustre version.

## Future work

- A snapd interface that udev-tags `/dev/lnet` would let the snap return to strict confinement
  while reporting all eight LNet metrics. The Snapcraft classic confinement guidelines say that
  access to resources "not yet supported by Snapd" may result in "temporarily granting classic
  until Snapd supports the use case in strict mode". Proposing such an interface is the natural
  follow-up to this decision.

## Further information

1. [`whamcloud/lustrefs-exporter`](https://github.com/whamcloud/lustrefs-exporter): the upstream
   project, version 0.12.7, maintained by Whamcloud.
2. [`canonical/lustrefs-exporter`](https://github.com/canonical/lustrefs-exporter): the
   fork that holds the snap packaging.
3. [`whamcloud/lustrefs-exporter#168`](https://github.com/whamcloud/lustrefs-exporter/pull/168):
   the pull request that proposes the upstream patch applied at build time.
4. [`canonical/lustre-server-operator`](https://github.com/canonical/lustre-server-operator) and
   its [pull request #20](https://github.com/canonical/lustre-server-operator/pull/20): the charm
   that deploys the snap and consumes its metrics.
5. snapd's
   [`cmd/snap-confine/snap-confine.c`](https://github.com/canonical/snapd/blob/master/cmd/snap-confine/snap-confine.c):
   `device_cgroup_mode_for_snap` and `sc_setup_device_cgroup` implement the device cgroup for
   strictly confined snaps. The same source defines how a classic snap runs.
6. [UHPC 012, Release policy for Charmed HPC](../UHPC%20012%20-%20Charmed%20HPC%20release%20policy%20and%20notes/uhpc-012.md):
   each Charmed HPC release records the exact upstream Lustre version it is built and tested
   against. The Lustre version in the snap's track or channel name should agree with it.
