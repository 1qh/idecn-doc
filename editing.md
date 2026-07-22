# Editing

Owns idecn's opt-in editable mode + the generic `inputMethod` hook that lets a consumer inject any input method into the editors. Default is a read-only code viewer; nothing here activates unless the consumer passes the new props.

## Surface
- `Workspace` props: `editable?: boolean`, `inputMethod?: InputMethod`, `onContentChange?: (id: string, content: string) => void`.
- `type InputMethodSession = (key: string) => { deleteBefore: number; insert: string } | null` — per keystroke, returns the edit (delete N chars before the cursor, insert text) or `null` to pass the key through.
- `type InputMethod = () => InputMethodSession` — factory, one stateful session per editor mount.
- `VirtualFile.id?: string` — stable identity decoupled from the display `name`.
- `WorkspaceRef.openVirtual(fileId: string)` — open a virtual file by its id (or name) programmatically; resolves the file from the live `files` and opens its panel.

## MUST
- Keep the default read-only: `editable` / `inputMethod` / `onContentChange` absent ⇒ behavior byte-identical to the code viewer. Why: ghosto + every existing consumer depend on read-only.
- Flip `readOnly` per-instance via the merged editor options when `editable`, never by editing the `EDITOR_OPTIONS` const. Why: the const is the shared default; only the editable instance overrides.
- Apply an IME edit by deleting `deleteBefore` chars before the cursor and inserting via `editor.executeEdits`. Why: programmatic edits keep Monaco's model authoritative.
- Route every consumer-typed key — including space + word-break punctuation — through `executeEdits`, never native passthrough. Why: mixing `executeEdits` with Monaco's native input desyncs its hidden textarea and silently drops the passthrough char.
- Key a virtual panel by `__virtual:<id ?? name>` and update its tab title via `panel.api.setTitle` when `name` changes. Why: a stable `id` lets a consumer rename a doc without re-creating the panel.
- Render the editor for an empty doc when editable. Why: a new scratch doc starts empty; the read-only "Empty file" guard would block typing.
- Open a newly-added virtual file via `WorkspaceRef.openVirtual(id)`, not `VirtualFile.open`. Why: `open: true` is honored once at mount; a file added later opens only through the ref (or a tree click), and `ref.openFile` is the `tree`/`onOpenFile` path, not the virtual path.
- Retry `openVirtual` across a few animation frames until `hasPanel(__virtual:<id>)`. Why: a just-added file registers in idecn one tick after the consumer's `setState`, so the first call can no-op.

## NEVER
- Never bake a product domain (a specific language or IME) into idecn. Cost: the `inputMethod` hook is generic; the engine is the consumer's to inject — substrate stays domain-free.
- Never couple a consumer to `EDITOR_OPTIONS.readOnly`. Cost: the default must stay read-only for existing viewers.

## Pitfall
- A file/folder context menu omits the leading separator before `contextActions` when nothing precedes them — a consumer passing only `contextActions` with `copyPath: false` (and no mutable rename/delete or download) gets a clean menu, no redundant top separator.
- A consumed `Workspace` fills its flex container, not a bare height — wrap it in `flex h-<full> flex-col` with `className='flex-1'`, never a lone `h-dvh` on the `Workspace`.
- `prune-versions` keeps a single published idecn version; consumers must track `"latest"`, never a frozen pin, or the next idecn release breaks their install.
- dockview's `onDidActivePanelChange` emits `DockviewActivePanelChangeEvent` (`{ panel: IDockviewPanel | undefined, origin }`), NOT the panel — read the id as `e.panel?.id`/`e.panel.id`, never `e.id`. Destructure + narrow `const { panel } = e; if (panel) { … panel.id … panel.title ?? id … }` so the typed-lint passes without `?.`-unnecessary-condition.

## Caught by
- idecn `bun run build` + lintmax — the typed `InputMethod` / `VirtualFile` surface.
- Consumer tests (e.g. telex's IME bun:test) — assert the injected transform end-to-end.

## Pairs with
- telex-doc `web.md` — a consumer injecting `@telex/engine` as the input method.
