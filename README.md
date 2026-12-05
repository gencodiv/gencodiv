<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/gencodiv-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/gencodiv-banner-light.svg">
    <img alt="Genco Divrikli — Deterministic CLI tools, geometric engines, and local-first software" src="assets/gencodiv-banner-light.svg" width="800">
  </picture>
</div>

<p align="center">
  <a href="#projects">Projects</a> ·
  <a href="#selected-outputs">Selected outputs</a> ·
  <a href="#engineering-approach">Engineering approach</a>
</p>

Open-source tools built around deterministic arithmetic, fail-closed input validation, and reproducible outputs across procurement, finite-capacity scheduling, planar urban massing, and 3D garment geometry.

---

## Projects

<table>
  <tr>
    <td width="56" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/open-docket-mark-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="assets/open-docket-mark.svg">
        <img alt="Open Docket mark" src="assets/open-docket-mark.svg" width="40" height="40">
      </picture>
    </td>
    <td>
      <strong><a href="https://github.com/gencodiv/open-docket">Open Docket</a></strong> — <em>Go · Released on <code>main</code></em><br>
      Offline B2B RFQ landed-cost comparison CLI using exact rational arithmetic (<code>math/big.Rat</code>), pack rounding, MOQ rules, freight, and explicit FX tables across table, JSON, and CSV outputs.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/bobbin-works-mark-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="assets/bobbin-works-mark.svg">
        <img alt="Bobbin Works mark" src="assets/bobbin-works-mark.svg" width="40" height="40">
      </picture>
    </td>
    <td>
      <strong><a href="https://github.com/gencodiv/bobbin-works">Bobbin Works</a></strong> — <em>Rust · First release in review (<a href="https://github.com/gencodiv/bobbin-works/pull/1">PR #1</a>)</em><br>
      Finite-capacity production scheduling library and CLI over half-open UTC intervals, IANA daylight-saving shift materialization, downtime windows, and Theory of Constraints bottleneck detection.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/open-stoop-mark-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="assets/open-stoop-mark.svg">
        <img alt="Open Stoop mark" src="assets/open-stoop-mark.svg" width="40" height="40">
      </picture>
    </td>
    <td>
      <strong><a href="https://github.com/gencodiv/open-stoop">Open Stoop</a></strong> — <em>Python · Massing engine in review (<a href="https://github.com/gencodiv/open-stoop/pull/2">PR #2</a>)</em><br>
      Planar parcel massing engine in local metres that computes setback envelopes and compares candidate <code>slab</code> and <code>tower</code> massings against TAKS, KAKS, and height ceilings.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/button-studio-mark-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="assets/button-studio-mark.svg">
        <img alt="Button Studio mark" src="assets/button-studio-mark.svg" width="40" height="40">
      </picture>
    </td>
    <td>
      <strong><a href="https://github.com/gencodiv/button-studio">Button Studio</a></strong> — <em>Python + NumPy · Baseline in review (<a href="https://github.com/gencodiv/button-studio/pull/1">PR #1</a>)</em><br>
      Deterministic signed-distance gauge over watertight outward-oriented 3D meshes with fail-closed geometry validation and exact triangle–triangle intersection checks.
    </td>
  </tr>
  <tr>
    <td width="56" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/patch-porter-mark-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="assets/patch-porter-mark.svg">
        <img alt="Patch Porter mark" src="assets/patch-porter-mark.svg" width="40" height="40">
      </picture>
    </td>
    <td>
      <strong>Patch Porter</strong> — <em>TypeScript · Publication paused (local staging only)</em><br>
      Unofficial fork of <a href="https://github.com/pingdotgg/t3code">T3 Code</a> exploring policy-bounded PR triage and checkpointed maintenance bots; public release is currently paused while local work continues.
    </td>
  </tr>
</table>

---

## Selected outputs

### 1. Offline RFQ comparison (`open-docket`)

Try the built-in synthetic procurement scenario locally:

```bash
go install github.com/gencodiv/open-docket/cmd/open-docket@main
open-docket example --dir ./demo
open-docket compare --rfq demo/rfq.yaml --quotes demo/quotes.yaml --rates demo/rates.yaml --verbose
```

<p align="center">
  <img src="assets/open-docket-cli.png" alt="Captured terminal session showing open-docket generating demo YAML files and ranking VoltWorks GmbH first at 18796.32 USD landed cost" width="800">
</p>

### 2. Finite-capacity scheduling (`bobbin-works`)

Canonical Berlin shift schedule (`examples/berlin.json`) with planned `PM-01` downtime and deferred orders:

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bobbin-works-timeline-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/bobbin-works-timeline-light.svg">
    <img alt="Berlin shift schedule diagram showing Mill as the bottleneck at 111.1 percent demand with 09:00-09:30 PM-01 downtime and 5 units of C deferred to 2026-01-06" src="assets/bobbin-works-timeline-light.svg" width="800">
  </picture>
</div>

### 3. Planar parcel massings (`open-stoop`)

Generated from `open-stoop family fixtures/30x50.json --format json` (30 × 50 m parcel, 5 m setbacks, TAKS 0.40, KAKS 2.00, Hmaks 21 m):

<p align="center">
  <img src="assets/open-stoop-massing.png" alt="Three 3D isometric massings for the 30x50 m parcel: non-compliant maximum-envelope, compliant 5-floor slab, and compliant 6-floor tower inside the dashed setback boundary" width="800">
</p>

### 4. 3D signed-distance gauge (`button-studio`)

Watertight synthetic dress form (`2,306` vertices, `4,608` faces) with `+12 mm` normal-offset ease contours and verified `SignedDistanceField` ease/penetration vectors:

<p align="center">
  <img src="assets/button-studio-3d.png" alt="Three-panel 3D render of the Button Studio mannequin mesh, +12 mm ease shell with SDF contour rings, and verified ease (+162.66 mm) vs interior penetration (-116.47 mm) probe vectors" width="800">
</p>

---

## Engineering approach

- **Deterministic outputs** — exact rational money (`open-docket`), integer minute intervals (`bobbin-works`), planar local metres (`open-stoop`), and `float64` BVH queries (`button-studio`) rather than approximate heuristics.
- **Fail-closed validation** — unknown input fields, self-intersecting rings, unprojected CRS exports, overlapping downtime, and non-manifold or inverted meshes fail explicitly at the boundary.
- **Independent verification** — every repository documents hand-checkable acceptance examples alongside automated test suites.
