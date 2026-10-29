# Shared drawing tools checkpoint

Local branch `openclaw/form-shared-drawing-tools`, based on Luma `af6f0893b6b0fe28fff2be99d7f3cb39ab6aba54`. No push or deployment.

`app/shared/luma-affine.ts` extracts the existing document affine/inverse/point functions without algorithm changes. `app/engine/document.ts` reexports them, preserving existing callers. `app/shared/creative-cursor.ts` extracts the existing cursor selection and ring geometry helpers and adds semantic cues. Luma's dynamic cursor consumes the shared helpers; an actual Pen snap supplies the optional cue. Native hotspot, unavailable/source sampling precedence, existing visibility and reduced-motion behavior remain authoritative.

Form uses byte-identical modules for measured reference registration and optional sketch/model feedback. `provenance.json` records original source hashes and shared hashes. In the adjacent Form checkout, run `node scripts/check-shared-drawing-tools.mjs --luma-path ../luma-shared-tools` to detect drift. This is a small explicit source-sharing boundary, not a published package. The richer Luma raster/vector engine remains in Luma.

Validation: 19 cursor/canvas/path tests passed using `node --import tsx --test`; typecheck, changed-file ESLint and desktop frontend build passed. Logs are in `shared-drawing-validation/`. Native packaged applications and every cursor surface were not newly qualified. No other application repositories were edited.
