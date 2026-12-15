---
title: 'How the oxedi viewer is built'
description: |
  The viewer in oxedi's documentation runs DuckDB in the browser behind a few small ports.
  This is how it is laid out and what each choice cost, in diagrams and code.
publishDate: 2026-12-14 00:00:00
tags:
  - TypeScript
  - DuckDB
  - WebAssembly
  - Web Components
  - Architecture
draft: false
---

[oxedi](/writing/every-byte-of-an-835/) is my parser for 835 files. Its documentation has a page, [Try it in your browser](https://javillegas.dev/oxedi/dev/start/viewer/), where you drop a file and look at it. I rewrote that page, and this is how the new one is built.

## What it is for

The viewer shows what the parser can do, before you install anything. It opens one file at a time and it only reads. The file is read in the browser: the site is static files, with no server behind it.

A loaded file has four views: Loops, Diagnostics, Text and SQL.

<style>
.dgm { margin-block: 2rem; }
.dgm .dgm-body { font-size: 0.8em; line-height: 1.4; color: var(--gray-100); }
.dgm figcaption { margin-top: 0.75rem; font-size: var(--text-sm); color: var(--gray-300); line-height: 1.5; }
.dgm .box { border: 1px solid var(--gray-700); border-radius: 0.75rem; padding: 0.6rem 0.75rem; background: var(--gray-999); }
.dgm .box.hi { border: 1.5px solid var(--accent-regular); background: var(--accent-subtle-overlay); }
.dgm .box.off { border: 1.5px dashed var(--gray-500); background: transparent; }
.dgm .name { display: block; font-weight: 600; color: var(--gray-0); }
.dgm .note { display: block; color: var(--gray-300); }
.dgm code, .dgm .mono { font-family: ui-monospace, 'SFMono-Regular', Menlo, Consolas, monospace; font-size: 1em; }
.dgm .tag { display: inline-block; margin: 0.3rem 0.3rem 0 0; padding: 0.1rem 0.45rem; border-radius: 0.375rem; background: var(--gray-800); color: var(--gray-0); font-family: ui-monospace, 'SFMono-Regular', Menlo, Consolas, monospace; overflow-wrap: anywhere; }
.dgm .k { display: block; margin-top: 0.4rem; font-size: 0.85em; color: var(--gray-300); }
.dgm .num { display: block; margin-top: 0.35rem; color: var(--gray-0); }
.dgm .cols { display: grid; grid-template-columns: minmax(0, 1fr); gap: 0.5rem; }
.dgm .panel { padding: 0.6rem 0.75rem; border-radius: 0.75rem; background: var(--gray-900); }
.dgm .panel + .panel { margin-top: 0.5rem; }
.dgm .cols > .panel + .panel { margin-top: 0; }
.dgm .panel-name { display: block; margin-bottom: 0.5rem; font-weight: 600; color: var(--gray-200); }
.dgm .chain { display: grid; gap: 1.1rem; }
.dgm .chain > .box { position: relative; }
.dgm .chain > .box:not(:last-child)::after { content: '↓'; position: absolute; left: 50%; bottom: -1.2rem; transform: translateX(-50%); color: var(--accent-regular); font-weight: 600; }
.dgm .steps { list-style: none; margin: 0; padding: 0; counter-reset: step; }
.dgm .step { position: relative; margin: 0; padding: 0 0 0.75rem 2.4rem; counter-increment: step; }
.dgm .step::before { content: counter(step); position: absolute; left: 0; top: 0.5rem; width: 1.6rem; height: 1.6rem; border-radius: 50%; display: grid; place-items: center; border: 1.5px solid var(--accent-regular); background: var(--accent-subtle-overlay); color: var(--gray-0); font-weight: 600; }
.dgm .step:not(:last-child)::after { content: ''; position: absolute; left: 0.8rem; top: 2.3rem; bottom: -0.3rem; border-inline-start: 2px solid var(--accent-regular); }
.dgm .who { display: inline-block; margin-bottom: 0.2rem; padding: 0.05rem 0.45rem; border-radius: 0.375rem; border: 1px solid var(--gray-500); font-size: 0.85em; color: var(--gray-200); }
.dgm .tabs { display: flex; flex-wrap: wrap; gap: 0.25rem; margin-top: 0.5rem; padding-bottom: 0.4rem; border-bottom: 2px solid var(--gray-700); }
.dgm .tab { padding: 0.25rem 0.6rem; border-radius: 0.375rem; color: var(--gray-200); }
.dgm .tab.on { background: var(--accent-subtle-overlay); border-bottom: 2px solid var(--accent-regular); color: var(--gray-0); font-weight: 600; }
.dgm .badge { display: inline-block; margin-inline-start: 0.35rem; padding: 0 0.4rem; border-radius: 999px; background: var(--gray-800); color: var(--gray-0); font-size: 0.85em; }
.dgm .band { padding: 0.35rem 0.75rem; border-inline-start: 0.25rem solid var(--gray-500); color: var(--gray-300); }
.dgm .band + .band { margin-top: 0.2rem; }
.dgm .band.over { border-color: var(--accent-regular); color: var(--gray-100); }
.dgm .band.view { border-color: var(--accent-regular); background: var(--accent-subtle-overlay); color: var(--gray-0); font-weight: 600; padding-block: 0.9rem; }
.dgm .cells { display: grid; grid-template-columns: repeat(8, minmax(0, 1fr)); gap: 0.2rem; margin: 0.3rem 0 0.6rem; }
.dgm .cells.nine { grid-template-columns: repeat(9, minmax(0, 1fr)); }
.dgm .cells.two { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.dgm .cell { padding: 0.25rem 0; text-align: center; border-radius: 0.3rem; border: 1px solid var(--gray-700); font-family: ui-monospace, 'SFMono-Regular', Menlo, Consolas, monospace; color: var(--gray-200); }
.dgm .cell.on { border-color: var(--accent-regular); background: var(--accent-subtle-overlay); color: var(--gray-0); }
.dgm .req { display: flex; flex-wrap: wrap; gap: 0.25rem 0.75rem; justify-content: space-between; padding: 0.35rem 0; border-bottom: 1px solid var(--gray-800); }
.dgm .req .mono { overflow-wrap: anywhere; color: var(--gray-0); }
.dgm .none { margin-top: 0.5rem; padding: 0.5rem 0.75rem; border-radius: 0.75rem; border-inline-start: 0.25rem solid var(--accent-regular); background: var(--accent-subtle-overlay); color: var(--gray-0); }
@media (min-width: 40em) {
  .dgm .cols.c2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .dgm .cols.c3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}
@media (min-width: 50em) {
  .dgm .dgm-body { font-size: 0.75em; }
}
</style>

## The decision that shaped everything

The first viewer ran the Rust core through its own WebAssembly binding. That module had a size limit, and each addition to the core pushed against it. The new viewer runs DuckDB-WASM with the oxedi extension, so the browser asks the same SQL as DuckDB on a laptop.

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="The old viewer and the new viewer side by side. Old, removed: the Rust core, then a WebAssembly binding of its own made with wasm-bindgen and held under 250,000 bytes gzipped, then JSON, then a page in plain JavaScript. New: the Rust core, then the oxedi DuckDB extension built for WebAssembly, 641,739 bytes gzipped, then DuckDB-WASM, the whole published folder being 36.8 MB raw and about 9.5 MB gzipped, then SQL with read_835, then the viewer in TypeScript and Lit, whose bundle is 106,873 bytes gzipped.">
<div class="cols c2">
<div class="panel">
<span class="panel-name">Old viewer (removed)</span>
<div class="chain">
<div class="box"><span class="name">Rust core</span></div>
<div class="box off"><span class="name">A binding of its own</span><span class="note">wasm-bindgen, one module</span><span class="num">limit: 250,000 bytes gzipped</span></div>
<div class="box off"><span class="name">JSON</span><span class="note">a shape only the page read</span></div>
<div class="box off"><span class="name">Page in plain JavaScript</span></div>
</div>
</div>
<div class="panel">
<span class="panel-name">New viewer</span>
<div class="chain">
<div class="box"><span class="name">Rust core</span></div>
<div class="box hi"><span class="name">The oxedi DuckDB extension</span><span class="note">the same one, built for WebAssembly</span><span class="num">641,739 bytes gzipped</span></div>
<div class="box hi"><span class="name">DuckDB-WASM</span><span class="note">SQL: <code>read_835</code></span><span class="num">whole folder: 36.8 MB raw, about 9.5 MB gzipped</span></div>
<div class="box hi"><span class="name">Viewer in TypeScript and Lit</span><span class="num">bundle: 106,873 bytes gzipped</span></div>
</div>
</div>
</div>
</div>
<figcaption>Old and new. The dashed boxes existed only for the browser. The sizes are the last ones measured in the repository's pull requests.</figcaption>
</figure>

| The old module's last squeeze | Measured |
|---|---|
| Size against its limit | 272,879 of 275,000 bytes gzipped |
| After turning off one `wasm-opt` inlining pass | 235,154 bytes; limit lowered to 250,000 |
| What that cost | parsing about 10 % slower (94 to 103 ms on one 629 KB file) |

The price of the new one is the size of the engine. For it I got no size limit on the core, one binding less, and SQL in the page. The engine starts only when a file is read, so a reader who only looks at the page requests none of its files.

## Roles, and who may import whom

The code that talks to DuckDB lives in one folder, split by role. Each role has a short list of roles it may import.

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="The roles of the engine folder and what each may use, in three tiers. Doors: index.ts, which views import, may use ports, memory and file; host.ts, which only the host element imports, may use ports, duckdb and file. Adapters and the loaded file: file may use ports and machine; duckdb, the only importer of the DuckDB-WASM library, may use ports and machine; memory, the adapters for tests and stories, may use ports. Contracts: ports and machine may use nothing.">
<div class="panel">
<span class="panel-name">Doors: what the rest of the viewer imports</span>
<div class="cols c2">
<div class="box hi"><span class="name">index.ts</span><span class="note">for views: contracts, types, in-memory adapters</span><span class="k">may use</span><span class="tag">ports</span><span class="tag">memory</span><span class="tag">file</span></div>
<div class="box hi"><span class="name">host.ts</span><span class="note">for the host element only: the real engine</span><span class="k">may use</span><span class="tag">ports</span><span class="tag">duckdb</span><span class="tag">file</span></div>
</div>
</div>
<div class="panel">
<span class="panel-name">Adapters and the loaded file</span>
<div class="cols c3">
<div class="box"><span class="name">file/</span><span class="note">mask, tables, state machine, session</span><span class="k">may use</span><span class="tag">ports</span><span class="tag">machine</span></div>
<div class="box"><span class="name">duckdb/</span><span class="note">the only importer of the DuckDB-WASM library</span><span class="k">may use</span><span class="tag">ports</span><span class="tag">machine</span></div>
<div class="box"><span class="name">memory/</span><span class="note">adapters for tests and stories</span><span class="k">may use</span><span class="tag">ports</span></div>
</div>
</div>
<div class="panel">
<span class="panel-name">Contracts</span>
<div class="cols c2">
<div class="box"><span class="name">ports/</span><span class="note">interfaces and types; no engine named</span><span class="k">may use</span><span class="note">nothing</span></div>
<div class="box"><span class="name">machine/</span><span class="note">the runner of state machines</span><span class="k">may use</span><span class="note">nothing</span></div>
</div>
</div>
</div>
<figcaption>The engine folder by role. Views never import <code>duckdb/</code>.</figcaption>
</figure>

The diagram is not the rule. The rule is a table in a test:

```ts
const TABLE: Readonly<Record<string, { readonly uses: readonly string[]; readonly tests: readonly string[] }>> = {
  ports: { uses: [], tests: [] },
  machine: { uses: [], tests: [] },
  duckdb: { uses: ['ports', 'machine'], tests: [] },
  memory: { uses: ['ports'], tests: [] },
  file: { uses: ['ports', 'machine'], tests: ['memory'] },
  index: { uses: ['ports', 'memory', 'file'], tests: [] },
  host: { uses: ['ports', 'duckdb', 'file'], tests: ['index'] },
  // …
};
```

The test reads every import. It fails on an import the table does not allow, on an entry no file uses, and on a cycle.

## One port for a loaded file

A view reads the file through one interface. It has no SQL in it.

```ts
export interface FileRepository {
  /** The segments of `range` in file order; past the end there are none. */
  segments(range: SegmentRange): Promise<readonly SegmentRow[]>;
  /** Every loop instance in file order, or unavailable with the engine's reason. */
  loops(): Promise<Fact<readonly LoopRow[]>>;
  // …
  /** Every diagnostic in the order reported, or unavailable with the engine's reason. */
  diagnostics(): Promise<Fact<readonly DiagnosticRow[]>>;
  /** Runs a person's own `statement` over the file's tables under the mask, cancellable; at most ROW_CAP rows come back. */
  freeQuery(statement: string): RunningQuery;
  // …
}
```

`memory/` answers the same interface from fixed data. So every story of a view runs with no engine.

## A load is read once

Opening a file reads it into temporary tables once. Every view then queries those tables.

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="A load in five steps. One: the person chooses a file; a file over 20 MiB waits for a yes first. Two: the session registers the bytes with the engine under a random name; the first file starts the engine. Three: four temporary tables are built from read_835 under the mask: file, segments, diagnostics and edges; elements is not built and is read when asked. Four: the facts, the mask and a repository become one frozen object per load. Five: every view receives that object and reads through its repository.">
<ol class="steps">
<li class="step"><div class="box"><span class="who">person</span><span class="name">Chooses a file</span><span class="note">A file over 20 MiB waits for a yes first.</span></div></li>
<li class="step"><div class="box"><span class="who">session</span><span class="name">Registers the bytes</span><span class="note">Under a random name. The first file starts the engine.</span></div></li>
<li class="step"><div class="box"><span class="who">tables</span><span class="name">Builds temporary tables, under the mask</span><span class="tag">file</span><span class="tag">segments</span><span class="tag">diagnostics</span><span class="tag">edges</span><span class="note"><code>elements</code> is not built. It is read when asked.</span></div></li>
<li class="step"><div class="box"><span class="who">session</span><span class="name">One object per load</span><span class="note">Facts, mask and repository. A new file or a new mask is a new object.</span></div></li>
<li class="step"><div class="box hi"><span class="who">views</span><span class="name">Read through the repository</span></div></li>
</ol>
</div>
<figcaption>A load, from the file to the views. Only step 3 runs SQL.</figcaption>
</figure>

Each table is built by one statement. The file's handle and the mask's key are bound values, never text.

```ts
export function buildSql({ name, from }: Pick<Table<unknown>, 'name' | 'from'>, mask: MaskKind): string {
  const masking = mask === 'masked' ? ', mask_key := ?' : '';
  return `CREATE OR REPLACE TEMP TABLE ${name} AS SELECT * FROM read_835(?, table_name := '${from}'${masking})`;
}
```

I build tables because `read_835` keeps nothing between calls: each call reads the file. The cost is memory in the engine, and a rebuild when the mask changes.

One table cost too much to build, so it is read per segment instead.

| `elements`, on the 30,302-segment sample | Measured |
|---|---|
| Built on every load | 85 to 90 ms more per load, 27 MB of engine memory |
| Read per segment with `WHERE` | 66 to 79 ms per later read |
| Read per segment with `segment_range` | 6 to 7 ms per later read |

Lesson: measure memory before choosing to build a table.

## A view is one row

A view is a custom element that knows two things: the loaded file and the selection. To the frame it is one row of data.

```ts
export interface ViewRow {
  readonly id: string;
  readonly label: string;
  readonly count: (facts: FileFacts) => TabCount;
  readonly render: (input: ViewInput) => TemplateResult;
}
```

```ts
export const VIEWS: readonly ViewRow[] = [
  LOOPS_VIEW,
  DIAGNOSTICS_VIEW,
  TEXT_VIEW,
  SQL_VIEW,
];
```

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="One row of the views table becomes a tab. The row has four fields. id names the tab and its panel. label is the text on the tab. count gives the number beside the label, from the file's facts. render gives the panel's content from the loaded file and the selection. Below, the tab strip the frame draws from the four rows: Loops, Diagnostics with a count of 3, Text and SQL.">
<div class="cols c2">
<div class="box"><span class="name">One row</span><span class="tag">id</span><span class="note">names the tab and its panel</span><span class="tag">label</span><span class="note">the text on the tab</span><span class="tag">count(facts)</span><span class="note">the number beside it, or none</span><span class="tag">render(input)</span><span class="note">the panel, from the file and the selection</span></div>
<div class="box hi"><span class="name">What the frame draws</span><div class="tabs"><span class="tab on">Loops</span><span class="tab">Diagnostics<span class="badge">3</span></span><span class="tab">Text</span><span class="tab">SQL</span></div><span class="note">One tab and one panel per row. The frame knows the data of no view.</span></div>
</div>
</div>
<figcaption>Adding a view is its folder and one row. The count shown is an example.</figcaption>
</figure>

## An intent goes up, properties come down

A view may not import another view. To show a place in another view, it fires an event that names that view by its id.

```ts
export interface ShowDetail {
  readonly view: string;
  readonly selection: Selection;
}

export const showEvent = (view: string, selection: Selection): CustomEvent<ShowDetail> =>
  new CustomEvent('oxedi-show', { detail: { view, selection }, bubbles: true });
```

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="How a show intent travels, in four steps. One: the Diagnostics view fires oxedi-show with the view loops and a selection, for example segment 24, element 2. Two: the frame hears the event and passes it to the host; the event is not composed, so it never leaves the viewer. Three: the host checks the id against the views table, then sets the active tab, one more turn, and the selection. Four: the Loops view receives the selection and the arrival as properties and moves the focus to that row.">
<ol class="steps">
<li class="step"><div class="box"><span class="who">Diagnostics view</span><span class="name">Fires <code>oxedi-show</code></span><span class="note mono">{ view: 'loops', selection: { kind: 'element', segment: 24, element: 2 } }</span></div></li>
<li class="step"><div class="box"><span class="who">frame</span><span class="name">Hears it, passes it to the host</span><span class="note">The event is not composed, so it never leaves the viewer.</span></div></li>
<li class="step"><div class="box"><span class="who">host</span><span class="name">Turns it into state</span><span class="note">Checks the id against the views table. Then: active tab, one more turn, selection.</span></div></li>
<li class="step"><div class="box hi"><span class="who">Loops view</span><span class="name">Receives properties, moves the focus</span><span class="note">The selection, and an arrival that carries the turn.</span></div></li>
</ol>
</div>
<figcaption>Up as an event, down as properties. The turn makes each intent a new value, so asking twice for the same place still moves the focus.</figcaption>
</figure>

## Flags that the build reads

A view takes several pull requests. A flag lets them merge without showing a view that is not ready. The build turns each flag into a constant, and one line of the views table reads it. This is that line while the SQL view was being built:

```ts
const SQL_NOT_BUILT = notBuilt({ id: 'sql', label: 'SQL', count: () => NO_COUNT }, 'Queries over the file cannot be written here yet.');

export const VIEWS: readonly ViewRow[] = [
  LOOPS_VIEW,
  DIAGNOSTICS_VIEW,
  TEXT_VIEW,
  // A constant at build time: with the flag off the bundler drops the SQL view and all it alone uses.
  __OXEDI_FLAG__.sqlView ? SQL_VIEW : SQL_NOT_BUILT,
];
```

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="The same source built twice. With the flag sql-view false, the bundle is 102,597 bytes gzipped and does not hold the tag oxedi-sql-view. With the flag true, the bundle is 105,137 bytes gzipped and holds the view. A check fails the build when the bundle holds the tag of a flag that is off.">
<div class="cols c2">
<div class="box off"><span class="name"><code>"sql-view": false</code></span><span class="num">bundle: 102,597 bytes gzipped</span><span class="note">no <code>oxedi-sql-view</code> in it</span></div>
<div class="box hi"><span class="name"><code>"sql-view": true</code></span><span class="num">bundle: 105,137 bytes gzipped</span><span class="note">the view is in it</span></div>
</div>
<div class="none">A check fails when the bundle holds the tag of a flag that is off. A test fails on a flag no code reads.</div>
</div>
<figcaption>One source, two builds. Code behind a flag that is off is not in the bundle.</figcaption>
</figure>

The flags file is `{}` today: every view is on, and each flag left in the pull request that turned its view on.

## Large files: draw what is in view

The largest test file has 30,302 segments and 7,579 loops. The viewer holds no element per segment. A list draws the rows in the viewport and six more on each side, and Text reads segments 200 at a time.

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="The virtual list as a column. At the top, rows above the viewport that are not drawn. Then six rows of overscan that are drawn. Then the viewport, the rows the person sees. Then six more rows of overscan. Then rows below that are not drawn. The list reports the range it draws, and the Text view reads the pages of 200 segments that hold that range.">
<div class="band">rows above: not drawn</div>
<div class="band over">overscan: 6 rows, drawn</div>
<div class="band view">viewport: the rows in view</div>
<div class="band over">overscan: 6 rows, drawn</div>
<div class="band">rows below: not drawn</div>
<div class="none">The list reports the range it draws. Text reads the pages that hold it: page <code>n</code> is segments <code>n × 200</code> on.</div>
</div>
<figcaption>Every row has the same height, so the range is arithmetic on the scroll offset.</figcaption>
</figure>

```ts
export function windowOf({ count, rowHeight, offset, viewport, overscan }: Scroll): Range {
  if (count <= 0 || rowHeight <= 0 || viewport <= 0) return { kind: 'empty' };
  const top = Math.floor(Math.max(offset, 0) / rowHeight);
  const bottom = Math.ceil((Math.max(offset, 0) + viewport) / rowHeight) - 1;
  const first = clamp(top - overscan, 0, count - 1);
  return { kind: 'rows', first, last: clamp(bottom + overscan, first, count - 1) };
}
```

## The overview bar: prefix sums

A bar above the views draws the whole file on a canvas of fixed width. Once per file, each row gets a running count of its covered segments. After that, one pixel is two lookups.

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="A worked example with eight segments and two pixels. Which segments a loop covers: 1, 1, 0, 0, 1, 1, 1, 0. The running count, one longer than the segments: 0, 1, 2, 2, 2, 3, 4, 5, 5. Pixel 0 covers segments 0 to 3: the count at 4 minus the count at 0 is 2, divided by 4 is 0.5. Pixel 1 covers segments 4 to 7: the count at 8 minus the count at 4 is 3, divided by 4 is 0.75.">
<span class="k">covered, per segment (8 segments)</span>
<div class="cells"><span class="cell on">1</span><span class="cell on">1</span><span class="cell">0</span><span class="cell">0</span><span class="cell on">1</span><span class="cell on">1</span><span class="cell on">1</span><span class="cell">0</span></div>
<span class="k">running count, built once (9 entries)</span>
<div class="cells nine"><span class="cell">0</span><span class="cell">1</span><span class="cell">2</span><span class="cell">2</span><span class="cell on">2</span><span class="cell">3</span><span class="cell">4</span><span class="cell">5</span><span class="cell on">5</span></div>
<span class="k">two pixels, two lookups each</span>
<div class="cells two"><span class="cell">(2 − 0) / 4 = 0.5</span><span class="cell on">(5 − 2) / 4 = 0.75</span></div>
</div>
<figcaption>A small example. The lookups per pixel do not grow with the file, whatever the zoom.</figcaption>
</figure>

```ts
export function fillBins({ covered }: PreparedRow, { first, count }: OverviewWindow, out: Float32Array): void {
  const width = out.length;
  for (let x = 0; x < width; x += 1) {
    const from = first + Math.floor((x * count) / width);
    const to = Math.max(first + Math.floor(((x + 1) * count) / width), from + 1);
    out[x] = ((covered[to] ?? 0) - (covered[from] ?? 0)) / (to - from);
  }
}
```

| The bar on the 30,302-segment sample, 1,200 pixels wide | Measured |
|---|---|
| Mapping the data, once per file | 4.3 ms |
| One frame | 0.8 ms at the median, 2.3 ms at most |

Lesson: do not bound a test by the clock. Mine allowed 5 ms per frame and failed under load at about 7 ms. It now checks that a file of 3,000 and one of 300,000 segments make the same number of reads.

## Two connections

Your own SQL runs on a second connection of the same database. A long statement there does not block the viewer's reads, and it cannot reach the viewer's tables.

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="One DuckDB database in the page with two connections. The viewer's connection holds temporary tables built once per load: file, segments, diagnostics and edges; the views read them. The second connection holds temporary views under plain names such as claims, segments and diagnostics; each is a select over read_835, so nothing is built; a person's statement reads them and its result is cut at 10,000 rows.">
<div class="panel">
<span class="panel-name">One DuckDB database, in the page</span>
<div class="cols c2">
<div class="box"><span class="name">The viewer's connection</span><span class="note">temporary tables, built once per load</span><span class="tag">file</span><span class="tag">segments</span><span class="tag">diagnostics</span><span class="tag">edges</span><span class="k">read by the views</span></div>
<div class="box hi"><span class="name">The second connection</span><span class="note">temporary views, nothing built</span><span class="tag">claims</span><span class="tag">segments</span><span class="tag">diagnostics</span><span class="tag">…</span><span class="k">read by your statement; result cut at 10,000 rows</span></div>
</div>
</div>
</div>
<figcaption>Temporary tables belong to one connection. Each view on the second one reads the file when a statement asks.</figcaption>
</figure>

Each name you can query is a view over `read_835`:

```ts
export function readOf(name: string, handle: FileHandle, mask: Mask): string {
  const masking = mask.kind === 'masked' ? `, mask_key := ${SqlLiteral.key(mask.key).sql()}` : '';
  return `read_835(${SqlLiteral.handle(handle).sql()}, table_name := '${name}'${masking})`;
}

export const viewSql = (name: string, handle: FileHandle, mask: Mask): string => `CREATE OR REPLACE TEMP VIEW "${name}" AS SELECT * FROM ${readOf(name, handle, mask)}`;
```

A view cannot hold a bound value, so the handle and the key are written into its text. One type writes them, after a check:

```ts
const HANDLE = /^[a-z0-9-]+\.x12$/;
const KEY = /^[0-9a-f]{32,}$/;
// …
  static handle(handle: FileHandle): SqlLiteral {
    if (!HANDLE.test(handle)) throw new RangeError(`the file's handle ${JSON.stringify(handle)} is not one a registry makes (letters, digits and dashes, then .x12) · register the file and use the handle it gives`);
    return new SqlLiteral(handle);
  }
```

| Names for your SQL | Measured |
|---|---|
| Built as temporary tables (first version) | 23 MB of engine memory for the 0.6 MB sample |
| As views, on the 30,302-segment sample | first open 323 to 389 ms; engine memory the same before and after |

A result cut at the row cap stays open, and the connection then refuses the next whole statement. This version of DuckDB-WASM has no call that closes it, so a one-row statement replaces it:

```ts
async function releaseOpenResult(free: AsyncDuckDBConnection): Promise<void> {
  const reader = await free.send('SELECT 1 AS released', true);
  await reader.readAll();
}
```

Lesson: test the path the application takes. The engine's own tests passed, because their next statement was a streamed one.

## What the mask is, and is not

The mask keeps patient values out of what the viewer shows. It is on when the page opens. It does not change the file.

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="What the mask changes in each view. Loops and Text, mask on: each segment's identifier, not its text, and element names, not values; mask off: the segment's text and each element's value. Diagnostics, mask on: the values diagnostics quote hold tokens and years where the specification says patient data sits; mask off: the value as the file holds it. SQL, mask on: tokens and years where the specification says patient data sits, payer, payee and provider data as they are; mask off: every value as the file holds it.">
<div class="cols c3">
<div class="box"><span class="name">Loops and Text</span><span class="k">mask on</span><span class="note">a segment's identifier, not its text; element names, not values</span><span class="k">mask off</span><span class="note">the text and the values</span></div>
<div class="box"><span class="name">Diagnostics</span><span class="k">mask on</span><span class="note">the values diagnostics quote hold tokens and years where the spec says patient data sits</span><span class="k">mask off</span><span class="note">the value as the file holds it</span></div>
<div class="box"><span class="name">SQL</span><span class="k">mask on</span><span class="note">tokens and years where the spec says patient data sits; payer, payee and provider data stay</span><span class="k">mask off</span><span class="note">every value as the file holds it</span></div>
</div>
</div>
<figcaption>What the mask changes, per view.</figcaption>
</figure>

The mask is not a security barrier, and it does not protect data.

- The person who loaded the file has the file, and can switch the mask off.
- Under the mask, the key is written into the views' text, so a statement can read it.
- A malformed segment can still show data: the identifier shown is whatever comes first in it.

## Where the file goes: check it yourself

I only claim what you can check. Open the browser's Network tab, then open a file.

<figure class="dgm">
<div class="dgm-body" role="img" aria-label="What the Network tab shows. When the first file is opened, three requests to the same site, all for the engine's files: the worker script duckdb-browser-base.worker.js, the wasm file duckdb-base.wasm, and the extension oxedi.duckdb_extension.wasm. After those, changing views, running a statement, switching the mask or opening another file makes no request.">
<div class="box">
<span class="name">Network tab, first file opened</span>
<div class="req"><span class="mono">duckdb/duckdb-browser-base.worker.js</span><span class="note">same site</span></div>
<div class="req"><span class="mono">duckdb/duckdb-base.wasm</span><span class="note">same site</span></div>
<div class="req"><span class="mono">extensions/…/wasm_eh/oxedi.duckdb_extension.wasm</span><span class="note">same site</span></div>
</div>
<div class="none">After those three: change views, run a statement, switch the mask, open another file. No request appears.</div>
</div>
<figcaption>Three requests for the engine's files, then none. A test in the repository checks this on the built page.</figcaption>
</figure>

Before you choose a file, the page loads like any page of the site. Its theme also asks Google Fonts for fonts and GitHub for the repository's figures.

The page sets no policy that forbids connections. The build checks that the viewer's own bundle names no network API, but the engine's worker is DuckDB-WASM's file and nothing restrains it. The Network tab is the evidence.

## Try it

The viewer is at [Try it in your browser](https://javillegas.dev/oxedi/dev/start/viewer/). Its code is in the `ui/` folder of the [repository](https://github.com/javillegasna/oxedi). If a boundary here looks wrong to you, I would like to hear why.
