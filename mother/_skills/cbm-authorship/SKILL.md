---
name: cbm-authorship
description: Use when authoring or modifying CBM (Capability Bundle Materialization) leaves — `cbmProc.spcs` planted files, `cbmProc-seed.cs`, the `cbm_*` Cmnd classes, or the `cbmProc.control`/`cbmProc.status` gate files. Covers the two-tier CBM/CBS layering (CBM sits on top of CBS via subprocess; it does NOT duplicate CBS content), the `cbmProc.spcs`-as-pointer pattern (`capabilityName` + `cbsSpec`), the service/usage sbom split (`<name>-sbom.pcs` + `<name>Usage-sbom.pcs`, joined only by the CBS through a `<name>Cbs-sbom.pcs` bundle), the two `cbm_*` verb families (control/status + materialize-subprocess), gate-as-Cmnd-body rationale, `cbsSpec` resolution (absolute path OR basename-via-PATH), the non-invasive rule (never edit `cba_csu.py`, `cba_seed.py`, `cba_sysd_seed.py`, `cba_sysd_csu.py`; decided exceptions: the Materializer, the PlatformModel qualifier, pkgd units), the tree shape `<realm>[/<subRealm>...]/<machinery>/<name>` (machinery: `induct` no units, `sysd`, `hereWeb`, `hereMail`, `rpyc`), the PlatformModel qualifier (`cba_seed.setup(platformModels=)`, checked before the sbom) and pkgd units (`cba_sysd_seed.sysdUnitPkgd`: unit files that come with a package), and the Materializer itself: one CBS materialized from several leaves (e.g. a performer bound per branch: `collective/` loopback, `site/` the site's network), and the Perf/Inv split of an rpyc capability (`<name>Perf` and `<name>Inv`: two CBSs, two leaves), `cba_seed.setup(materializers=)`, `--materializer`, `{materializer}` in a `verifySpec`, `cbaMaterializer.rpycPerfBinding`. Load `spread-seeded-cs-commands` first for the underlying `.spcs` mechanism, and `walkable-tree-planting` if the CBM leaves will be walked from a branch.
---

# CBM (Capability Bundle Materialization) Authorship

BISOS ships **capabilities as bundles** — a systemd service + its sbom + its
DNS entry + its nginx vhost, all declared once and materialized in one shot
on a target host. The abstractions form a three-way triad:

| Term | Meaning | Concrete artifact |
|---|---|---|
| **CBA** | Capability Bundle *Abstraction* | The `bisos.capability` framework (`cba_seed.py`, `cba_sysd_seed.py`, `cba_csu.py`) |
| **CBS** | Capability Bundle *Specification* | A standalone executable `.pcs` file that declares one capability's contents. E.g. `/bisos/asc/web/bin/airflow-cbs.pcs`. |
| **CBM** | Capability Bundle *Materialization* | A `cbmProc.spcs` planted at a leaf in the CBM tree, gated by a `cbmProc.control` file. **Points to** a CBS, does not duplicate it. |

**The load-bearing principle:** *CBM sits on top of CBS. It does not
duplicate CBS content.* `cbmProc.spcs` is a **pointer** to a CBS executable,
plus a per-leaf gate. When the user runs `cbm_materialize` at the leaf,
CBM subprocess-invokes the CBS with `-i cbs_materialize`.

Getting this layering wrong (inlining CBS content into `cbmProc.spcs`) is
the primary mistake to avoid. Two CBSs for one capability is one too many.

**Creating a whole package** (repo, banna registrations, `<name>Info.py`, sboms, units,
vhost, CBS, admin CS, docs) for an open-source program is the `cbm-package-authorship`
skill; this one covers the CBM leaf and the sbom split it relies on.

The terms (Capability, CBA/CBS/CBM, the CBM tree, realms, capability types, CapabilityQualifiers and
CapabilityDisqualified) are defined once, in the modelAndTerminology panel, section "BISOS Capabilities,
CBMs and CapabilityQualifiers":
`/bisos/git/bxRepos/blee-binders/bisos-core/modelAndTerminology/_nodeBase_/fullUsagePanel-en.org`.
When this skill and the panel differ on a definition, the panel wins: fix this skill.

The layering (raw platform, generic packages as the base, `.internal` regression runs, niching and
CapabilityBPOs later) and the catalog of planted and planned leaves with their gates are in
`/bisos/git/bxRepos/bxGenesis/start/rawBisosCBMs/README.org`.
When you plant a leaf or change its gate, update that README's tables, `branchesOrdered` in the
`ftoBranchProc.spcs` of the leaf's branch (each walked directory has its own), and `cbmWalkOrder.spcs`
when no entry of it covers the leaf yet.

**The walk order** (since 2026-12-30, bisos.capability AI-WorkPlan.org 7.1). The tree reflects
customization domains, not run-time dependencies, so the order is stated at the tree's top:
`sys/cbm/cbmWalkOrder.spcs` (planted with `cbmWalkOrder-seed.cs`), two lists of `entry("<path>", "<why>")`:
`walkOrder` (materialized in order; an entry is a branch, walked in its `branchesOrdered`, or a single
leaf; entries may repeat) and `afterVerify` (materialized again after `fullyVerify`). An entry absent on
this platform is skipped; verify visits each leaf once. `sysCbmManage.cs -i fullyMaterialize` fails
without the file (no fallback). A leaf in a branch no entry covers is never materialized by the full
walk: add an entry, placed after what it needs *running* (what it needs *installed*, its sbom and
bootstrap bring). Check with `./cbmWalkOrder.spcs -i walkOrder_list` and `-i walkOrder_leaves`.
The earlier `earlierWalkRoots`/`laterWalkRoots` lists of `sysCbmManage_csu.py` are gone.

## The `cbmProc.spcs` file shape

A CBM leaf is a directory with two files, and optionally a third:

```
sys/cbm/<realm>[/<subRealm>...]/<machinery>/<capabilityName>/
├── cbmProc.spcs           # THE pointer + atexit hook (executable)
├── cbmProc.control        # gate state: available | enabled | disabled
└── cbmBootstrap-sbom.pcs  # optional: what the CBS needs first (executable)

/bisos/var/cbm/<leafRel>/  # the host's record of this leaf, NOT in the leaf
├── cbmProc.status         # append-only outcome log (machine-written)
└── leaf -> <the leaf>     # which clone wrote last
```

`<leafRel>` is the leaf's resolved path relative to `/bisos/git/<vcMode>/bxRepos/`, with the
vcMode dropped (an anon and an auth clone share one status); outside bxRepos, `_abs_/<path>`.
The leaf is often a read-only anon clone of a `bro_` repo, so nothing may be written in it
(before 2026-11-24 the status was, and every leaf failed with `PermissionError` on a fresh
Raw-BISOS). `cbmProc.status` is in the `bro_` repo's `.gitignore`.

### The bootstrap sbom: `cbmBootstrap-sbom.pcs`

What the capability needs installed before its CBS can even be found. Phase 1 (bxGenesis/base
3.1.2): pip packages only, into `bisos3`; the git clones are the platform's (bisos.common's
registry, or bsip4's `bxRepos-gitist.pcs` for repos beyond it). Typical content, for a CBS in a
pip package --- then `cbsSpec` is the CBS's basename, found on PATH once installed:

```python
from bisos.sbom import pkgsSeed  # pkgsSeed.plantWithWhich("seedSbom.cs")
pp = pkgsSeed.pipPkg
pkgsSeed.setup(pipPkgsList=[pp("bisos.kafka")], virtenv="/bisos/venv/py3/bisos3")
```

`cbm_bootstrap` runs `./cbmBootstrap-sbom.pcs -i sbom_fullUpdate`; `cbm_materialize`,
`cbm_reMaterialize` and `cbm_sbom` run it first (after the gate). On a dev host `dev-bisos3` is
first on PATH, so the editable package still wins over the PyPI copy the bootstrap adds to `bisos3`.

The `cbmProc.spcs` body is intentionally short. Airflow as canonical
example:

```python
#!/usr/bin/env python

# atexit hook: register cbmProc-seed.cs as this file's seed
from bisos.capability import cbmProc_seed  # noqa: F401  _atExit_

# declare capability + point to CBS
from bisos.capability import cbmProc_seedInfo
cbmProc_seedInfo.setup(
    capabilityName="airflow",
    cbsSpec="airflow-cbs.pcs",   # basename form (PATH-resolved)
    # cbsSpec="/bisos/asc/web/bin/airflow-cbs.pcs",  # absolute-lock alternative
)
```

**Do NOT** include `cba_seed.setup(...)`, `cba_sysd_seed.setup(...)`,
`sysdUnitsList=[...]`, or any other CBS content in the `cbmProc.spcs`.
Those live in the CBS file (`airflow-cbs.pcs`) which stays put.

## Service and usage sboms: two per capability, joined by the CBS

A capability package that runs a service (a CBS with sysd units) usually has
two sides: running the service, and using it. Keep them in two sboms:

| sbom | Holds | Example (bisos.kafka) |
|---|---|---|
| `<name>-sbom.pcs` | The service: runtime, binaries, account, config, data init | `kafka-sbom.pcs` (JRE, Kafka, Kafbat UI, storage format) |
| `<name>Usage-sbom.pcs` | What a host needs to *use* the service, local or remote: client libraries, build deps, auth tooling | `kafkaUsage-sbom.pcs` (librdkafka built with Kerberos) |

Rules:

- **The service sbom does NOT pull in the usage sbom** (no `sbomsList` entry
  for it). Materializing only the server is a normal, supported case, and a
  host that only uses a remote service runs only the usage sbom.
- **The CBS is what does both.** It materializes the capability as a whole.
- **Name the usage side "Usage", not "Client".** "Client" is fine where the
  scope is wider than one service (e.g. `bisos.postgres`'s
  `dbClients-sbom.pcs` covers SQL clients generally); for one service's own
  usage side, use `<name>Usage-sbom.pcs`.
- Python client packages still go into each consumer's own virtenv, not into
  the usage sbom; the usage sbom supplies what they build or run against.

**How the CBS names both today.** `cba_seed.setup(sbom=...)` takes *one*
string, and `cbs_sbom` runs it as `{sbom} -i sbom_fullUpdate`. So add a third,
package-less bundle sbom, `<name>Cbs-sbom.pcs`, whose `sbomsList` names the
service sbom then the usage sbom, and point the CBS at it:

```python
# kafkaCbs-sbom.pcs
_binDir = pathlib.Path(__file__).resolve().parent
pkgsSeed.setup(sbomsList=[
    pkgsSeed.sbomSpec(str(_binDir / "kafka-sbom.pcs")),
    pkgsSeed.sbomSpec(str(_binDir / "kafkaUsage-sbom.pcs")),
])

# kafka-cbs.pcs
cba_seed.setup(seedType="systemd", sbom="kafkaCbs-sbom.pcs", assemble="kafka-assemble.cs", ...)
```

Do NOT pack two commands into the `sbom=` string (`"a-sbom.pcs -i
sbom_fullUpdate && b-sbom.pcs"`): it works only because the string is pasted
into bash. Making `cba_seed.sbom` accept a list is the real fix; it is a
framework change (see the non-invasive rule below) and is recorded in
`AI-Outputs.org` (`:REPO:` capability). When it lands, retire the bundle sbom.

Caveat: `sbomSpecs_fullUpdate` in `bisos.sbom` reports a failed sub-sbom and
carries on, and `g_csMain` exits 0 regardless (see below), so a failure in the
service sbom does not stop the usage sbom or the CBS's later steps. Read the
output.

## `cbsSpec` resolution

`resolveCbsSpec()` in `cbmProc_seedInfo.py` applies one clear rule (no magic):

- **Contains `/` or starts with `~`** → treat as explicit path. Expand `~`,
  `.resolve()` for symlinks, require the file to exist. Use this to **lock**
  a specific location.
- **Bare basename** → `shutil.which()` against `$PATH`. Use this when the
  CBS is expected to be on PATH via deployment.

Both are supported deliberately. Basename is the default for portability;
absolute is available for pinning.

An absolute `cbsSpec`, and any link or path a leaf commits, names the canonical
`/bisos/git/bxRepos/...`: never `/bxRepos/...` (a convenience link that a fresh
install does not have) and never `/bisos/git/auth/...` or `/anon/...` (one vcMode
only). Both broke the pals leaf on a fresh VM install (bxGenesis/base 3.2.2).

Unresolvable specs raise `ValueError` with an actionable message and
write a `failed: ... cbsSpec-unresolvable: ...` line to `cbmProc.status`.
Do NOT catch and hide these errors.

## Two `cbm_*` verb families

The `cbmProc.spcs` leaf's **public interface** is `cbm_*` only. The
`cbs_*` verbs from `cba_csu.py` remain reachable at the leaf's csuList
for anyone who really wants ungated raw access, but the leaf advertises
only `cbm_*` in its examples and `walkExamples()`.

### Family 1: Control / Status (gate manipulation — never gated themselves)

| Cmnd | Purpose |
|---|---|
| `cbm_control` | Read (0-arg) or write (1-arg: `available`/`enabled`/`disabled`) the `cbmProc.control` file |
| `cbm_status` | Print the path and contents of this leaf's `/bisos/var/cbm/.../cbmProc.status` |
| `cbm_bootstrap` | Run the leaf's `cbmBootstrap-sbom.pcs` (not gated) |
| `cbm_isEnabled` | Predicate; `opResults` = `True` iff enabled |
| `cbm_enable` / `cbm_disable` / `cbm_available` | Write state (convenience wrappers over `cbm_control`) |

`cbm_disable` is **passive** — the walker will skip this leaf, but no
teardown fires. To actually un-materialize a previously-materialized
capability, run `cbm_unMaterialize` explicitly.

### Family 2: Materialize (subprocess-dispatch to CBS — gated)

| Cmnd | Subprocess-invokes |
|---|---|
| `cbm_materialize` | `cbsSpec -i cbs_materialize` |
| `cbm_reMaterialize` | `cbsSpec -i cbs_reMaterialize` |
| `cbm_unMaterialize` | `cbsSpec -i cbs_unMaterialize` |
| `cbm_sbom` | `cbsSpec -i cbs_sbom` |

Every verb in this family goes through `_dispatchCbs()` in `cbmProc_csu.py`:

```
1. controlRead(plantDir); if not Enabled → statusWrite skip; return
2. resolveCbsSpec(); on failure → statusWrite failure; return bad outcome
3. subprocess.run([cbsExec, '-i', verb], check=False)
4. statusWrite "ran: <verb> ok" or "ran: <verb> failed rc=<n>"
```

Initial state after planting: `cbmProc.control = available`. First
`cbm_materialize` is a no-op skip until someone runs `cbm_enable`.
That's safety by design — no capability materializes just because its
leaf got planted.

## Gate design: as Cmnd body, NOT as `__main__` interceptor

The gate check lives **inside each Family-2 Cmnd's body**, via
`controlRead(plantDir)`. Not in `if __name__ == '__main__':` before
`g_csMain`.

Reason: doing gate-in-`__main__` requires `sys.exit(0)` on skip, which
produces a `SystemExit: 0` traceback in the terminal (BISOS treats bare
`sys.exit` inside `.spcs` invocation paths as an exception path). Ugly.

Doing gate-in-Cmnd-body:
- Uses `cmndOutcome.set(opError=Success, opResults="skipped: ...")` to return normally
- Never touches `sys.exit`
- Family-1 verbs (`cbm_enable` etc.) bypass the gate naturally — they don't call `_dispatchCbs()`

If a fresh Claude reviews `cbmProc-seed.cs`, they'll see NO gate logic there.
`_applyControlGate()` deliberately does not exist. That's correct.

## Non-invasive rule (LOAD-BEARING)

`bisos.capability` ships with existing files that are used by other systems.
Do **not** edit them when adding CBM machinery:

| File | Why it must stay untouched |
|---|---|
| `cba_csu.py` | Provides `cbs_load`, `cbs_sbom`, `cbs_assemble`, `cbs_materialize`, `cbs_reMaterialize`, `cbs_unMaterialize`, `cbs_deMaterialize`, `cbs_type`, `cbs_isMaterialized`, `cbmSymlinkToThisCbs`. Used by existing CBS files like `airflow-cbs.pcs`. |
| `cba_seed.py` | `CbaSeedInfo` singleton + `setup()` used by every CBS file. |
| `cba_sysd_seed.py` | `SysdUnit`, `SysdSeedInfo`, `sysdUnit()` factory, `setup(sysdUnitsList=...)`, `plantWithWhich("cba-sysd.cs")`. Used by every systemd CBS. |
| `cba_sysd_csu.py` | Existing `sysdUnitsProc` Cmnd. |
| `cbm_csu.py` | Existing `cbmBase`, `processCbs` Cmnds. |

The CBM layer is additive: it adds `cbmProc_seedInfo.py`, `cbmProc_seed.py`,
`cbmProc_csu.py`, `cbmProc-seed.cs`, and does its work by *composition* in
`cbmProc-seed.cs`'s csuList — not by modification.

One decided exception (Mohsen, 2026-12-28): the Materializer is a CS param, so `cba_seed.py`
(`setup(materializers=)`) and `cba_csu.py` (`cbs_materialize`, `cbs_assemble`, `cbs_reMaterialize` take
`--materializer`) were changed, beside the new `cbaMaterializer.py`. Existing CBSs are unaffected (they
accept the param and ignore it). Decided exceptions (Mohsen, 2026-12-29): the PlatformModel qualifier
(`cba_seed.setup(platformModels=)`, checked in `cbs_materialize`, beside the new `cbaPlatformModel.py`) and
pkgd units (`SysdUnit.pkgd`, `cba_sysd_seed.sysdUnitPkgd()`, and `sysdUnitsProc`'s status/ensure for them).
Any other change to these files still needs the user's decision.

## Known gotcha: `cba_sysd_seed.plantWithWhich("cba-sysd.cs")`

`cba_sysd_seed.plantWithWhich()` is hardcoded (line ~261) to accept only
`"cba-sysd.cs"` as its argument — any other value silently returns
without planting. If a naive `cbmProc.spcs` calls
`cba_sysd_seed.plantWithWhich("cbmProc-seed.cs")`, it will do nothing and
the seed binding fails silently.

**Workaround:** don't use it. `cbmProc.spcs` uses `cbmProc_seed`'s own
atexit registrar (imported via `from bisos.capability import cbmProc_seed`)
which binds the .spcs to `cbmProc-seed.cs`. This is one reason CBM has
its own tiny `cbmProc_seed.py` module.

Modernizing `cba_sysd_seed.plantWithWhich()` to accept any seed name is a
future task; the workaround costs nothing in the meantime.

## Known limitation: `g_csMain` exit-code propagation

`bisos.b.cs.main.g_csMain` currently exits 0 even when a Cmnd raises or
sets `opError=Failure`. This means `_dispatchCbs()` can see subprocess
`rc=0` for a `cbsSpec -i cbs_materialize` that internally failed
(because the CBS's own Cmnd returned failure but g_csMain still exited 0).

Result: `cbmProc.status` may report `ran: cbs_materialize ok` when the
underlying materialization actually failed. Same limitation flagged in
`bisos.fileObj` Stage 2 #C TODO. Do NOT try to work around it locally
in `cbmProc_csu.py`; the fix belongs in `bisos.b` and applies to every
downstream consumer.

For now: users who need to know if materialization actually succeeded
should inspect the CBS's own output (e.g. by capturing stderr from the
subprocess), not trust the top-line `cbmProc.status` line.

## `cbmProc.control` and `cbmProc.status` file formats

**Plain text, NOT JSON** (per explicit design decision — revisit if state
outgrows single-word semantics).

- `cbmProc.control` — one word on one line: `available` / `enabled` / `disabled`.
  Absent file → treated as `available` (safe default). Unknown value → also
  treated as `available` (safe fallback, no raise; callers may be about to
  fix it via `cbm_control <value>`).
- `cbmProc.status` — append-only log, ISO-timestamp + one-line message per
  event:
  ```
  2026-08-15T17:47:50  skipped: control=available at cbs_materialize
  2026-08-15T17:47:51  failed: cbs_materialize cbsSpec-unresolvable: ...
  2026-08-15T17:48:05  ran: cbs_materialize ok
  ```

If either format needs to become richer (per-aspect fields, structured
schemas), the change is scoped to `controlRead/Write` + `statusRead/Write`
in `cbmProc_seedInfo.py`. Callers deal in `ControlState` enum values, not
raw strings.

## The canonical exemplar

Airflow at:
```
/bisos/git/auth/bxRepos/bxObjects/bro_rawBisos/bro_rawBisosPlatform/sys/cbm/collective/hereWeb/airflow/
```

Contents:
- `cbmProc.spcs` — pointer to `airflow-cbs.pcs` (basename, on PATH from `bisos.airflow`)
- `cbmProc.control` — its gate
- `cbmBootstrap-sbom.pcs` — `pp("bisos.airflow")` into `bisos3`

Walked from the parent by:
```
/bisos/git/auth/bxRepos/bxObjects/bro_rawBisos/bro_rawBisosPlatform/sys/cbm/collective/ftoBranchProc.spcs
```

Which imports `bisos.capability.cbmProc_seedInfo.leafProcessorNames()` and
`walkExamples()` to wire `bisos.fileObj`'s walker to detect CBM leaves
and render `cbm_*` walk examples.

Verify suite (54 assertions covering singleton, cmnd presence, control/status
roundtrips, paramsFromPlantPath, walkExamples coverage, and cbsSpec
resolution across absolute/slash/basename forms):
```
/bisos/git/auth/bxRepos/bisos-pip/capability/py3/tests/verify.sh
```

## A new bisos-pip package as a capability

When a new `bisos.<name>` package is added, bring it in formally, in this order:

1. **Clone list.** Add `<org>/<repo>` to bsip4's `bxRepos-gitist.pcs` (repos beyond bisos.common's
   registry), so every platform clones it.
2. **Capability features in the package.** `py3/bin/<name>-cbs.pcs` (the CBS) and
   `<name>-assemble.cs`, whose `toolchainCheck` (run by `fullUpdate`) checks what the sbom installed
   and ends with one line `<name> verify: ok` or `<name> verify: fail, missing ...`: `cbm_verify`
   reads that line through the leaf's `verifySpec="<name>-assemble.cs -i toolchainCheck"`.
3. **The leaf**, as below (e.g. `collective/induct/<name>/` for a non-service package).
4. **The records**: the catalog README's table, the branch's `branchesOrdered`, and a
   `cbmWalkOrder.spcs` entry when none covers the leaf (see above).

A package not yet on PyPI cannot be bootstrapped (`pp("bisos.<name>")` would fail): give the leaf
an absolute `cbsSpec` (`/bisos/git/bxRepos/bisos-pip/<name>/py3/bin/<name>-cbs.pcs`) and no
`cbmBootstrap-sbom.pcs`, and say so in the leaf's docstring. The CBS still names its sbom and
assemble by basename, so the clone must be installed (`pypiProc.sh -i pkgReInstall`) after new
`py3/bin` scripts. Once released: a bootstrap and a basename `cbsSpec`. Convert the leaf in the session
that releases the package: until then it fails on any fresh platform, where the clone is not installed
(av, netbox, kvm, 2026-12-29: `av-sbom.pcs: command not found`, `No module named 'bisos.kvm'`). A leaf
whose bootstrap needs new files is pushed only after the release that carries them.

## One CBS, several leaves: the Materializer

*An rpyc performer and its invokers are two capabilities, not one CBS with two variants* (2026-12-30,
Mohsen): `<name>Perf` and `<name>Inv`, each with its own CBS and assemble (`<name>Perf-cbs.pcs`,
`<name>Perf-assemble.cs`, `<name>Inv-cbs.pcs`, `<name>Inv-assemble.cs`) and its own leaf
(`collective/rpyc/facterPerf/`, `collective/rpyc/facterInv/`; `site/rpyc/siteRegistrarsPerf/`,
`collective/rpyc/siteRegistrarsInv/`). The Inv CBS is `induct` (no unit, often no sbom) and is walked
after its Perf. The Materializer below is still how a Perf binds (collective: loopback; site: the site's
network) and how a CBS refuses a branch it does not belong to; it is not how Perf and Inv are told apart.

The *Materializer* is a CapabilityQualifier: the branch of the CBM tree that requests a
materialization, `<bxo>:<realm>/<capabilityType>` (e.g. `bro_rawBisosPlatform:site/rpyc`), read from the
leaf's path. Model, Abode and Purpose are the platform's (the same for every CBS on it); the
Materializer is the request's, so one CBS can be materialized differently from two leaves. Term:
modelAndTerminology panel, `Materializer` and `Rpyc-Reach`; code: `bisos.capability.cbaMaterializer`.

- Every leaf runs `<cbs> --materializer=<value> -i <verb>`; a CBS run directly has `direct` (realm
  `collective`). A CBS that declares nothing ignores it.
- A CBS opts in: `cba_seed.setup(..., materializers={"site": "systemd", "collective": "systemd"})`. Then
  another realm is CapabilityDisqualified (`cbs_qualify` says so; the leaf is skipped with status
  `disqualified:`), the realm's seedType decides whether units are installed, and the assemble is run as
  `<assemble> --materializer=<value> -i fullUpdate`. A CBS for one realm declares just that one
  (`siteRegistrarsPerf-cbs.pcs`: `{"site": "systemd"}`).
- Its assemble must accept the param: `"bisos.capability.cbaMaterializer"` in its csuList (regenerate
  `csuListProc`), and `:parsOpt "materializer"` on `fullUpdate`, `verify` and what they call; branch on
  `cbaMaterializer.realmOf(materializer)`. Never forward `--materializer` to an assemble that does not
  declare it: it refuses the unknown param.
- A leaf's `verifySpec` may name `{materializer}`: `"<name>-assemble.cs --materializer={materializer} -i verify"`.
- An rpyc performer's SAP is bound by `cbaMaterializer.rpycPerfBinding(materializer)` -> `(perfIpAddr,
  accessControl)`, given to `cs.ro`'s `ro_sapCreate` (`--perfIpAddr`, `--accessControl`): loopback on
  Generic-Public and for `collective`; a sited Inner Rim `site` binding is not implemented (it raises).
- A site-realm leaf (`sys/cbm/site/<type>/<name>/`) lives in the platform's own tree; on a sited
  platform only the platform that serves the site enables it. On Generic-Public, `/bisos/site` is the
  dummy site `bro_rawBisosSite`: enable both leaves, and the platform serves and uses its own site, so the
  sited path is regression-tested on one machine (a site store there is a bro_ whose writes `.gitignore`
  ignores, e.g. `bro_rawBisosSiteRegistrars`).

Exemplars (2026-12-30): bisos.facter's `facterPerf-cbs.pcs` (materializers collective and site) and
`facterInv-cbs.pcs`; bisos.siteRegistrars's `siteRegistrarsPerf-cbs.pcs` (site) and
`siteRegistrarsInv-cbs.pcs` (collective), each with its `-assemble.cs`.

## Where it may run: the PlatformModel qualifier; units that come with packages (pkgd)

The PlatformModel is detected (bisos.platform `platformBxo.platformModelDetect()`): exactly one value of a
closed enum or an error, dotted and lowercase --- `pure`, `host.kvm`, `guest.<vm>`,
`container.<engine>.<sysd|confined>` (`platformBxo.cs -i platformModel`). Terms: modelAndTerminology panel,
`PlatformModel`, `CapabilityQualifier`.

- A CBS that applies only to some platforms declares glob patterns:
  `cba_seed.setup(..., platformModels=["pure", "host.*", "guest.*"])`. `cbs_materialize` checks the detected
  model *before the sbom* and reports CapabilityDisqualified (a usage error) otherwise. None: any platform.
  Keep the patterns in the package's Info module, and reuse them in the assemble's checks
  (`cbaPlatformModel.qualify(patterns)` -> `(qualified, model)`).
- Units whose files come with an apt package (docker.service, libvirtd.socket) are *pkgd*:
  `cba_sysd_seed.setup(sysdUnitsList=[cba_sysd_seed.sysdUnitPkgd("docker.service"), ...])`. ensure
  enables and starts them (`sudo systemctl enable --now`), status shows them; no seeded `-sysd.pcs`. Such a
  CBS is `seedType="systemd"` and its leaf goes under a `sysd` machinery.
- `cbs_materialize` runs the sbom, then the assemble's `fullUpdate`, then the units: checks of the units
  belong in a separate `fullVerify` (the leaf's `verifySpec`), not in `fullUpdate`.

Exemplars (2026-12-29): `bisos-pip/dockerProc/py3/bin/dockerProc-cbs.pcs` (pure, host.*, guest.*) and
`bisos-pip/kvm/py3/bin/kvm-cbs.pcs` (pure, host.kvm), leaves `platform/virt/sysd/{dockerProc,kvm}/`.

## When authoring a NEW CBM leaf

A placeholder (a capability declared, not yet specified) is a directory with a `README.org` only:
without `cbmProc.spcs` every walk passes it by, as it passes a new realm or machinery directory that
has no `ftoBranchProc.spcs` and is in no `branchesOrdered` or walk-order entry. List placeholders in
the catalog's "Declared, Not Yet Specified"; check with `walkOrder_leaves` that no walk changed.

Steps (in order):

1. **Create the CBS first, if it doesn't exist.** A `-cbs.pcs` file that
   uses `cba_seed.setup()` + (typically) `cba_sysd_seed.setup(sysdUnitsList=...)`
   + `cba_sysd_seed.plantWithWhich("cba-sysd.cs")`. Standalone executable,
   invocable as `./foo-cbs.pcs -i cbs_materialize`. Put it wherever your
   convention dictates: the `py3/bin/` of the bisos-pip package that provides the capability
   (`bisos.webCap` for nginx, reactPlus, django, gunicorn; moved there from `/bisos/asc/web/bin/`
   on 2026-10-18).
2. **Choose realm, sub-realms and machinery** for the CBM leaf:
   `sys/cbm/<realm>[/<subRealm>...]/<machinery>/<capabilityName>/`. Realms today:
   `platform`, `site`, `pals`, `user`, `collective`. Sub-realms group within a realm (optional; e.g.
   `platform/virt`: what makes the platform an enclosure of others). The machinery is what is in use:
   `induct` (no units), `sysd` (units run), `hereWeb` (sysd + nginx + `.internal`), `hereMail`, `rpyc`
   (sysd + a SAP). The Materializer is `<bxo>:<realm>[/<subRealm>...]/<machinery>`; each new directory
   level that is walked gets its own `ftoBranchProc.spcs`.
3. **Write the leaf's `cbmProc.spcs`** — the ~10-line pointer. Set
   `capabilityName` and `cbsSpec`. `chmod +x` it.
4. **Create `cbmProc.control`** with contents `available` (initial safe state).
5. **Write `cbmBootstrap-sbom.pcs`** if the CBS needs packages the platform does not install
   (`chmod +x`). Do NOT create a `cbmProc.status`: it is written under `/bisos/var/cbm/`.
6. **Test:**
   - `./cbmProc.spcs` → bare menu (verifies seed loads)
   - `./cbmProc.spcs -i cbm_control` → prints `available`
   - `./cbmProc.spcs -i cbm_materialize` → should skip + audit to `.status` (`cbm_status` shows where)
   - `./cbmProc.spcs -i cbm_enable` → flips to `enabled`
   - `./cbmProc.spcs -i cbm_materialize` → subprocess-invokes CBS
   - On a platform the CBS must refuse (e.g. developing in a container): first check
     `cbaPlatformModel.qualify(patterns)` in Python says False, then `cbm_enable`, `cbm_materialize`
     (expect CapabilityDisqualified before the sbom), `cbm_available` again. Read the output, not the
     status log: it says `ran: cbs_materialize ok` anyway (g_csMain's exit code).
7. **If the leaf will be walked**, ensure a `ftoBranchProc.spcs` exists at
   an ancestor directory. See `walkable-tree-planting` skill.

## A non-service capability (`induct`)

For an install with no units (a desktop tool, a per-user setup), the CBS is
`cba_seed.setup(seedType="induct", sbom=..., assemble=...)` plus
`cba_sysd_seed.plantWithWhich("cba-sysd.cs")`, and no `cba_sysd_seed.setup(...)`.
`cbs_materialize` then runs `<sbom> -i sbom_fullUpdate` and `<assemble> -i fullUpdate`,
and skips the units because the type is not `systemd`. The leaf goes under
`collective/induct/<name>/`.

- Leave `materialize=None`: a value there is only *printed* by `cbs_materialize`
  ("We should execute that function or script."), and the sbom and the assemble are skipped.
- Per-user steps (`~/.config`, `~/.claude`, VS Code extensions) belong in the assemble,
  which refuses root; the sbom uses `sudo` itself for apt. Materialize as that user.
- Give the assemble a read-only `fullCheck` beside `fullUpdate`: it is how a run (or a
  user) sees what materializing would change.
- `cba_assemble.cbaAssemble.assemblerType` is read by nothing; leave it out.
- In the assemble's checks, judge a probe by its exit status or its last line, never by exact
  stdout: libraries print banners (`import pygame` prints "Hello from the pygame community"), and
  an exact match then reports a present module as missing.
- `collective/induct` has its own `ftoBranchProc.spcs`, walked first (before `collective/sysd` and
  `hereWeb`); a new leaf goes into its `branchesOrdered`.

Exemplar (2026-11-01): `bisos-pip/vscodeClaude/py3/bin/vscodeClaude-cbs.pcs`,
`vscodeClaude-assemble.cs`, leaf `collective/induct/vscodeClaude/`.

**An induct that builds artifacts** (images, boxes) from a data repo. Exemplars: containerImages
(bisos.dockerProc, `bro_dockerfiles`) and kvmImages (bisos.vagrantBaseBoxes, `bro_vagrantDebianBaseBoxes`),
leaves under `platform/virt/induct/`.
- The builder is the account whose store the consumer reads: rootless podman and Vagrant
  (`~/.vagrant.d`) keep per-user stores, so build as the account that later runs the images or boxes.
  Name it in `<name>Info.py` (`builder`); the assemble refuses any other account.
- Build in a copy under `/bisos/var/...`, never in the data repo's clone (often a read-only anon
  clone): tools such as packer write their output, caches (the ISO) and the artifact into their
  working directory. Keep the path's tail if the tool parses it.
- A distro ISO pinned to a point release rots (it moves to `archive/`): resolve the current one and its
  checksum from the release's `SHA256SUMS` at build time and pass them as variables (`PKR_VAR_*`).
- A data repo needed only by the assemble is cloned by it when missing, not added to the clone list.
- "On a box only" is `platformModels=["pure", "host.kvm"]`.
- packer-plugin-qemu's UEFI defaults are `/usr/share/OVMF/OVMF_CODE.fd` and `OVMF_VARS.fd`; Debian 13's
  ovmf has only `OVMF_CODE_4M.fd` and `OVMF_VARS_4M.fd`: set `efi_firmware_code` and `efi_firmware_vars`.
- The artifacts' users are bisos/raw's `rawBuild*` commands (`/bisos/core/raw/rebuild`): `rawBuildContainer.cs`
  runs the images, `rawBuildGuest.cs` the boxes (guest leaves in `bro_rawBisos`). Read its AI-WorkPlan.org
  before designing how an artifact is run: its plans are there. Verify an artifact by using it --- kvmImages
  boots a new guest instance (`create`, `reach`, `halt`) and its verify reads `guestVerify`'s last line.
- Call a command that no pip package installs (`/bisos/core/raw/bin`, `/bisos/core/raw/rebuild`) by its full
  path: those directories are on PATH only in an interactive BISOS shell (bsip4 `ocp-general.sh`), and a
  materialization may not run in one.

## Supplementary groups a capability brings

A package that creates a group (docker, libvirt, kvm) is the capability that adds it, not bsip's
central `supplementaryGroupsList`: name the groups in `<name>Info.py` (`groups = ["docker"]`), call
`cba_groups.groupsAdd(groups, platformAccts.capabilityGroupsAccts())` in the assemble's `fullUpdate`
(after the sbom created the group) and `cba_groups.groupsCheck(...)` in its verify. The accounts come
from bisos.banna `platformAccts` (bisos, bystar). Membership is read from `/etc/group`, not `id`: a
process keeps the groups it started with, so a new member has the group only in a new login; a step
that needs it in the same run goes through `sudo -u <acct>` or `sg <group>`. Exemplars:
`dockerProc-assemble.cs`, `kvm-assemble.cs` (`groupsUpdate`, `groupsCheck`).

## What NOT to do

- Do NOT include `cba_seed.setup(...)` or `cba_sysd_seed.setup(...)` in a
  `cbmProc.spcs`. CBS content lives in the CBS file, not the CBM leaf.
- Do NOT edit `cba_csu.py`, `cba_seed.py`, `cba_sysd_seed.py`,
  `cba_sysd_csu.py`, or `cbm_csu.py` beyond the decided exceptions (see the
  non-invasive rule). These ship as-is; CBM composes them, not modifies them.
- Do NOT add gate logic to `cbmProc-seed.cs`. Gate lives in Cmnd bodies.
  If you see `_applyControlGate()` or `sys.exit(0)` there, that's a
  regression to the earlier (rejected) design.
- Do NOT use JSON for `cbmProc.control` or `cbmProc.status`. Plain text.
- Do NOT catch `ValueError` from `resolveCbsSpec()` and hide it. That
  error is how a user learns their PATH is wrong or their CBS moved.
- Do NOT name `/bxRepos/...` or `/bisos/git/auth/...` in a leaf, a link or a
  CBS's own files (`package.json` `file:` dependencies included): use
  `/bisos/git/bxRepos/...`, or a basename on PATH.

## References

- Framework source: `/bisos/git/auth/bxRepos/bisos-pip/capability/`
- CBM files (four, all added additively): `cbmProc_seedInfo.py`,
  `cbmProc_seed.py`, `cbmProc_csu.py`, `cbmProc-seed.cs`
- Airflow exemplar:
  `/bisos/git/auth/bxRepos/bxObjects/bro_rawBisos/bro_rawBisosPlatform/sys/cbm/collective/hereWeb/airflow/`
- Legacy CBS (unchanged; do not modernize casually):
  `/bisos/asc/web/bin/airflow-cbs.pcs`
- Verify suite: `bisos.capability/py3/tests/verify.sh`
- Related skills: `spread-seeded-cs-commands` (underlying `.spcs` mechanism),
  `walkable-tree-planting` (walking CBM leaves from a branch),
  `seeded-cs-commands` (the `.pcs` mechanism CBS files use)
- Platform README explaining realms + capability types:
  `/bisos/git/auth/bxRepos/bxObjects/bro_rawBisos/bro_rawBisosPlatform/README.org`
