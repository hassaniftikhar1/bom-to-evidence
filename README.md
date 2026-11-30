# BOM-to-Evidence

Built by [Hassan Iftikhar](https://hassaniftikhar1.github.io/).

BOM-to-Evidence helps life cycle assessment (LCA), materials engineering, and procurement teams check whether an environmental product declaration (EPD) actually applies to a bill-of-materials (BOM) row. It creates a review trail with the source filename, page number, review decision, and rationale.

For example, a supplier’s declaration might cover 6061-T6 aluminum billet while the BOM requires a finished extrusion. The grade matches, but the production stage differs. The built-in sample walks through this case, a geography and unit mismatch, and a part with no supporting evidence.

## Quick start

Download this repository and open [`bom-to-evidence.html`](bom-to-evidence.html) in your browser. The fictional sample loads automatically. Follow the [annotated walkthrough](bom-to-evidence-example.md) to try all three cases without installing anything.

1. **Import BOM CSV.** Use an inventory export from [BOM Check](https://github.com/hassaniftikhar1/bom-check) or a comma-separated CSV with Part and Material columns. Add Grade, Process, Geography, and Declared Unit when available.
2. **Add evidence.** Upload PDF or plain-text declarations. PDFs need selectable text. The browser downloads the PDF.js reader from jsDelivr to extract the text locally.
3. **Review a candidate.** Select a BOM row and a candidate page. Compare the extracted values with the source text and inspect any highlighted differences.
4. **Save and export.** Approve a candidate, accept it with a caveat, or record a supplier follow-up. Export the review CSV before closing or reloading the page.

## Optional local model review

Install [Ollama](https://ollama.com/download) and Node.js 20 or later. Start the Ollama app or run `ollama serve` in a separate terminal. From this repository, run:

```sh
ollama pull qwen2.5:3b
node evidence-server.mjs
```

Open [the local review app](http://127.0.0.1:8765), select an inventory row, and click **Review retrieved pages**. Set `OLLAMA_MODEL` when starting the server to use a different installed model that supports structured output. If the model is unavailable, check that Ollama is running on port 11434 and that the model appears in `ollama list`.

## How it works

- **Retrieval.** Keyword overlap and matching labeled fields rank candidate pages. Grade and process matches receive extra weight.
- **Extraction.** Rules copy labeled fields from each page, including grade, process, geography, declared unit, product category rules, life-cycle modules, validity, and GWP-total when present. Unresolved fields stay visible for review.
- **Grounded model review.** The optional server sends the current BOM row and up to five ranked page excerpts to Ollama on the same machine. Ollama selects numbered evidence lines. The server validates those references and displays the original lines as clickable citations. The app computes matches and differences from the labeled source fields. The reviewer makes the decision.
- **Traceability.** The export includes saved decisions and unreviewed rows. Documents and review state are held in the browser session. Model review uses the local service.

Scanned PDFs need OCR before import. Complex tables can require manual interpretation. The app flags differences for review and leaves unit conversions, formal EPD comparability, and LCA calculations to the practitioner.
