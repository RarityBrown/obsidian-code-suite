# Editor performance benchmark

The workload contains 305,105 UTF-16 code units, 7,908 lines and 930 closed JavaScript and Python fences. It uses mostly English prose with occasional Unicode text. The code includes unique identifiers, multiline comments and multiline strings. The generator in `tests/editor-workload.ts` is deterministic.

## Reproduce the component measurements

From the repository root, with the locked dependencies installed, run:

```sh
npx --no-install esbuild scripts/bench-editor.js --bundle --platform=node --format=cjs --alias:obsidian=./tests/obsidian-stub.ts --loader:.py=text --outfile=dist/bench-editor.cjs
node dist/bench-editor.cjs dist/editor-performance.md
```

The second command also writes the Markdown note for use in Obsidian. For a baseline comparison, copy the benchmark script, fixture and Obsidian test stub to a checkout of `a44e2c4` and run the same commands there.

The benchmark runs the plugin's widget StateField and both decoration ViewPlugins with real CodeMirror transactions and Shiki. It supplies an 80-line viewport and omits replaced source spans in Live Preview. Each transaction inserts one character in the first paragraph. After opening the note and two warm-up edits, each column reports the median of seven edits. State time includes widget decoration construction, fence time includes tokenization and building or mapping fence decorations, and inline time covers inline decorations. Total is the median of per-edit sums. Viewport simulation, DOM layout, painting and startup are excluded.

| Mode and revision | tokenize calls/edit | State/widgets (ms) | Fence decorations (ms) | Inline decorations (ms) | Total (ms) |
|---|---:|---:|---:|---:|---:|
| Live Preview, a44e2c4 | 930 | 6.98 | 127.27 | 3.51 | 137.96 |
| Live Preview, patched | 0 | 5.66 | 0.02 | 0.02 | 5.69 |
| Source Mode, a44e2c4 | 930 | 0.10 | 184.59 | 3.94 | 190.03 |
| Source Mode, patched | 0 | 0.03 | 0.95 | 0.01 | 0.99 |

## Obsidian desktop check

On Windows with Obsidian 1.15.1, each build was loaded in an isolated profile and vault with the generated note. In Live Preview, nine editor dispatches inserted one character at offset 2, 100 ms apart. A counter at the entry to `Highlighter.tokenize` in the test bundles recorded calls synchronously during dispatch. The last seven edits gave:

| Build | tokenize calls per edit | Median dispatch (ms) |
|---|---:|---:|
| a44e2c4 | 930 | 134.5 |
| Patched | 0 | 9.0 |

The patched editor showed block widgets and revealed source line decorations when the cursor entered a block. A separate smoke test toggled collapse, ran a JavaScript block and checked its printed output, switched to Source Mode and checked line decorations, then switched to Reading View and checked for highlighted code. These timings measure synchronous editor dispatch. Browser INP also includes input delay and presentation delay.

A changed document still needs a fence scan, and Live Preview still rebuilds the widget field to preserve its layout and execution state. A visible block is tokenized as a whole on a cache miss so multiline grammars keep their context. An unusually large single block or frequent edits inside it can therefore have different costs from this prose-typing workload. Regression tests assert call counts and decoration equivalence without machine-specific timing thresholds.
