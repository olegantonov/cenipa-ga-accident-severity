# Experiência de voo do piloto e gravidade de acidentes na aviação geral brasileira

[![Code license: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Data & text: CC BY 4.0](https://img.shields.io/badge/data%20%26%20text-CC%20BY%204.0-lightgrey.svg)](CC-BY-4.0.md)

Estudo com dados abertos do CENIPA que testa se a experiência de voo do piloto em
comando (PIC) muda a chance de um acidente de avião da aviação geral brasileira
terminar em morte. O repositório traz o código, a base, as figuras e o manuscrito da
primeira versão da análise, superada pela revisão de setembro de 2026.

> **Atenção: os resultados mudaram.** A primeira versão ligou parte dos relatórios à
> aeronave errada. A revisão corrigiu essa ligação, e a associação entre experiência
> e fatalidade ficou inconclusiva. Os números abaixo são os da revisão. Os arquivos
> deste repositório ainda são os da primeira versão: não os use para citar resultados.

[Read in English](#english-version)

## O que o estudo responde

- **Pergunta:** as horas de voo do PIC, totais e no tipo da aeronave acidentada,
  estão associadas a um desfecho fatal?
- **Recorte:** acidentes com aviões da aviação geral investigados pelo CENIPA entre
  2007 e 2024, uma linha por aeronave acidentada (variáveis em [`codebook.md`](codebook.md)).
- **Fontes:** relatórios finais em PDF, de onde saem as horas do PIC, e os CSVs de
  dados abertos do CENIPA (ocorrências, aeronaves, tipos de ocorrência e fatores
  contribuintes).
- **Limite:** o estudo compara acidentes entre si. Ele não estima taxa de acidentes,
  porque o registro não traz as horas voadas pela frota.

## Resultados principais (revisão de setembro de 2026)

O código e os resultados agregados da revisão estão no
[Mendeley Data, V1](https://doi.org/10.17632/cztmk38x77.1).

| Medida | Resultado |
|---|---|
| Registros na base | 800 aeronaves em 800 ocorrências, das quais 199 fatais (24,9%) |
| Horas totais do PIC, OR ajustado por duplicação das horas | 0,93 (IC95% 0,85–1,01), p=0,100, n=764 |
| Horas no tipo, OR ajustado por duplicação das horas | 0,94 (IC95% 0,86–1,01), p=0,104, n=676 |
| Teste de não linearidade (spline natural) | χ²=1,59, gl=2, p=0,452 |
| Fase de voo, OR contra aproximação/pouso | cruzeiro 4,45; decolagem/subida 3,32; manobra/especializada 5,52; outras/indeterminada 7,17 |
| Operação, OR contra privada | agrícola 0,46; instrução 0,29; táxi aéreo 0,96 |
| Fatalidade com e sem fator humano codificado | 39,9% e 11,3% |

As estimativas apontam para menor chance de morte com mais experiência, mas os dois
intervalos de confiança incluem 1. O estudo não permite afirmar que a experiência
reduz a gravidade do acidente, nem que há relação de causa.

### O que mudou

| | Primeira versão (este repositório) | Revisão |
|---|---|---|
| Registros | 819, 195 fatais | 800, 199 fatais |
| Horas totais | OR 0,91 por ln(horas), p=0,071 | OR 0,93 por duplicação, p=0,100 |
| Horas no tipo | OR 0,82 por ln(horas), p=0,002 | OR 0,94 por duplicação, p=0,104 |

As duas colunas usam escalas diferentes para as horas, então os ORs não se comparam
diretamente. A principal mudança é que a proteção atribuída às horas no tipo deixou
de ser estatisticamente significativa.

## Arquivos da primeira versão

`manuscrito.*`, `resultados.md`, `dataset_analitico.csv`, `horas_voo.json` e
[`figuras/`](figuras) ficam no repositório como registro histórico.

## Como reproduzir

Os comandos abaixo refazem a **primeira versão**, já superada, a partir de
`dataset_analitico.csv`. Eles não reproduzem os números da revisão, cujo código está
no [Mendeley Data](https://doi.org/10.17632/cztmk38x77.1). Use Python 3.12; o
`requirements.txt` fixa as versões usadas.

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python analise.py      # lê dataset_analitico.csv e regrava resultados.md e figuras/*.png
python gerar_docx.py   # converte manuscrito.md em manuscrito.docx
```

O pipeline completo (raspagem dos relatórios, extração das horas e montagem da base)
baixa cerca de 3 GB de PDFs e precisa de tela gráfica. Os passos estão em
[Full pipeline from scratch](#full-pipeline-from-scratch).

## Como citar

Os metadados estão em [`CITATION.cff`](CITATION.cff). Na página do repositório, o
botão "Cite this repository" gera a referência em APA e BibTeX a partir desse
arquivo. As referências do manuscrito estão em [`referencias.bib`](referencias.bib).

> Marques, D. (2026). *Pilot flight experience and accident severity in Brazilian
> general aviation: code, data and manuscript* [Software].
> https://github.com/olegantonov/cenipa-ga-accident-severity

## Licença

Código (`*.py`) sob MIT ([`LICENSE`](LICENSE)). Manuscrito, figuras e dados
derivados sob CC BY 4.0 ([`CC-BY-4.0.md`](CC-BY-4.0.md)). Os CSVs do CENIPA em
`dataset/` são dados abertos do governo federal.

---

## English version

**Pilot flight experience and accident severity in Brazilian general aviation**

Reproducible research compendium for a register-based, cross-sectional study of
whether **pilot-in-command (PIC) flight experience** is associated with the
**severity** (fatal vs non-fatal) of **general-aviation airplane accidents in
Brazil (2007–2024)**. Data come from the final reports and open data of the
Brazilian Aeronautical Accident Investigation and Prevention Center (**CENIPA**).

This repository contains the pipeline, de-identified dataset, figures and manuscript
of the **first version** of the analysis, superseded by the September 2026 revision.

> **The results have changed.** The first version linked some reports to the wrong
> aircraft. After correction, the association between experience and fatality is
> inconclusive. The findings below come from the revision. The files in this
> repository are still those of the first version: do not cite results from them.

### Key findings (September 2026 revision)

Code and aggregate results of the revision are available from
[Mendeley Data, V1](https://doi.org/10.17632/cztmk38x77.1).

- The revised sample has **800** accident-aircraft records from 800 occurrences,
  199 of them fatal (24.9%).
- **Total** PIC hours: adjusted OR 0.93 per doubling of hours
  (95% CI 0.85–1.01; p=0.100; n=764).
- **In-type** hours: adjusted OR 0.94 per doubling
  (95% CI 0.86–1.01; p=0.104; n=676).
- Both intervals include 1, so the study does not support a claim that experience
  lowers accident severity. No departure from log-linearity was detected (p=0.452).
- Flight phase and type of operation had the strongest adjusted associations with
  fatality (cruise OR 4.45 vs approach/landing; instruction OR 0.29 vs private).
- The first version reported a protective in-type association (OR 0.82 per ln-hour,
  p=0.002). That result does not hold after the linkage correction.

> Design note: the study models severity **conditional on an accident**; it does
> not estimate accident *rates*, which would require exposure data absent from the
> registry.

### Repository structure

```
.
├── cenipa.py               # scraper: CENIPA final reports (Camoufox bypasses Cloudflare Turnstile)
├── baixar_dadosabertos.py  # helper to locate/fetch the open-data CSVs
├── extrair_pdfs.py         # PDF → structured sections (PyMuPDF), per report
├── extrair_horas.py        # parse PIC flight hours from the reports
├── montar_dataset_v2.py    # join + build the analytic dataset (current open data, 2007–2025)
├── analise.py              # statistics (statsmodels) + figures
├── gerar_docx.py           # render the manuscript to .docx
├── dataset/                # CENIPA open-data CSVs (public; ';'-delimited, latin-1)
├── dataset_analitico.csv   # analytic dataset (one row per accident aircraft; de-identified)
├── codebook.md             # variable dictionary for the analytic dataset
├── horas_voo.json          # extracted PIC flight hours (intermediate)
├── links_reais.json        # report catalogue (number, registration, date, PDF links)
├── figuras/                # figures (PNG, 300 dpi)
├── manuscrito.md           # manuscript (Markdown source)
├── manuscrito.docx         # manuscript (formatted, first version)
├── manuscrito.tex          # manuscript (LaTeX, elsarticle)
├── referencias.bib         # references (BibTeX)
├── requirements.txt
├── CITATION.cff
├── LICENSE                 # MIT (code)
└── CC-BY-4.0.md            # CC BY 4.0 (data, figures, manuscript)
```

**Not included** (by design): the raw report PDFs (~3 GB; re-downloadable via
`cenipa.py`), the per-report extracted JSON (large; regenerable), and any
third-party copyrighted material (cited articles, the journal's author guide).

### Data sources

- **CENIPA open data** (occurrences, aircraft, occurrence types, contributing
  factors): https://dados.gov.br/dados/conjuntos-dados/ocorrencias-aeronauticas-da-aviacao-civil-brasileira
- **CENIPA final reports** (PDF): https://sistema.cenipa.fab.mil.br/cenipa/paginas/relatorios/relatorios.php
  (behind Cloudflare Turnstile; `cenipa.py` uses Camoufox to access them).

### Reproducing the study

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
```

#### Re-run the analysis only (no large downloads)
The de-identified `dataset_analitico.csv` is included, so you can reproduce the
results, tables and figures of the superseded first version:

```bash
python analise.py        # → resultados.md + figuras/*.png (300 dpi)
python gerar_docx.py     # → manuscrito.docx
```

#### Full pipeline from scratch
Requires a graphical display (the scraper opens a real browser; click the
Cloudflare checkbox if prompted) and downloads ~3 GB of PDFs.

```bash
python -m camoufox fetch          # one-time: fetch the anti-detection browser
python cenipa.py                  # 1. scrape final reports (PDFs) + links_reais.json
python extrair_pdfs.py            # 2. PDF → extraidos/*.json (sectioned text)
python extrair_horas.py           # 3. parse PIC flight hours → horas_voo.json
python montar_dataset_v2.py       # 4. build dataset_analitico.csv (+ codebook.md)
python analise.py                 # 5. statistics + figures → resultados.md
python gerar_docx.py              # 6. manuscript → manuscrito.docx
```

Notes on method: the CENIPA site is protected by Cloudflare Turnstile; the
scraper uses **Camoufox** (an anti-detection Firefox). Earlier attempts with
Playwright/Patchright did not pass the challenge. Report-PDF URLs are irregular,
so links are scraped from the results table rather than guessed.

### How to cite

See [`CITATION.cff`](CITATION.cff). The manuscript bibliography is in
[`referencias.bib`](referencias.bib).

### License

- **Source code** (`*.py`): MIT — see [`LICENSE`](LICENSE).
- **Manuscript, figures, derived data**: CC BY 4.0 — see
  [`CC-BY-4.0.md`](CC-BY-4.0.md).
- **Underlying CENIPA CSVs**: Brazilian government open data (public).

### Author

**Daniel Marques** — Universidade de Brasília (UnB) — daniel.guilherme@aluno.unb.br · GitHub [@olegantonov](https://github.com/olegantonov)
