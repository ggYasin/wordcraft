# Editing a bound DOCX

A hosting page can open a single DOCX and confirm each save after storage.
The page owns authentication, version checks, error messages and the leave
guard. The editor receives bytes and a function. It never needs a URL or
credentials.

1. Build `wordcraft-web` for `wasm32-unknown-unknown` with the locked dependencies.
   Run the matching `wasm-bindgen --target web` on the resulting module and serve
   the JavaScript and WASM together.
2. Before calling the generated module’s default initializer, create a canvas
   with `id="wordcraft_canvas" data-host="page" data-bound-docx` and set
   `canvas.docx` to a nonempty `Uint8Array` containing an authorized DOCX.
   Supply `canvas.saveDocx(bytes: Uint8Array): Promise<boolean>`.
   Keep the callback installed for the page lifetime.
3. Listen on the canvas for `wordcraft:ready` (the supplied document has opened),
   `wordcraft:failed` (startup or import failed), and `wordcraft:dirty`
   (`event.detail.dirty`, including a pending save). Release the input array on
   ready or failure. Warn before leaving while dirty.
4. Save from the editor, with the keyboard shortcut, or with
   `window.wordcraft.execute("file.save", {})`. Command completion only
   acknowledges queuing. The page must resolve the callback to literal `true`
   only after the server confirms the write. Use a bounded request timeout
   and report failures in the page. A rejection, throw or any other result
   fails the ticket and keeps unsaved changes for retry. Later typing stays
   dirty even after an earlier save succeeds.

If a reply is lost, retrying the same document revision reuses the first
attempt's modification time, including the creation time when generated
together. Each attempt serializes the live document again. A new edit or
a successful delivery ends timestamp reuse. A host must still verify the
server version and the entire previous upload before retrying against an
advanced version.

A bound page keeps preferences and added fonts in memory for that visit and
does not load fonts or settings saved by other visits. The file menu offers
document information, Save, Print and Options. The host owns switching files
and sharing. For consistent offline layout, a build may set
`WORDCRAFT_WEB_FONT_FAMILIES` to a comma-separated list of extra document
families present in the `CRAFT_FONTS_DIR` manifest. The bound page lists
the embedded document fonts in the ribbon without a system font scan.
Include their notices in the distribution.

Only the original document ID and original name may use the callback.
Overlapping writes, Save As, exports and alternate documents cannot replace
the server file. A new page is needed to bind another file. Existing unbound
page hosts, iframe hosts and standalone downloads keep their original protocol.
Use trusted page scripts and check the server’s read and write authority on
every request. A document name alone never selects the destination.
