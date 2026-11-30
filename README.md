# BOM-to-Evidence

Review environmental evidence against an engineering bill of materials. Import a BOM Check export, add PDF or text declarations, and export a cited decision trail.

## Run

Open `bom-to-evidence.html` for keyword retrieval, extraction, and manual review. PDF import requires browser access to jsDelivr for PDF.js and a PDF with selectable text. Text files can use form feeds as page breaks.

For model-assisted review, install Ollama, run `ollama pull qwen2.5:3b`, and make sure Ollama is serving on its default loopback address. Run `node evidence-server.mjs` with Node.js 20 or later and open `http://127.0.0.1:8765`. Set `OLLAMA_MODEL` to use another installed model that supports structured output. The review server passes the current BOM row and up to five retrieved excerpts to Ollama over loopback. A model suggestion is advisory. The server checks that its quoted passages appear verbatim in the corresponding excerpts. Review the conclusions against the source before saving a decision.

See [the annotated sample](bom-to-evidence-example.md) for three fictional review cases. The built-in examples remain available without a model. Decisions are kept in the current session and can be exported to CSV.

Related tool: [BOM Check](https://github.com/hassaniftikhar1/bom-check).
