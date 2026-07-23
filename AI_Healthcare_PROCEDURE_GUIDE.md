# From Placeholder Manuscript to Data-Backed Submission — Procedure Guide

**Companion to:** `AI_Healthcare_Bibliometric_Analysis.tex`
**Purpose:** Turn the placeholder bibliometric manuscript into a fully data-backed, verified submission.

> **Core integrity rule:** Never hand-type or accept model-generated bibliometric numbers or citations. Every count, figure, and reference in the final manuscript must trace back to a real database query or a resolvable DOI.

---

## Part 1 — Run the actual database queries & regenerate counts/figures

### 1.1 Access requirement

Scopus and Web of Science are **subscription** databases — you need institutional (university/library) access. If you only have one, that's fine: report whichever you used and drop the other from the Methods. PubMed is free and can supplement.

### 1.2 Scopus query

Log in → **Advanced Search**. Paste a query built from the two concept blocks already in your Methods section:

```
( TITLE-ABS-KEY ( "artificial intelligence" OR "machine learning" OR "deep learning"
   OR "neural network" OR "natural language processing" OR "large language model"
   OR "generative AI" ) )
AND ( TITLE-ABS-KEY ( "healthcare" OR "health care" OR "clinical" OR "medicine"
   OR "diagnosis" OR "patient" OR "hospital" OR "electronic health record" ) )
AND PUBYEAR > 2013 AND PUBYEAR < 2026
AND ( LIMIT-TO ( DOCTYPE , "ar" ) OR LIMIT-TO ( DOCTYPE , "re" ) )
AND ( LIMIT-TO ( LANGUAGE , "English" ) )
```

- `DOCTYPE "ar"` = article, `"re"` = review (matches your inclusion criteria).
- Record the **exact query string, run date, and hit count** — you paste these into the Methods and the PRISMA "Identification" box.

**Export:** Select all results → Export → **CSV** *and* **RIS/BibTeX**. Critically, tick **all fields** (especially *Citations*, *Author keywords*, *Index keywords*, *Affiliations*, *References*) — Bibliometrix and VOSviewer need the References + Keywords fields for co-citation and co-occurrence maps. Scopus caps CSV export at 2,000 records per batch; export in year-sliced batches if you exceed it.

### 1.3 Web of Science query

Log in → **Advanced Search** → same logic with WoS field tags:

```
TS=("artificial intelligence" OR "machine learning" OR "deep learning"
   OR "neural network" OR "natural language processing" OR "large language model"
   OR "generative AI")
AND TS=("healthcare" OR "health care" OR "clinical" OR "medicine"
   OR "diagnosis" OR "patient" OR "hospital" OR "electronic health record")
```

Then refine: **Publication Years 2014–2025**, **Document Types = Article, Review**, **Language = English**.

**Export:** Export → **Tab-delimited / Plain text** → *Full Record and Cited References*. WoS caps at 500–1,000 records per export; batch as needed. Save files as `savedrecs.txt`.

### 1.4 De-duplicate across the two databases

Merge in Bibliometrix (below) or in your reference manager, de-duplicating by **DOI first**, then fuzzy title match. Record how many duplicates were removed — that's the "duplicates removed" number in the PRISMA diagram.

### 1.5 Generate counts and figures in R / Bibliometrix

Install R + RStudio, then:

```r
install.packages("bibliometrix")
library(bibliometrix)

# Load Scopus (CSV) and WoS (plaintext)
scopus <- convert2df("scopus.csv",   dbsource = "scopus", format = "csv")
wos    <- convert2df("savedrecs.txt", dbsource = "wos",    format = "plaintext")

# Merge + de-duplicate by DOI
M <- mergeDbSources(scopus, wos, remove.duplicated = TRUE)

# --- RQ1: annual production (fills Table 1) ---
results <- biblioAnalysis(M)
summary(results, k = 10)          # top authors/countries/sources + annual counts
plot(results, k = 10)

# --- RQ2: most productive/cited entities ---
# read straight off summary(): MostProdCountries, MostCitedPapers, MostRelSources

# --- RQ4: keyword co-occurrence themes ---
CS <- conceptualStructure(M, field = "ID", method = "CA", stemming = FALSE)

# --- thematic evolution over time ---
th <- thematicMap(M, field = "ID", n = 250, minfreq = 5)
plot(th$map)

# Or just launch the point-and-click app:
biblioshiny()
```

`biblioshiny()` is the easiest path — a browser GUI over the same functions that exports every table and plot as PNG/CSV. `summary(results)` gives every number that currently reads `[INSERT]` in the manuscript's Table 1 and Leading Contributors section.

---

## Part 2 — Replace the PRISMA and keyword-network figures

Both figures are currently `\framebox` placeholders (search the `.tex` for `[Figure placeholder]`). The swap pattern is identical for both:

```latex
\begin{figure}[H]
\centering
\includegraphics[width=0.85\textwidth]{prisma_flow.png}
\caption{PRISMA 2020 flow diagram for the systematic review stage.}
\label{fig:prisma}
\end{figure}
```

On Overleaf: upload `prisma_flow.png` / `keyword_network.png` into the project (same folder as the `.tex`), delete the `\framebox{...}` line, and drop in `\includegraphics`. `graphicx` and `float` are already in the preamble.

### 2.1 Keyword co-occurrence network (Figure 2)

1. Open **VOSviewer** (free: vosviewer.com).
2. *Create → Create a map based on bibliographic data → Read from reference manager files* → load your Scopus CSV / WoS txt.
3. Choose **Co-occurrence → Author keywords** (or *All keywords*); set a minimum-occurrence threshold (e.g., 5–10) so the map is readable.
4. Tune, then **File → Save → Screenshot (PNG)** at high resolution (300 dpi). Export as `keyword_network.png`.
5. *(Recommended)* Save the `.txt` map/network files so the figure is reproducible.

Alternatively, the Bibliometrix `thematicMap()` / `conceptualStructure()` plots can serve as the thematic figure — export via biblioshiny.

### 2.2 PRISMA 2020 flow diagram (Figure 1)

Easiest route — the free **PRISMA2020** R package / Shiny app:

```r
install.packages("PRISMA2020")
library(PRISMA2020)
# Edit the template CSV with your real counts, then:
data <- read.csv("PRISMA.csv")
plot <- PRISMA_flowdiagram(PRISMA_data(data))
PRISMA_save(plot, filename = "prisma_flow.png")
```

Or use the online generator at **estech.shinyapps.io/prisma_flowdiagram/** — fill in the boxes, download PNG. Numbers you need:

- **Identification:** records from Scopus + records from WoS (from 1.2/1.3 hit counts)
- **Duplicates removed:** from 1.4
- **Screened / excluded** (title-abstract), **Full-text assessed / excluded** (with reasons), **Included** — from your two-reviewer screening log.

---

## Part 3 — Build the References section with verified DOI entries

### 3.1 Recommended: BibTeX workflow on Overleaf (cleanest)

**Step A — collect verified references.** Import your **included-studies set** (the RIS/BibTeX from Part 1) into **Zotero** (free) or Mendeley. Every Scopus/WoS entry already carries a real DOI and metadata — that is your verification.

**Step B — export a `.bib` file.** In Zotero: select the included studies → right-click → *Export Items* → format **BibTeX** → save as `references.bib`. Upload it to your Overleaf project.

**Step C — switch the preamble.** Uncomment the natbib lines (already provided in the `.tex`) and move them into the preamble:

```latex
\usepackage[round]{natbib}
\bibliographystyle{apalike}   % APA-like; or apacite / biblatex-apa for strict APA 7
```

**Step D — cite in text** using the BibTeX keys (Zotero shows them, e.g., `smith2023`):

```latex
Deep learning now matches specialists in several imaging tasks \citep{smith2023}.
Rajkomar et al. \citet{rajkomar2018} scaled prediction across health systems.
```

- `\citep{key}` → (Author, Year)
- `\citet{key}` → Author (Year)

**Step E — replace the placeholder References section** with:

```latex
\bibliography{references}
```

Overleaf auto-runs BibTeX; the list renders alphabetically with hanging indents automatically.

### 3.2 Strict APA 7

`apalike` is close but not exact APA 7. For strict compliance use biblatex:

```latex
\usepackage[style=apa,backend=biber]{biblatex}
\addbibresource{references.bib}
```

and end the document with `\printbibliography`. Set the Overleaf bibliography backend to **Biber** (usually automatic).

### 3.3 Self-contained alternative (no .bib)

Export the reference list from Zotero directly in **APA 7** style (right-click → *Create Bibliography* → APA 7th → copy) and paste each entry into the hanging-indent `list` environment, keeping the DOI as `\url{...}`. Workable, but the BibTeX route is less error-prone and keeps in-text citations synced.

### 3.4 Verify every DOI resolves

Before submission, spot-check (or script) that each DOI resolves at `https://doi.org/<doi>`. Any entry without a resolvable DOI should be re-checked or removed — Scopus/WoS-sourced entries will nearly all have one.

---

## Quick checklist to close the loop

| Placeholder in the `.tex` | Replace with |
|---|---|
| `N ≈ [INSERT]` (Results intro) | Final included count from PRISMA |
| Table 1 `[INSERT]` cells | `summary(biblioAnalysis(M))` annual counts |
| Leading Contributors prose | Top-10 tables from biblioshiny |
| `Figure~\ref{fig:prisma}` framebox | `\includegraphics{prisma_flow.png}` |
| `Figure~\ref{fig:keywords}` framebox | `\includegraphics{keyword_network.png}` |
| Co-citation section | VOSviewer co-citation map + description |
| References "Verification Status Note" | `\bibliography{references}` from verified `.bib` |
| AI Usage Disclosure caveat | Update once data is real (remove "illustrative placeholders" wording) |

---

## Tools referenced

| Tool | Cost | Use | URL |
|---|---|---|---|
| Scopus | Subscription | Primary bibliographic source | scopus.com |
| Web of Science | Subscription | Second bibliographic source | webofscience.com |
| Bibliometrix / biblioshiny | Free (R) | Counts, tables, thematic maps | bibliometrix.org |
| VOSviewer | Free | Keyword & co-citation networks | vosviewer.com |
| PRISMA2020 | Free (R / Shiny) | PRISMA flow diagram | estech.shinyapps.io/prisma_flowdiagram/ |
| Zotero | Free | Reference management + BibTeX export | zotero.org |
| Overleaf | Free tier | LaTeX compilation | overleaf.com |
