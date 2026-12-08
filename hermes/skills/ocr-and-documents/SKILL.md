---
name: ocr-and-documents
description: "Extract text from PDFs/scans (pymupdf, marker-pdf)."
version: 2.3.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [PDF, Documents, Research, Arxiv, Text-Extraction, OCR]
    related_skills: [powerpoint]
---

# PDF & Document Extraction

For DOCX: use `python-docx` (parses actual document structure, far better than OCR).
For PPTX: see the `powerpoint` skill (uses `python-pptx` with full slide/notes support).
This skill covers **PDFs and scanned documents**.

## Step 1: Remote URL Available?

If the document has a URL, **always try `web_extract` first**:

```
web_extract(urls=["https://arxiv.org/pdf/2402.03300"])
web_extract(urls=["https://example.com/report.pdf"])
```

This handles PDF-to-markdown conversion via Firecrawl with no local dependencies.

Only use local extraction when: the file is local, web_extract fails, or you need batch processing.

## Step 2: Choose Local Extractor

| Feature | pymupdf (~25MB) | marker-pdf (~3-5GB) |
|---------|-----------------|---------------------|
| **Text-based PDF** | ✅ | ✅ |
| **Scanned PDF (OCR)** | ❌ | ✅ (90+ languages) |
| **Tables** | ✅ (basic) | ✅ (high accuracy) |
| **Equations / LaTeX** | ❌ | ✅ |
| **Code blocks** | ❌ | ✅ |
| **Forms** | ❌ | ✅ |
| **Headers/footers removal** | ❌ | ✅ |
| **Reading order detection** | ❌ | ✅ |
| **Images extraction** | ✅ (embedded) | ✅ (with context) |
| **Images → text (OCR)** | ❌ | ✅ |
| **EPUB** | ✅ | ✅ |
| **Markdown output** | ✅ (via pymupdf4llm) | ✅ (native, higher quality) |
| **Install size** | ~25MB | ~3-5GB (PyTorch + models) |
| **Speed** | Instant | ~1-14s/page (CPU), ~0.2s/page (GPU) |

**Decision**: Use pymupdf unless you need OCR, equations, forms, or complex layout analysis.

If the user needs marker capabilities but the system lacks ~5GB free disk:
> "This document needs OCR/advanced extraction (marker-pdf), which requires ~5GB for PyTorch and models. Your system has [X]GB free. Options: free up space, provide a URL so I can use web_extract, or I can try pymupdf which works for text-based PDFs but not scanned documents or equations."

---

## pymupdf (lightweight)

```bash
pip install pymupdf pymupdf4llm
```

**Via helper script**:
```bash
python scripts/extract_pymupdf.py document.pdf              # Plain text
python scripts/extract_pymupdf.py document.pdf --markdown    # Markdown
python scripts/extract_pymupdf.py document.pdf --tables      # Tables
python scripts/extract_pymupdf.py document.pdf --images out/ # Extract images
python scripts/extract_pymupdf.py document.pdf --metadata    # Title, author, pages
python scripts/extract_pymupdf.py document.pdf --pages 0-4   # Specific pages
```

**Inline**:
```bash
python3 -c "
import pymupdf
doc = pymupdf.open('document.pdf')
for page in doc:
    print(page.get_text())
"
```

---

## marker-pdf (high-quality OCR)

```bash
# Check disk space first
python scripts/extract_marker.py --check

pip install marker-pdf
```

**Via helper script**:
```bash
python scripts/extract_marker.py document.pdf                # Markdown
python scripts/extract_marker.py document.pdf --json         # JSON with metadata
python scripts/extract_marker.py document.pdf --output_dir out/  # Save images
python scripts/extract_marker.py scanned.pdf                 # Scanned PDF (OCR)
python scripts/extract_marker.py document.pdf --use_llm      # LLM-boosted accuracy
```

**CLI** (installed with marker-pdf):
```bash
marker_single document.pdf --output_dir ./output
marker /path/to/folder --workers 4    # Batch
```

---

## Arxiv Papers

```
# Abstract only (fast)
web_extract(urls=["https://arxiv.org/abs/2402.03300"])

# Full paper
web_extract(urls=["https://arxiv.org/pdf/2402.03300"])

# Search
web_search(query="arxiv GRPO reinforcement learning 2026")
```

## Split, Merge & Search

pymupdf handles these natively — use `execute_code` or inline Python:

```python
# Split: extract pages 1-5 to a new PDF
import pymupdf
doc = pymupdf.open("report.pdf")
new = pymupdf.open()
for i in range(5):
    new.insert_pdf(doc, from_page=i, to_page=i)
new.save("pages_1-5.pdf")
```

```python
# Merge multiple PDFs
import pymupdf
result = pymupdf.open()
for path in ["a.pdf", "b.pdf", "c.pdf"]:
    result.insert_pdf(pymupdf.open(path))
result.save("merged.pdf")
```

```python
# Search for text across all pages
import pymupdf
doc = pymupdf.open("report.pdf")
for i, page in enumerate(doc):
    results = page.search_for("revenue")
    if results:
        print(f"Page {i+1}: {len(results)} match(es)")
        print(page.get_text("text"))
```

No extra dependencies needed — pymupdf covers split, merge, search, and text extraction in one package.

---

## Photo of a printed table (nota fiscal, lista de separação, cupom)

A phone photo of a printed table defeats a single whole-image vision pass: rows get dropped and
adjacent columns get fused. Use this order — it is what catches the errors.

1. **Rotate before reading.** A landscape document shot in a portrait frame comes in sideways.
   Produce 90° and 270° versions with PIL (`Image.rotate(ang, expand=True)`) and extract from the
   rotated file. Do **not** ask the model whether the image is upright — two calls on the same file
   will contradict each other about the direction, and both still read the text. Judge by whether
   you get a clean left-to-right column order.
2. **Slice into overlapping bands.** A full-page read silently truncates: on a 20-row receipt the
   whole-image pass returned only rows 13–20 and reported it as the full table. Cut into 4 horizontal
   bands with ~40px overlap and read each one with its own question.
3. **Read the numeric columns twice.** Once on the whole page, once on a zoomed crop of
   price/quantity. Printed digits flip on a single pass (`5,99` came back as `15,99`); the zoom is
   the tiebreaker, not the first answer.
4. **Verify with arithmetic, always.** Compute `sum(price × qty)` in code and reconcile against the
   printed TOTAL and the printed unit count. This is the only check that proves the transcription.
5. **Never report a total you did not see printed.** If the TOTAL line is blank, say it is blank and
   label the sum as your own calculation. Distinguish *printed* from *computed* explicitly.
6. **State what is out of frame.** If the photo shows items 13–20 only, say so up front; do not
   present a partial list as the whole document.

**Columns fold at the footer.** The last data row and the TOTAL line sit close together, and the
model merges them: a product's own `codigo` and `cod. fabricante` were reported as the document
total. Every time a "total" appears, check it against the arithmetic in step 4 before believing it.

**Multi-photo document test.** Before assuming two photos are two documents, check for continuity:
continuous item numbering (1–12 then 13–20, no gap or repeat), matching unit totals, and identical
column layout. Continuous numbering plus a unit count that reconciles is proof they are one document
split by the camera.

**Handwriting is data too.** Notes like "Paguei", check marks and signatures say whether the list is
paid and verified. Report them separately from the printed numbers — never blend them in.

**Measure the image before passing `region`.** `vision_analyze(region=[0,0,1024,1024])` on a 1280×1280
file inspects only the top-left quadrant — the corner you meant to check is outside the crop, and the
answer "there is nothing there" is about the wrong area. Open with PIL, read `.size`, and build the
crop from the real dimensions.

### Screenshot of a data table (low-res, compressed)

A screenshot fails like a photo: one vision pass fuses neighbouring columns and silently drops rows.
When the answer is "which cell holds this value", do not stop at the overview.

1. **Measure the file first.** `PIL.Image.open(path).size`; build crops from the real dimensions.
2. **Detect text rows by pixel profile.** `gray = np.array(img.convert("L")); dark = (gray < 120).sum(axis=1)`;
   group consecutive rows with `dark > 3` into bands. Each band is a header/data row; crop it
   with 2–3 px margin and upscale 4× (`Image.LANCZOS`) before OCR.
3. **OCR with coordinates.** `tesseract up.png stdout --psm 6 -l por tsv`; group TSV tokens by
   `block_num/par_num/line_num`, divide `left` by the upscale factor, and print `word@x`. Map each
   token's x against the header word's x. This is what separates `nota3=100` from `media3=10` in
   the same row; without x, both read as "10" or get swapped.
4. **Re-read the disputed cell alone.** Crop the single cell (header x ± width, row band) at 8×
   and ask for that cell only. A second method beats a second opinion.
5. **Prove it with downstream arithmetic.** The suspected value must explain a total computed from
   the other cells (`(90+93+10)/3 = 64` proves the `10` is real; if the arithmetic does not close,
   the OCR is wrong). Never report a table value that no independent check supports.
6. **IDs are not grades.** A number that sits next to a name can be `id_materia`/`id_turma`; assign
   every token to a column by x before interpreting it.

### Remover marca d'água de canto (antes de a foto virar avatar/catálogo)

1. **Ache a faixa real da marca, não a mais clara.** Um heuristic de luminância pega só as linhas mais
   brilhantes do texto e subestima a altura: no mesmo arquivo o corte "seguro" de 52 px a partir do
   achado ainda deixava metade do texto visível. Varra a faixa inferior com limiar frouxo (`max(rgb)>120`
   e baixa saturação) e **arredonde para cima** ao definir o corte — 150–200 px de folga custa pouco e
   evita refazer.
2. **Corte quadrado e reescale.** Cortar só a base deixa a imagem retangular; para avatar, corte um
   quadrado (centralizado na horizontal, mantendo o topo) e `resize` para o lado que a plataforma usa.
3. **Verifique no RESULTADO, não na conta.** Recorte a faixa inferior do arquivo final, amplie 2× e
   pergunte de novo antes de entregar. Uma passada de visão no resultado encontrou `Mate Al` (marca
   cortada no meio) quando o cálculo dizia que estava limpo — e a segunda entrega era o que o dono ia usar.

Marca d'água de gerador (ex.: `Meta AI`) é rótulo de proveniência: informe que ela existe e qual o custo
estético de mantê-la, corte se o dono pedir, e não a remova por conta própria.

---

## Notes

- `web_extract` is always first choice for URLs
- pymupdf is the safe default — instant, no models, works everywhere
- marker-pdf is for OCR, scanned docs, equations, complex layouts — install only when needed
- Both helper scripts accept `--help` for full usage
- marker-pdf downloads ~2.5GB of models to `~/.cache/huggingface/` on first use
- For Word docs: `pip install python-docx` (better than OCR — parses actual structure)
- For PowerPoint: see the `powerpoint` skill (uses python-pptx)
