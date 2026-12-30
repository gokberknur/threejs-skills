# Updating the skills to a new three.js release

three.js ships monthly (`r188` = `three@0.188.x`, and so on). The skills have two
layers, and they age differently:

| Layer | Files | How it updates |
|---|---|---|
| Corpus (mechanical) | `threejs/references/api/`, `api-index.txt`, `examples-index.md`, `threejs-tsl-webgpu/references/tsl-reference.md`, `tsl-guide/`, `tools/corpus/` | `tools/update-corpus.py` regenerates all of it from threejs.org in about a minute |
| Digests (written) | every other `references/*.md` and the four `SKILL.md` | re-reviewed by hand or by an agent, guided by the updater's change report |

## Procedure

1. **Regenerate the corpus**

   ```sh
   python3 tools/update-corpus.py --dry-run     # report only
   python3 tools/update-corpus.py               # latest npm version, writes files
   python3 tools/update-corpus.py 0.188.0       # or pin a version
   ```

   Read the report: added/removed API pages, new migration-guide sections, and
   files still mentioning the previous release's version string.

   The updater changes the official text in two places. In `tsl-reference.md`
   it marks every entry that `three/tsl` does not export. In the TSL guide it
   applies the `ERRATA` list at the top of the script: upstream doc errors that
   a browser run disproved. Run the code of each erratum on the new release.
   Drop the entry when upstream has fixed it; the report warns when an entry no
   longer matches the guide.

2. **Read the new migration-guide section** in `tools/corpus/migration.md`
   (`## 187 → 188`). Every line there is a potential wrong statement in a digest.
   `grep -rn` each renamed/removed symbol across `*/SKILL.md` and
   `*/references/*.md` (excluding `api/`, `tsl-guide/`, `tsl-reference.md`) and fix.

3. **Bump version strings** in the four `SKILL.md` files and `README.md`:
   `0.188.0` → new version, `r188` → new revision. The import-map snippets pin
   the exact version on purpose.

4. **Re-digest what changed.** For small releases, editing by hand is enough.
   For releases that touch a whole area (a renderer change, a TSL rename wave,
   a new post-processing API), rerun the matching digest prompt from
   `tools/digest-prompts.md` with a subagent, pointing it at the fresh corpus,
   and diff the result against the old reference file before replacing it.
   Agents have been reliable at API names when told to grep the local docs,
   and unreliable at version facts when not; keep that instruction in.

5. **Append to `threejs/references/versions-and-migration.md`**: new per-release
   changelog entries (from the migration guide) and move the "upcoming" section
   forward.

6. **Re-run the evals** (`*/evals/evals.json`, three prompts per skill) with
   the skill-creator plugin and compare against the previous benchmark. The
   assertions include "no deprecated APIs"; update those lists when something
   new is deprecated.

7. Commit with the version in the message, e.g. `threejs skills: r188`.

## Sources the updater reads

- `https://threejs.org/docs/` index and `https://threejs.org/docs/pages/<Name>.html` (JSDoc output, includes `TSL.html`)
- `https://threejs.org/manual/list.json` and `https://threejs.org/manual/pages/<slug>.html`
- `https://threejs.org/tsl/content/Guide.md` (the TSL guide, `<page name="...">` blocks)
- `https://threejs.org/docs/llms.txt` (upstream guidance for LLMs; `llms-full.txt` is the same guide inlined)
- `https://raw.githubusercontent.com/wiki/mrdoob/three.js/Migration-Guide.md`
- `https://raw.githubusercontent.com/mrdoob/three.js/r<N>/examples/files.json`
- `https://raw.githubusercontent.com/mrdoob/three.js/r<N>/build/three.tsl.js` (its export list)

If a URL layout changes upstream, the updater fails loudly; fix the URL in
`tools/update-corpus.py`, nothing else depends on it.

## Things that bit us at r186

Keep these in mind when reviewing a new release; they are the kind of change
that memory gets wrong:

- `PostProcessing` → `RenderPipeline` (r183), `Clock` → `Timer` (r183),
  `RGBELoader` → `HDRLoader` (r180), `PCFSoftShadowMap` removed (r186),
  `renderAsync`/`hasFeatureAsync` deprecated (r181), `colorBufferType` →
  `outputBufferType` (r182), `WebGLRenderer.setEffects()` added.
- `src/Three.Legacy.js` is empty; old names throw rather than warn.
- TSL renames land without aliases (`tslFn`, `timerLocal`, `cond`,
  `storageObject` are gone); always verify against `tsl-reference.md`.

## Things that bit us at r187

- The wiki's `Migration-Guide.md` switched to CRLF line endings, so every
  section looked "new" in the change report. `update-corpus.py` now normalizes
  line endings before diffing.
- The Migration Guide misses some removals. r187 deleted everything deprecated
  in r177 (#34517, e.g. `ColorManagement.fromWorkingColorSpace`) and dropped
  TSL `transformedNormalView/World` and `VarIntent`, none of it in the guide.
  Check three more sources:
  - the GitHub release notes;
  - the TSL guide diff: its `> AI:` notes carried the r187 integer-truncation
    and compute-dispatch changes
    (`git diff -U0 -- threejs-tsl-webgpu/references/tsl-guide | grep '^+> AI:'`);
  - members removed per API page, where signature changes hide
    (`LightProbeGrid.falloff`, the PMREM return type), plus removed
    `tsl-reference.md` entries (`git diff | grep '^-### '`).
- Signature changes hide in `tsl-reference.md` too: `grayscale()` returns a
  `float` since r187, not a `vec3`.

## Things that bit us at r188

- r188 removed the WebGL post-processing passes for ambient occlusion
  (`SSAOPass`, `SAOPass`, `GTAOPass`), screen-space reflections (`SSRPass`)
  and temporal anti-aliasing (`TAARenderPass`). `WebGLRenderer` ships no
  replacement, so every "both renderers" table and every WebGL stack in the
  digests had to change, not only the lines that named a pass. Diff
  `examples/jsm` between the two release tags to see what is left.
- The Migration Guide missed changes again. These came from the corpus diff
  and the source: `storage()` lost its `count` argument, `denoise()` takes an
  options object, `trackTimestamp` and `resolveTimestampsAsync()` only warn
  (`GPUTimer` replaces them), `Sky` deprecates `turbidity`, and `pass()`
  gained a `type` option.
- Docs and source disagreed inside the same release. The TSL guide still
  documents the `getShadow` and `getAO` context callbacks, which the r188
  source no longer reads (it uses the `ao` and `shadow` context values). The
  release notes say `TriangleBlurShader` was removed and `trackTimestamp`
  deprecated; the r188 tree still has the shader and has removed the option.
  When they disagree, follow the release checkout.
- A doc-only type change can contradict an earlier fix. `hash()` documented a
  float seed in r187 and a uint seed in r188, while the code (`seed.toUint()`)
  is the same in both. The r187 digests said to convert `instanceIndex` to
  float first, and an eval assertion required it. Read the source before a
  changed signature in `tsl-reference.md` becomes guidance.
- Example names go stale too. r188 renamed or removed 21 examples; grep every
  `webgl_*` and `webgpu_*` name in the digests against
  `threejs/references/examples-index.md`.
- An eval run can read `evals/evals.json` inside the skill folder. One r188
  run printed two assertion lines while grepping the skill. Point eval runs at
  a copy of the skill without `evals/`.
- Reading the source did not catch broken snippets. Running the 421 runnable
  code blocks of the digests in headless Chrome against the r188 build, on the
  WebGPU backend and on the WebGL 2 fallback, found 46 that fail or that state
  something the run disproves. The kinds: an import line that omits a name the
  block uses, a call that throws (`chromaticAberration()` without `center`,
  `array([0, 1, 2], 'uint')`), a name listed under `three/tsl` that only an
  addon exports, and TRAA or SSR on a multisampled pass (`antialias: true`),
  which fails validation on the WebGPU backend only. To repeat it, serve the
  release checkout locally, wrap each block in a small page and fail the page
  on any console warning.
- The description (trigger) eval of skill-creator needs two kinds of
  isolation. The installed copies of these skills answer first, so run the
  nested `claude` with `--setting-sources project,local`. With more than one
  worker, the runs also see each other's temporary copy of the skill in
  `.claude/commands/` and pick one at random, so recall reads as about 1 in N
  for N workers. Give each run its own project directory. With both in place
  the four r188 descriptions passed every query, so they stayed as they were.
- The docs' TSL page is not the export list of `three/tsl`. Of its 673
  entries, 113 are addon functions such as `bloom`, internal helpers such as
  `barrier` and `computeBuiltin`, or types. The updater now marks them. Some
  defects are in three.js itself and need a warning in a digest, not a
  corrected snippet: `stereoPass()` with a `Color` background on the WebGPU
  backend, `PrefixSum` with `isInclusive: false`, and `Switch()` after an
  `If()` chain. Check them again on the next release and remove the warnings
  that no longer hold.
