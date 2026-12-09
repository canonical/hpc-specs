---
index: UHPC017
title: Charm and product promotion criteria for Charmed HPC
---

# Charm and product promotion criteria for Charmed HPC

## Abstract

This specification defines the testing and release hygiene required to promote Charmed
HPC charms along the Charmhub risk ladder `edge -> beta -> candidate -> stable`, and the
Charmed HPC product to `stable`. It uses three terms:

- **Charm**: an individual Ubuntu Juju charm.
- **Component**: a set of charms that only deliver their purpose together, such as the
  Slurm charms. A component is not a repository and has no risk channel of its own
  (A.1.2).
- **Product**: all Charmed HPC components deployed together.

Part A gates `edge`, `beta`, and `candidate` for charms. At `candidate`, the charms of a
multi-charm component are tested collectively, and passing makes the set eligible for
`candidate`. Part B defines a single **product validation campaign** against
revision-pinned `candidate` artifacts. Passing Phases 1-3 makes the required constituent
charm revisions eligible for `stable` and completes the technical prerequisite for
declaring the product release candidate. Phase 4 runs against the declared product
`candidate`; passing it and the exit sign-off makes the product eligible for `stable`.

```mermaid
graph TD
    A["charm: edge"] --> B["charm: beta"]
    B --> C["charm: candidate (collective component testing)"]
    C --> D["pool at candidate"]
    D --> E{"product manager starts campaign?"}
    E --> F["freeze manifest with pinned revisions"]
    F --> G["Phase 1: assembly"]
    G --> H["Phase 2: functional and compatibility"]
    H --> I["Phase 3: upgrade, rollback, scale"]
    I --> J["required charms eligible for stable"]
    I --> K["release-candidate readiness sign-off"]
    K --> L["product: candidate"]
    L --> M["Phase 4: sustained load and chaos"]
    M --> O["exit sign-off"]
    O --> P["product: stable"]
    G -- fail --> N["fix, new revision, re-enter edge"]
    H -- fail --> N
    I -- fail --> N
    M -- fail --> N
    N --> A
```

## Rationale

Charmed HPC is made of cooperating charms that are promoted independently but consumed
together. Without defined criteria at each level, it is hard to know what evidence
justifies a promotion or how mature the product is.

Full-stack product testing is the project's most expensive source of evidence because it
needs the largest environment, the longest runtime, and the most human attention. Running
it against `edge` and `beta` artifacts yields little lasting value because those revisions
are superseded before the project can act on the results, and failures against moving
artifacts are hard to attribute. A product ladder running in parallel with every
component's own ladder also scales poorly as components are added.

Cross-component effort therefore belongs where artifacts are frozen and
production-shaped. Up to `candidate`, a charm proves only what it can about itself and
its own component, which is where integration defects are cheapest to find and
attribute. At `candidate`, revisions pool until the product manager starts a campaign,
which tests only behaviour that emerges when the components are assembled. Passing
Phases 1-3 unlocks `stable` eligibility for the required constituents and, together with
the release-candidate readiness gate, establishes the product `candidate`. Phase 4 and
final sign-off gate the product's promotion to `stable`, so no charm reaches `stable`
unproven in the assembled stack.

The model is based on:

- The Charmhub [track + risk channel](https://juju.is/docs/juju/channel) release model.
- The [Charmed HPC contributing guide](https://github.com/canonical/hpc-team/blob/main/CONTRIBUTING.md).
- Common industry progressive-delivery practice (alpha/beta/RC/GA with bake time,
  long-duration reliability testing, and staged sign-off).

## Specification Part A: Charm and component promotion criteria

### A.1 Purpose and scope

This part defines the testing and release hygiene needed to promote a charm along the
Charmhub risk ladder `edge -> beta -> candidate -> stable`. The criteria are reusable
for any charm or component.

#### A.1.1 What a "promotion" is

A promotion moves a specific charm revision from one risk channel to the next
*within the same track* (for example, `latest/edge` -> `latest/beta`, or
`24.11/beta` -> `24.11/candidate`). Promotion never rebuilds the artifact: the same
revision that passed the lower channel is what gets released to the higher one. This
is the standard "build once, promote the artifact" principle.

#### A.1.2 Charm, component, and product

This follows the CC008 hierarchy of artifact (single charm), component, and product (the
full deployment). Each level answers a question the level below it cannot.

| Level         | Scope | Question it answers | Gated at |
|---------------|-------|---------------------|----------|
| **Charm**     | One charm revision, plus whatever it must relate to in order to function | Does this charm behave correctly | A.4.1 (`edge`) onward |
| **Component** | A set of charms promoted as a set, plus the external dependencies they need | Do these charms cooperate and deliver their own user journey | A.4.3 (`candidate`) |
| **Product**   | All Charmed HPC components deployed together | Does the assembled stack deliver a real HPC user journey | Part B campaign; product `candidate` after Phases 1-3 and RC readiness |

A component consists of the charms that must be promoted as a set, regardless of
repository boundaries. Charms that share a repository but are independently useful and do not
integrate with each other are separate components. Charms in different repositories that
only deliver their purpose together form one component.

| Component           | Repositories | Charms promoted as a set |
|---------------------|--------------|--------------------------|
| Slurm               | `canonical/slurm-charms` | `slurmctld`, `slurmd`, `slurmdbd`, `sackd`, `slurmrestd` |
| Identity            | `canonical/sssd-operator`, `canonical/openssh-operator` | `sssd`, `openssh` |
| Filesystem (CephFS) | `canonical/filesystem-charms` | `cephfs-server-proxy`, `filesystem-client` |
| Filesystem (NFS)    | `canonical/filesystem-charms` | `nfs-server-proxy`, `filesystem-client` |
| Filesystem (Lustre) | `canonical/filesystem-charms`, `canonical/lustre-server-operator` | `lustre-server-proxy`, `lustre-server`, `filesystem-client` |
| Apptainer           | `canonical/apptainer-operator` | `apptainer` |

The Slurm charms are only a workload manager together. Identity spans two repositories
because neither charm delivers cluster access alone: SSSD supplies directory-backed
identity, OpenSSH consumes it over `ssh-config`, and "a user can log in" is the outcome
they jointly produce. The filesystem components are per flavour because a mount is only
meaningful as a server-and-client pair, and the flavours are independent, so a CephFS
defect must not hold back Lustre. Lustre has two backends, `lustre-server-proxy` for an
externally managed filesystem and `lustre-server` for a charm-managed one, and its gates
run against both.

`filesystem-client` is a **shared member** of all three filesystem components: a client
revision may be promoted only once it has cleared every flavour's gates, since one client
serves all of them, whereas a backend needs only its own flavour's gates. This asymmetry
is a reason to keep client-facing changes small and interfaces stable.

For a single-charm component, such as Apptainer, the charm's integration suite also
satisfies the component gates.

### A.2 Channel and versioning model

#### A.2.1 Risk channels (the promotion ladder)

| Channel     | Audience                         | Intent                                                      | Stability contract |
|-------------|----------------------------------|------------------------------------------------------------|--------------------|
| `edge`      | Charm developers, CI             | Every merge to the tracked branch; may break at any time    | None |
| `beta`      | Early adopters, integration labs | Feature-complete for this version increment; full integration and HA testing against the target base achieved | Deploys and passes the full integration suite, including HA |
| `candidate` | Release validators, operators evaluating an upgrade | Release candidate, proven alongside its component; no known critical or high defects. Entry point for the campaign; revisions pool here | Production-shaped; component journey, upgrade, and rollback verified |
| `stable`    | Production users                 | Supported, documented, backwards-compatible release, validated as part of the assembled product | Full support contract; guaranteed upgrade path from the previous `stable` |

#### A.2.2 Tracks

A Charmhub **track** groups a compatible line of the charm. For charms with an
upstream project that follows its own major/minor versioning (such as the Slurm
charms), tracks follow that upstream line, e.g. a `YY.MM` track (`track/25.11` in
git) plus `latest` for the current development line. Not every charm has an
upstream to track this way; for those, `latest` may be the only track, or tracks
may instead mark some other compatibility boundary (for example, a breaking
change to a relation interface).

Guidance:

- One track per independently-promoted compatibility line (e.g. per supported
  Slurm major line, where applicable).
- A single track/channel can support multiple Ubuntu bases and architectures at
  once (per the `platforms` entries in `charmcraft.yaml`); the base/architecture is
  not itself part of the track. Adding a new base or architecture is a new platform
  matrix entry that must re-clear the gates below.
- `latest` maps to the `main` git branch; `YY.MM` maps to `track/YY.MM`.

### A.3 Testing dimensions

Each dimension is a class of evidence that a promotion gate can require. Tests above the
unit level use behavior-driven `Given/When/Then` scenarios (`pytest-jubilant-bdd`) that a
non-developer stakeholder can read, e.g. "Given a running cluster, When a user submits a
batch job, Then it completes and returns output". YAML test plans classify scenarios by
`type` (the OO001 types: functional, component, performance, reliability, security) and
`risk` (`edge`, `beta`, `candidate`, `stable`), so each gate below corresponds to a
scenario filter (e.g. `pytest -m "candidate and component"`).

| Dimension            | Test plan `type` | Question it answers                        | Tooling |
|----------------------|-------------|-------------------------------------------------|---------|
| **Unit**             | N/A         | Does the charm logic behave correctly in isolation | `pytest` + `ops.testing` (Scenario/Context) via `just unit` |
| **Integration**      | functional  | Does the charm deploy, relate, and run against a live Juju/LXD | `jubilant` via `just integration` |
| **Component**        | solution   | Do the charms promoted as a set cooperate and deliver their own end-to-end journey | `jubilant`, deploying the whole component plus its external dependencies |
| **Upgrade / refresh**| functional  | Can users move between revisions without data/config loss | `juju refresh` across revisions in a `jubilant` test |
| **Performance**      | performance | Does it meet its performance baseline           | Charm-level timings from the integration suite; `charmed-hpc-benchmarks` for product-level performance (Part B) |
| **Reliability**      | reliability | Does it stay healthy under failure (HA) and through scale changes | `--run-high-availability`; sustained load and chaos are product-level (B.3.5) |
| **Security**         | security    | Is the artifact free of unresolved critical/high vulnerabilities | CVE/dependency scans |

### A.4 Per-channel promotion gates

Legend:

| Marker      | Meaning                                   |
|-------------|-------------------------------------------|
| **[CI]**    | Enforced automatically in CI              |
| **[MAN]**   | Manual sign-off                           |
| [CI/MAN]| CI-produced evidence that a human reviews |

#### A.4.1 Promote to `edge`

Trigger: merge to the tracked branch (`main` or `track/*`). Fully automated.

- [CI] Static checks pass: `just check` (format, lint, typecheck).
- [CI] Unit tests pass: `just unit`, with >= 85% line coverage (proposed default); the
  build fails below the threshold.
- [CI] Charm packs successfully for every supported base (`just repo stage <charm>`
  + `charmcraft pack`).
- [CI] Minimal functional integration: deploy + reach `active/idle` on at least one
  base (a minimal subset of `just integration`, e.g. selected by a pytest marker).
- [CI] `commitlint` checks pass.
- [CI] Auto-published to `<track>/edge` (`canonical/charming-actions/upload-charm`).

#### A.4.2 Promote to `beta`

Intent: feature-complete for this increment and known-good on the target base.

Requires everything in `edge`, plus:

- [CI] Full integration suite green on every supported base: `just integration`.
  - Every charm action is exercised by an integration or unit test.
  - Every `provides`/`requires` relation is exercised by an integration test (relation
    data flows and both sides settle). Where the partner is external to the charm under
    test (COS, SMTP, Apptainer, an identity provider), a local stand-in for the external
    service is sufficient (e.g. an `aiosmtpd` capture server for a mail server, or
    OpenLDAP with an Authentik-style schema for Authentik). Validation against the real
    partner is a product gate (Part B).
- [CI] **Reliability / HA** suite passes: `just integration -- --run-high-availability`.
  For Slurm, `slurmctld` leader loss and failover recover the component with a job in
  flight surviving. For identity, logins survive an SSSD unit restart and degrade
  predictably when the directory is unreachable. For each filesystem flavour, a mount
  survives a `filesystem-client` restart and recovers after a brief backend outage.
  Charms without an HA story must instead document why the suite is not applicable. Job
  survival with the wider stack live is a product gate (B.3.3).
- [CI] Security check (single-charm): CVE/dependency scan of the
  artifact and its Python/OS dependencies with no unresolved critical/high
  findings, and checks pass that non-admin users cannot perform privileged
  operations.
- [CI/MAN] Coverage has not regressed versus the current `beta` revision (or the
  previous revision, if none is on `beta` yet).
- [CI] Basic upgrade check: `juju refresh` from the previous released
  revision (or previous `stable`, if none) to the candidate revision preserves
  data/config and returns to healthy status. The full upgrade/rollback matrix is a
  `candidate` gate (A.4.3).
- [MAN] No open critical or high severity bugs against the revision.

#### A.4.3 Promote to `candidate`

Intent: a production-shaped, upgrade-safe release candidate, proven alongside the rest
of its component and ready to be pinned into a manifest.

Requires everything in `beta`, plus:

- [CI] Upgrade and rollback matrix completes the basic `beta` check: test the remaining
  applicable upgrade paths (previous stable -> candidate and previous beta/candidate ->
  candidate), and verify that rollback candidate -> previous revision recovers cleanly.
  Each path preserves data and config.
- [CI] Charm-level scale: scale up and down of applicable applications (units
  and resources), with the component healthy throughout.
- [CI/MAN] Component performance baseline recorded: e.g. deploy, reconcile,
  and relation-settle timings from the integration suite, with a regression budget agreed
  by maintainers. Product-level performance is a Phase 2 gate and scale is a Phase 3 gate
  via `charmed-hpc-benchmarks` (B.3.3, B.3.4).
- [MAN] Documentation drafted (not yet published): usage, configuration, actions,
  relations, limitations, and any deviation from the non-charmed workload (a paired PR
  in `charmed-hpc-docs`, per the contributing guide).
- [MAN] Release notes / CHANGELOG entry drafted for the revision.
- [MAN] Backwards-compatibility / interface-stability review: no breaking change to a
  published relation interface without a version/track bump.
- [MAN] Manual QA sign-off on a clean deployment following the documented quickstart.

Charms that belong to a multi-charm component (A.1.2) are additionally gated as a set;
the component itself has no risk channel. Passing the collective gates makes each charm
in the set eligible for `candidate`:

- [CI] **Component deploy**: every charm in the component deploys into one model
  alongside this revision, with the external dependencies it needs, and the set reaches
  `active/idle` on the target base.
- [CI] All **intra-component relations** settle: for Slurm, all four `slurmctld`
  relations plus `slurmdbd:database` to `mysql`; for identity, `sssd:ssh-config` to
  `openssh` plus `sssd:ldap` to an LDAP directory; for each filesystem flavour, the
  backend's `filesystem-info` to `filesystem-client`.
- [CI] **End-to-end component journey** covers at least the following scenarios, which
  may be expanded:
  - *Slurm*: submit a batch job through the login path (`sackd`/`slurmrestd` ->
    `slurmctld` -> `slurmd`), confirm it completes and returns output, and confirm the
    run reaches accounting via `slurmdbd`.
  - *Identity*: provision a user in the LDAP directory, confirm it and its groups
    resolve through SSSD on every node (`getent passwd`), log in over SSH via OpenSSH
    with directory credentials, and confirm the session carries the correct UID, GID, and
    groups. Confirm that removing the `ldap` integration or disabling the user upstream
    revokes resolution and access. The directory is a lightweight stand-in: OpenLDAP
    seeded with fixture users and surfaced to `sssd:ldap` through `ldap-integrator`. It
    must supply the same `ldap` interface fields as Authentik's LDAP outpost. The
    campaign validates against Authentik itself (B.3.3).
  - *Filesystem, per flavour*: the backend exports a filesystem, `filesystem-client`
    mounts it on a principal unit, and a file written through the mount reads back with
    the expected contents and permissions. For Lustre, against both backends.

Identity and Lustre each span two repositories, so their gates cannot run wholly inside
either one. Each needs a shared job that packs the charms from both repositories and
tests them together, triggered by a change to either. A change that breaks the joint
journey blocks `candidate` for the whole set.

On promotion the revision **pools** at `candidate` until the product manager pins it
into a campaign manifest (B.2.1).

#### A.4.4 Promote to `stable`

Intent: supported, documented, backwards-compatible general availability, proven in the
assembled product.

Requires everything in `candidate`, plus:

- [CI/MAN] **Product validation**: this exact revision was a required constituent of a
  manifest that passed Phases 1-3 (B.3.2 - B.3.4). Phase 4 sustained load and chaos
  (B.3.5) are not required for charm promotion; they gate product promotion to `stable`
  only.
- [CI/MAN] Artifact is reproducible from a tagged, signed commit.
- [CI] If `stable` has changed since the candidate upgrade tests, verify the upgrade from
  the current `stable` revision to this revision, preserving data and config.
- [MAN] Final security sign-off confirms that the `beta` security and bug gates remain
  satisfied and the `SECURITY.md` contact is current.
- [MAN] Documentation is published.
- [MAN] Rollback plan documented (which revision to refresh back to, and how).

Exceptions:

- Urgent security and regression fixes may follow the expedited path in B.4.
- A charm outside the required set (B.1.1) has no campaign to pass and promotes on the
  Part A gates plus product manager approval. If later adopted into the product, the
  campaign gate applies from then on.

### A.5 Automation vs. manual sign-off

Automate deterministic, inexpensive checks and use human review for judgement, long
reliability runs, and scale. Scale runs consume infrastructure budget, so trigger them on
a schedule or by manual dispatch rather than on every merge. A human reviews the evidence
before sign-off.

| Gate class                         | edge | beta | candidate | stable |
|------------------------------------|:----:|:----:|:---------:|:------:|
| Static checks / unit / functional (minimal) | CI   | CI   | CI        | CI     |
| Full integration + action/relation coverage | -    | CI   | CI        | CI     |
| Component deploy + intra-component relations | - | -  | CI        | CI     |
| Component end-to-end journey             | -    | -    | CI        | CI     |
| Reliability (HA)                         | -    | CI   | CI        | CI     |
| Scale                                    | -    | -    | CI        | CI     |
| Upgrade / rollback matrix                | -    | CI*  | CI        | CI     |
| Performance (charm and component baseline) | - | - | CI+MAN | MAN |
| Security / CVE scan                     | -    | CI   | CI        | CI+MAN |
| Docs                               | -    | -    | MAN       | MAN    |
| Release notes                      | -    | -    | MAN       | -      |
| Backwards-compat / interface review| -    | -    | MAN       | MAN    |
| Product campaign Phases 1-3 (B.3)  | -    | -    | -         | CI+MAN |
| Final promotion approval           | auto | MAN  | MAN       | MAN    |

`*` basic single-step upgrade at beta; full matrix at candidate.

Promotion to `beta` and above should be a deliberate action (a maintainer running the
promotion, or an approved workflow_dispatch), never an automatic side effect of a merge.

## Specification Part B: Charmed HPC product validation campaign

This part defines the **product validation campaign**, which covers the cross-component
testing required before the product or any of its required constituent charms can be
promoted to `stable`. The product has no `edge` or `beta` channel, only two states:

| Product state | Meaning |
|----------------|---------|
| `candidate`    | The frozen manifest passed Phases 1-3 and the release-candidate readiness gate in B.2.3; Phase 4 runs against this declared product release candidate |
| `stable`       | The campaign completed Phases 1-4, or the approved expedited scope in B.4, and the exit criteria in B.3.6 were signed off; the frozen manifest is published as the product release |

A campaign in flight before the product reaches `candidate` is a validation activity, not
a product release state.

### B.1 Product scope

#### B.1.1 Constituent charms

Every component in A.1.2 is a **required** constituent, exercised in every campaign.

| Component | Role in the product |
|-----------|----------------------|
| Slurm | Workload manager (member charms in A.1.2) |
| Identity | Directory-backed identity across cluster nodes (`sssd`) and authenticated SSH access to login nodes (`openssh`) |
| Filesystem, per flavour | A storage backend plus `filesystem-client`, mounted on compute and login nodes |
| Apptainer | OCI/container runtime integration for compute nodes |

A campaign pins **at least one** filesystem flavour and may pin any combination of the
three. A flavour left out is not blocked by that campaign; it promotes on its Part A
gates and the evidence from a campaign that includes it.

External integrations are not maintained by the project, so they are not subject to the
`candidate` entry requirement; the campaign confirms each integration works.

| Integration | Repository | Role in the product |
|-----------|------------|--------------------------|
| MySQL     | `canonical/mysql-operator` | Accounting database backing `slurmdbd`; required |
| COS       | `canonical/cos-lite` | Metrics, alerting, dashboards, and logs via `cos-agent`; required |
| Authentik | `canonical/authentik-server-operator` | Upstream OIDC/LDAP identity provider backing identity (`authentik-server` + `authentik-worker`, plus `authentik-ldap-outpost` for LDAP); required, and validated only here (B.3.3) |
| SMTP      | `canonical/smtp-integrator-operator` | Job status email via an external mail server integrated with `slurmctld`; optional |

COS and Authentik run cross-model on **Kubernetes**, so the campaign environment needs a
Kubernetes substrate as well as a machine one; component CI does not.

The project uses these repositories to build or validate the product, but does not deploy
them as part of it:

| Item                    | Repository                         | Use |
|-------------------------|------------------------------------|-----|
| Charm libraries         | `canonical/charmed-hpc-libs`       | Shared building blocks (interfaces, conditions framework) that constituent charms are built against |
| Benchmarks / validation | `canonical/charmed-hpc-benchmarks` | Representative HPC workloads, scale, sustained-load, and performance measurement |
| Step library            | `canonical/pytest-jubilant-bdd`    | Reusable Gherkin step handlers for behavior-driven tests |
| Documentation           | `canonical/charmed-hpc-docs`       | Product documentation and release notes |

#### B.1.2 Relation / integration map

This map shows the integrations from the Charmed HPC
[getting-started tutorial](https://documentation.ubuntu.com/charmed-hpc/latest/getting-started/)
and the accounting, identity, observability, and mail integrations from the Charmed HPC
how-to guides:

```mermaid
graph TD
    sackd["sackd (login node)"] --> slurmctld
    slurmd["slurmd (compute nodes)"] --> slurmctld
    slurmrestd --> slurmctld
    slurmdbd --> slurmctld
    slurmdbd -- database --> mysql

    filesystem-server["filesystem server (CephFS, Lustre, or NFS)"] --> filesystem-client
    filesystem-client -- mount --> slurmd
    filesystem-client -- mount --> sackd

    slurmctld -- oci-runtime --> apptainer
    sackd -- juju-info --> apptainer
    slurmd -- juju-info --> apptainer

    slurmctld -- cos-agent --> cos["COS (observability)"]
    lustre-server -- cos-agent --> cos
    slurmctld -- smtp --> smtp["smtp-integrator (external mail server)"]

    slurmctld -- juju-info --> sssd
    slurmd -- juju-info --> sssd
    sackd -- juju-info --> sssd
    sssd -- ssh-config --> openssh
    sackd -- juju-info --> openssh
    authentik["authentik-server (external, cross-model)"] -- ldap --> sssd
```

The campaign validates the surfaces shown here that lower-level tests cannot cover
(B.3.3).

### B.2 Campaign model

#### B.2.1 Pooling at candidate and campaign trigger

Promotion to `candidate` triggers nothing; it makes a revision eligible to be pinned into
the next manifest. A campaign starts only on **explicit declaration by the product
manager**, never automatically when the last required charm lands at `candidate`. This
lets the product manager batch candidates into one campaign and align campaigns with a
release cadence.

A campaign may include revisions at `candidate` or `stable`. It may start only when every
charm of every required component has such a revision on a compatible track; one component
with charms still at `beta` blocks the campaign, and so blocks `stable` for every other
component. Only the
filesystem flavours pinned into the manifest must qualify, so a flavour still at `beta`
is left out rather than blocking the campaign (B.1.1).

On declaring a campaign the product manager confirms this entry condition holds, freezes
the manifest, and records the campaign identifier, start date, and target product release.
Campaign entry authorizes validation; it does not declare the assembled product a release
candidate. That declaration is gated by B.2.3 after Phase 3.

#### B.2.2 The campaign manifest

The manifest records the exact revisions under test. It is frozen at campaign start and
published as the product version matrix on success.

- Every charm of every required component is pinned to an exact **revision**, not a
  channel. A channel can move underneath a campaign; a revision cannot.
- A multi-charm component is pinned as a **set**: the revisions recorded are the ones that
  cleared its component gates together, and they are promoted together. Because
  `filesystem-client` is shared, one client revision serves every flavour in the manifest.
- All constituents target a compatible Ubuntu base and the same Juju version(s).
- External integrations are pinned at the version validated during the campaign.
- Changing any pinned revision creates a new campaign generation and invalidates any
  product release-candidate declaration (B.2.3, B.3.7).

```
Campaign ID: __________   Started: __________   Target product release: __________
Ubuntu base: __________   Juju version(s) validated: __________
Product manager: __________

Required components (all must be candidate or stable)
Component   Charm                 Track        Revision     Candidate since
slurm       slurmctld             __________   __________   __________
            slurmd                __________   __________   __________
            slurmdbd              __________   __________   __________
            sackd                 __________   __________   __________
            slurmrestd            __________   __________   __________
identity    sssd                  __________   __________   __________
            openssh               __________   __________   __________
apptainer   apptainer             __________   __________   __________

Filesystem flavours pinned for this campaign (at least one required)
Flavour   In scope   Charm                 Track        Revision     Candidate since
cephfs    yes/no     cephfs-server-proxy   __________   __________   __________
nfs       yes/no     nfs-server-proxy      __________   __________   __________
lustre    yes/no     lustre-server-proxy   __________   __________   __________
                     lustre-server         __________   __________   __________

filesystem-client (shared by every flavour above; one revision per campaign)
          filesystem-client       __________   __________   __________

External integrations (pinned at validated versions)
mysql              __________   __________
cos                __________   __________   (Kubernetes; cross-model)
authentik-server   __________   __________   (Kubernetes; cross-model)
smtp-integrator    __________   __________   (in scope: yes/no)

Phase outcomes
Phase 1 assembly                pass/fail  __________
Phase 2 functional and compat     pass/fail/carried forward  __________
Phase 3 upgrade and scale         pass/fail/carried forward  __________
   -> charm stable eligibility unlocked on accepted Phase 3 evidence
Release-candidate readiness       pass/fail  __________
   -> product declared candidate; Phase 4 runs against this release candidate
Phase 4 sustained load and chaos  pass/fail/carried forward/waived  __________
   (start: ____  end: ____)
   -> product stable eligibility unlocked on accepted Phase 4 evidence or approved
      waiver, plus exit sign-off
```

Each charm in the project's monorepos are a separate Charmhub revision and are
promoted independently above `edge` so record each charm's revision individually.

#### B.2.3 Product release-candidate declaration

A product release candidate is a feature-complete, integrated manifest that the product
manager considers ready for release. The product manager may declare the product
`candidate` only when the exact frozen manifest meets all of these criteria:

- [CI/MAN] Phases 1-3 passed for the current campaign generation (B.3.2 - B.3.4), with
  any carried-forward evidence approved under B.3.7, covering assembly, end-to-end
  functional and compatibility testing, cross-component upgrade and rollback, product
  scale, and performance.
- [CI/MAN] Provenance verified: every pinned Charmed HPC constituent charm revision and
  every pinned external integration is reproducible from a tagged, signed commit.
- [MAN] No known critical/high defects or other release-blocking issues remain open
  against the pinned revisions or the composed deployment.
- [MAN] Draft product documentation and release notes are ready for release-candidate
  evaluation. The product rollback plan is also documented and ready.
- [MAN] The product manager records the release-candidate declaration against the campaign
  generation and frozen manifest.

Phase 4 runs against the declared release candidate. Changing any pinned revision after
the declaration invalidates it; the amended manifest must re-clear the affected phases and
this readiness gate under B.3.7 before new Phase 4 evidence can count toward `stable`.

#### B.2.4 What the campaign does not re-prove

The campaign adds to Part A rather than repeating it. Re-running Part A evidence would
increase runtime without adding useful information, so the following are out of scope:

- Unit tests, static checks, per-charm action and relation coverage.
- Intra-component relations and the end-to-end component journey, including Slurm job
  scheduling.
- Per-charm CVE/dependency scans.
- Per-charm upgrade/rollback and charm-level scale.

### B.3 Campaign phases

Legend as in A.4. Phases run in order, and a failed phase stops the campaign (B.3.7).
Campaign scenarios are tagged `risk: candidate` in their test plans: passing them makes
the pinned revisions eligible for release, never an automatic `stable` promotion.

#### B.3.1 Entry criteria

- [CI/MAN] Entry condition in B.2.1 satisfied.
- [MAN] Campaign declared by the product manager (B.2.1).
- [CI/MAN] Manifest frozen with exact revisions, Ubuntu base, and Juju version(s) (B.2.2).
- [CI/MAN] Each pinned revision's Part A `candidate` evidence is on record and green.
- [MAN] Campaign environment available, including the Kubernetes substrate for COS and
  Authentik and enough compute nodes for the release's target scale.

#### B.3.2 Phase 1: functional

Check that the pinned set assembles so that failures surface quickly and cheaply.

- [CI] Full product deploys from the manifest and reaches `active/idle`: the Slurm charms
  + `mysql` + `filesystem-client` with the backend of each pinned flavour + identity
  (`sssd` + `openssh`) + Apptainer on the target base, with COS and Authentik cross-model
  on Kubernetes.
- [CI] Every cross-component relation in B.1.2 settles, both sides healthy, relation data
  present.
- [CI] Full-setup deploy time is recorded.
- [CI] No component reports `blocked` or `error`, and no unit restarts, during assembly.

#### B.3.3 Phase 2: end-to-end functional and compatibility (solution and performance)

Test the assembled stack against a real HPC user journey and verify that separately
released components agree on their interfaces.

- [CI] **Primary HPC user journey** (`pytest-jubilant-bdd` +
  `charmed-hpc-benchmarks`), run as one continuous scenario:
  1. provision a user in the external directory (Authentik),
  2. the user resolves consistently on login **and compute** nodes via SSSD, with the same
     UID, GID, and group membership on every node,
  3. the user logs in to the login node over SSH via OpenSSH using directory credentials,
  4. the user's home and project directories are served by the shared filesystem (CephFS,
     Lustre, or NFS) and are writable from the login node,
  5. the user submits a **representative multi-node HPC job** that reads and writes the
     shared filesystem,
  6. the job completes with correct output, and files are owned by the directory-backed
     identity on every node that touched them,
  7. the run is visible in accounting (`sacct` via `slurmdbd`/`mysql`), attributed to that
     user,
  8. cluster and job state are queryable through `slurmrestd` as that user.
- [CI/MAN] **Performance baseline** recorded for the assembled product (scheduling
  throughput, job turnaround, filesystem throughput) within the agreed regression budget.
- [CI] **External identity provider**: the directory is Authentik, cross-model on
  Kubernetes, with users managed as the documentation prescribes. The journey exercises
  LDAPS and `receive-ca-cert` certificate transfer through the LDAP outpost to catch any
  divergence from the OpenLDAP stand-in used at the component gates (A.4.3).
- [CI] **Containerized variant**: the same job runs inside an Apptainer container with the
  shared filesystem visible from within it.
- [CI] **Additional journeys**: an interactive job from an SSH shell; a job
  submitted via `slurmrestd` rather than the CLI; job notification mail via
  `smtp-integrator`, when in scope, using a local capture server (e.g. `aiosmtpd`).
  Validation against a real external mail server is manual (see UHPC006).
- [CI] **Cross-component reliability / HA**: with the full stack live and the primary
  journey's job in flight, `slurmctld` leader failover preserves the job, which completes
  with continuous access to the shared filesystem and directory-backed identity.
  (A.4.2 covers per-component failover recovery; this gate adds the wider-stack,
  job-in-flight dimension.)
- [CI] **Interface compatibility matrix**: each relation interface version offered by a
  pinned revision is accepted by the partner component's pinned revision, with no silent
  break and no deprecated-interface fallbacks in use.
- [CI] **Integrated observability**: `slurmctld` and `lustre-server` -> COS produce
  metrics, alert rules, and dashboards at appropriate intervals; Loki receives cluster
  logs; an induced fault fires the expected alert.
- [CI/MAN] **Composed-set security check**: no critical/high issues that appear only when
  the components are deployed together, such as dependency version conflicts across the
  set, credentials exposed over cross-component relations, or network surfaces opened by
  the composed topology. (Per-charm CVE/dependency scans are inherited from Part A; this
  gate covers only what a single charm's scan cannot see.)

#### B.3.4 Phase 3: upgrade, rollback, and scale (reliability)

Verify that the set can be adopted and operated, including upgrades, rollbacks, and
scaling.

- [CI] **Cross-component upgrade** in the supported order: refresh from the
  previous product `stable` release to the manifest, one component at a time, asserting
  the cluster stays functional (jobs schedule and complete, mounts and identity survive)
  after each step.
- [CI] **Rollback** verified from the manifest back to the previous product `stable`
  release.
- [CI] **Product-scale behaviour** (via `charmed-hpc-benchmarks`):
  - multi-node scale-out of `slurmd` to the release's target node count, and scale-in,
    with the shared filesystem and identity following the new nodes,
  - `slurmctld` **HA failover under load**: with steady multi-node job submission,
    failover preserves in-flight and queued jobs (the B.3.3 job-survival check repeated at
    scale).

**Passing Phase 3 unlocks `stable` eligibility for the manifest's required constituent
revisions (A.4.4) and completes the technical prerequisite for product release-candidate
declaration (B.2.3).**

#### B.3.5 Phase 4: sustained load and chaos (reliability)

Test for failures that appear only over time or under fault: leaks, unbounded state
growth, log and database growth, credential expiry, scheduler drift, and recovery
behaviour that a clean deployment never exercises. Phase 2 covers one planned failover;
this phase covers repeated, unscheduled faults over days.

Phase 4 runs against the product release candidate declared under B.2.3. This is the
project's only sustained-load test window; it gates product promotion to `stable`, not
constituent charm promotion (A.4.4). An expedited product re-release may waive Phase 4
only as explicitly provided in B.4.

- [MAN] **Sustained-load reliability run >= 7 days** (proposed default) on the declared
  product release candidate, with continuous multi-node job submission throughout.
- [CI] **Chaos / fault injection** runs *during* the sustained-load window rather than in a
  separate quiet phase, so faults land while the cluster is under real load.
  Inject, at minimum: machine and unit loss, including the `slurmctld` leader and `slurmd`
  compute nodes; workload process kills; Juju agent restarts; network partition, loss, and
  latency between components; disk pressure and a full disk; storage backend outage; and
  identity provider unavailability.
- [CI/MAN] After each injected fault the cluster **recovers without manual intervention**:
  applications return to `active/idle`, in-flight jobs either complete or fail cleanly and
  are accounted as such, queued jobs are not lost, no data or accounting records are
  corrupted, mounts and identity recover on the affected nodes, and no duplicate
  `slurmctld` leader persists.
- [CI/MAN] Every injected fault is **observable**: logged with a timestamp, with the
  expected alert firing and clearing. A fault that monitoring cannot see counts as an
  observability defect.
- [CI/MAN] Zero regressions over the window: no memory or disk leaks, no unit or workload
  restarts beyond those deliberately injected, no status flaps, no accounting database
  growth outside the expected envelope, no degradation of the Phase 2 performance baseline.
- [MAN] No new critical/high defects raised against any pinned revision during the window.

A charm promoted to `stable` on Phase 3 evidence while Phase 4 is still running remains
subject to B.3.7: a sustained-load or chaos failure attributable to that charm is a
regression against a `stable` artifact and is handled as such.

#### B.3.6 Exit criteria and joint sign-off

- [CI/MAN] The current campaign generation completed all required phases against the
  frozen manifest with exact revisions; any carried-forward evidence follows B.3.7 and
  any Phase 4 waiver follows B.4.
- [CI/MAN] The release-candidate provenance evidence from B.2.3 remains valid for the
  final frozen manifest.
- [MAN] Product documentation complete and published: deploy, integrate, operate, upgrade,
  a supported upgrade path from the previous product `stable`, and the product rollback
  plan.
- [MAN] Product release notes published, including the frozen version matrix.
- [MAN] Final security sign-off confirms that the composed-set security check in B.3.3
  remains satisfied.
- [MAN] Approval recorded by the product manager and each component maintainer.

On sign-off the product is promoted to `stable`. Any required constituent revision not
yet promoted under A.4.4 is promoted now, so the published matrix refers to `stable`
artifacts.

#### B.3.7 Failure handling and re-validation

When a phase fails:

1. [MAN] The product manager records the failure and attributes it to a component, to the
   composition itself, or to the campaign environment.
2. [MAN] An environment-attributed failure is fixed and the phase re-run; the manifest is
   unchanged and the campaign continues.
3. [MAN] A component- or composition-attributed failure is fixed in the owning repository. The
   fix produces a **new revision** that **re-enters the ladder at `edge` and re-clears
   every Part A gate through `beta` and `candidate`** (A.4.1 - A.4.3). Every fix,
   however small, must repeat these gates because the lower levels have already missed
   the failure once.
4. [MAN] The manifest is **amended** to pin the new revision. An amended manifest is a new
   campaign generation, and the previous generation's phase results do not automatically
   carry over. If the product `candidate` was already declared, the amendment invalidates
   that declaration; the new generation must re-clear B.2.3 before its Phase 4 evidence
   can count toward `stable`.
5. [MAN] The product manager sets the **re-validation scope**:
   - Phase 1 always re-runs, since the assembled set changed.
   - Phases 2 and 3 re-run for every surface the change could affect, with the reasoning
     for anything carried forward recorded.
   - Phase 4 **restarts** by default after the amended manifest has re-cleared B.2.3. The
     product manager may carry a prior sustained-load window forward only for a change
     that cannot affect long-run behaviour, and must record that justification in the
     release notes.

A revision already promoted to `stable` on Phase 3 evidence and then implicated in a
sustained-load failure is handled as a `stable` regression: the fix follows B.4, and the
product release is blocked until the amended manifest clears its re-validation scope.

### B.4 Expedited re-validation for urgent fixes

A critical security fix or a regression against a `stable` artifact cannot wait for the
next full campaign. Scope the re-validation to the **blast radius** of the change rather
than the severity of the bug.

Eligibility: the fix addresses a critical/high security vulnerability or a regression in a
`stable` artifact, contains no feature work, and is approved for the expedited path by the
product manager.

| Tier | When it applies | Required re-validation |
|------|-----------------|------------------------|
| **Tier 1: charm-local** | The fix is confined to one charm and changes nothing another component observes: no relation data, interface, shared library, or workload behaviour another component depends on | Part A gates only, including the component gates (A.4.3). **No campaign**, and the charm promotes to `stable` directly. For a multi-charm component the whole set is re-validated and re-promoted together, even when only one charm changed |
| **Tier 2: cross-cutting** | The fix touches a surface other components depend on, or a component many others depend on, such as a Slurm vulnerability affecting `slurmctld`, `slurmd`, `sackd`, and `slurmrestd` and therefore every journey through them | **Campaign Phases 1-3** against an amended manifest, scoped by the product manager to the affected surfaces, followed by release-candidate declaration under B.2.3. **Phase 4 is waived.** Both the charms and the product may be re-released |
| **Tier 3: structural** | The fix changes topology, a relation interface version, an upgrade path, or long-run behaviour (resource usage, state growth, credential lifetime) | **Full campaign, including Phase 4.** No expedited path |

Rules for all expedited releases:

- [CI] The fix re-clears the Part A ladder from `edge` through `candidate` as in B.3.7;
  only campaign re-validation is shortened.
- [MAN] The product manager records the tier, the blast-radius reasoning, and the waived
  gates, and amends the published version matrix so it refers to the artifacts users are
  actually running.
- [MAN] A waived sustained-load window is disclosed in the product release notes.
- [MAN] The revision is carried into the **next scheduled campaign**, where it runs the
  full sustained-load window.

### B.5 Automation vs. manual sign-off (campaign)

Posture as in A.5. This table covers only cross-component gates; Part A defines the
charm and component gates inherited by the campaign.

| Gate class                                       | Phase 1 | Phase 2 | Phase 3 | RC declaration | Phase 4 | Exit |
|--------------------------------------------------|:-------:|:-------:|:-------:|:--------------:|:-------:|:----:|
| Manifest frozen with pinned revisions            | CI+MAN  | -       | -       | -              | -       | CI+MAN |
| Full-stack deploy + relations settle             | CI      | -       | -       | -              | -       | -    |
| Full-setup deploy time recorded                  | CI      | -       | -       | -              | -       | -    |
| Primary HPC user journey                         | -       | CI      | -       | -              | -       | -    |
| External IdP (Authentik)                         | -       | CI      | -       | -              | -       | -    |
| External mail (SMTP, when in scope)              | -       | CI      | -       | -              | -       | -    |
| Cross-component reliability / HA / scale         | -       | CI      | CI      | -              | -       | -    |
| Interface-compatibility matrix                   | -       | CI      | -       | -              | -       | -    |
| Integrated observability (COS)                   | -       | CI      | -       | -              | CI+MAN  | -    |
| Composed-set security                            | -       | CI+MAN  | -       | -              | -       | MAN  |
| Cross-component upgrade / rollback               | -       | -       | CI      | -              | -       | -    |
| Performance (product baseline)                   | -       | CI+MAN  | -       | -              | -       | -    |
| Release-candidate readiness / declaration        | -       | -       | -       | CI+MAN         | -       | -    |
| Release-candidate provenance                     | -       | -       | -       | CI+MAN         | -       | CI+MAN |
| Draft product docs + release notes + rollback    | -       | -       | -       | MAN            | -       | -    |
| Reliability (sustained load) / chaos             | -       | -       | -       | -              | CI+MAN  | -    |
| Published product docs + release notes + rollback | -      | -       | -       | -              | -       | MAN  |
| Published version matrix                         | -       | -       | -       | -              | -       | CI+MAN |
| Final promotion approval                         | -       | -       | -       | -              | -       | MAN  |

Starting a campaign, declaring a product release candidate, and promoting the product are
deliberate actions by the product manager, never automatic side effects.

## References

- [Charmhub track + risk channel release model](https://juju.is/docs/juju/channel)
- [Charmed HPC contributing guide](https://github.com/canonical/hpc-team/blob/main/CONTRIBUTING.md)
- OO001, *Test plan format for OpenStack organization products*, defines the test
  plan types referenced in A.3.
- [pytest-jubilant-bdd](https://github.com/canonical/pytest-jubilant-bdd) YAML test
  plans (via pytest-gherkinator): the `type` / `risk` / `status` scenario
  classification used in A.3.
- CC008 (internal Google doc) defines the artifact / component / product hierarchy
  referenced in A.1.2; the same charm / component / product naming is used publicly
  for the [Observability Terraform modules](https://canonical.com/observability/docs/track-3.0/explanation/operations/terraform-module-versioning/).
