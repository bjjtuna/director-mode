# Domain Translation Reference (Starter Examples Across Fields)

> These rows are **starter examples**, not a closed list. Apply the same **Plain English → Senior Technical Spec + Measurable Check** pattern to *any* domain the user brings up.

---

## 1. Software Engineering, Backend & QA

| Plain-English Direction | Senior Technical Spec | Verification Check |
|---|---|---|
| *"Test it like a regular person would."* | Run a **deterministic user-journey E2E test** on a clean browser profile (fresh state, zero dev shortcuts) across desktop & mobile viewports, asserting zero uncaught console/network errors. | Automated Playwright/CDP run + screenshots of every transition. |
| *"Don't let it charge twice if I click fast."* | Enforce **idempotent, lock-guarded mutations** keyed by a unique `requestId` / `transactionId`, with pending-state UI disable and server-side atomic deduplication. | Concurrent double-submit test proving exactly 1 write/charge. |
| *"It works on my page but breaks when I refresh."* | Fix **state persistence & hydration parity**: validate serialized schema on load, handle corrupt storage gracefully with backup/fallback, and keep URL/storage/memory in sync. | Hard-reload E2E test + corrupt-storage recovery test. |
| *"Two parts of the app disagree on the same number."* | Enforce **Single Source of Truth (SSOT)**: extract one shared pure predicate/selector imported by both UI and business logic; delete duplicated threshold math. | Unit test asserting UI predicate === domain predicate across boundary inputs. |

---

## 2. Game Development, 3D Art & Physics

| Plain-English Direction | Senior Technical Spec | Verification Check |
|---|---|---|
| *"Don't make buildings look like hollow film sets."* | Author **closed manifold 3D geometry** with non-inverted face normals, terrain-raycast grounded plinths, and matched physics collision hulls (`seen = felt`). | 360° orbital check + on-foot perimeter walk. |
| *"Signs and walls look blurry up close."* | Enforce **minimum texel density (`>= 512 px/m`)** at player walk-up distance, crisp mipmaps with anisotropic filtering, and zero non-uniform UV stretching. | Close-up `1.5 m` capture on High and Baseline quality tiers. |
| *"The character's clothes tear or stick together."* | Enforce **per-limb vertex weight isolation** (zero cross-limb weight bleed) and positive radial garment clearance over base body layers across full animation ROM. | Extreme-pose motion strip (idle, walk, sit, kick) across all LOD tiers. |
| *"Keep it smooth on phones without crashing."* | Enforce **mobile GPU/VRAM & memory-pressure budgets**: cap concurrent asset decodes, dispose offscreen textures on scene switch, and deliver compressed production bundles. | Cold-load bytes, peak texture MB, and p50/p95/p99 frame times on target device. |

---

## 3. UI/UX, Product & Design

| Plain-English Direction | Senior Technical Spec | Verification Check |
|---|---|---|
| *"The screen feels messy and confusing."* | Establish **clear visual hierarchy**: single primary CTA, progressive disclosure for secondary actions, consistent `8 px` spacing grid, and WCAG AA `>= 4.5:1` contrast. | Side-by-side desktop (`1440×900`) & mobile (`390×844` / `844×390`) audit. |
| *"It's hard to tap on a phone."* | Enforce **mobile touch ergonomics**: `>= 44×44 CSS px` interactive hit targets, safe-area inset padding, zero overlapping hitboxes, and explicit focus/active states. | Bounding-box overlap check + touch viewport walkthrough. |

---

## 4. Writing, Strategy & Operations

| Plain-English Direction | Senior Technical Spec | Verification Check |
|---|---|---|
| *"Make this post go viral / sound good."* | Apply **high-conversion direct-response structure**: 1-sentence pattern-interrupt hook, concrete relatable pain point, visual before/after proof, and frictionless 1-step CTA. | Readability & scannability check; cut every filler sentence. |
| *"Stop agents from messing up each other's work."* | Enforce **isolated worktrees, atomic single-owner scope per task, automated pre-merge CI gate, and independent reviewer sign-off** before promoting to `main`. | Zero uncommitted collisions; green CI gate before fast-forward merge. |
