# DOCR - Document OCR Processing Tools

This directory contains tools for document processing and OCR (Optical Character Recognition).

## Main Tools

- **`docr`** - Main document OCR tool with multi-language support and automatic quality profile detection

## Usage

```bash
# Process a document (tesseract engine, auto quality/language)
./docr document.pdf

# Process with specific language
./docr -l spa documento.pdf

# gemma (the already-loaded vision model) for tables/structure, into a chosen dir
./docr -e gemma -o /tmp/out tablas.pdf
```

## Engines (`-e, --engine`)

| engine | strengths | needs |
|---|---|---|
| `tesseract` (default) | fast, offline, clean prose; multi-profile DPI tuning | `tesseract`, `magick` |
| `gemma` | reuses the Ollama vision model that is ALREADY loaded (the chat model); reconstructs tables/structure with no extra model to pull | Ollama (a vision-capable chat model), `curl`, `jq` |
| `olmocr2` | specialized vision-LLM for very dense tables where gemma falls short; loads a SEPARATE ~8 GB model on demand | Ollama + `richardyoung/olmocr2:7b-q8`, `curl`, `jq` |

The multi-profile DPI search runs for `tesseract` only; `gemma` and `olmocr2`
rasterize at a fixed DPI and skip the probing passes.

`gemma` reuses whatever chat model is loaded (no third model), so on a box that
already runs gemma4 it adds nothing to pull. Override its pick with
`DOCR_VISION_MODEL`, or tune `DOCR_VISION_NUM_CTX`, `DOCR_VISION_PROMPT`,
`DOCR_OLLAMA_HOST`. olmocr2 settings: `DOCR_OLMOCR_MODEL`, `DOCR_OLMOCR_NUM_CTX`,
`DOCR_OLMOCR_PROMPT`.

## Language Support

The `.tesseract.lang.list` file contains all supported languages. Use `./docr --list` to see available options.

## Output

By default OCR results are saved in an `OCR_OUTPUTS/` folder next to the input
files. Pass `-o <dir>` to write them somewhere else — use this to keep OCR
artifacts **out of an indexed corpus tree**, where stray `.txt` files would get
picked up by a RAG index.

## Tests

```bash
bash test_docr.sh                 # offline, deterministic (helpers + tesseract + -o)
DOCR_LIVE_TESTS=1 bash test_docr.sh   # also exercises vision + olmocr2 engines
```
