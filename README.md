# Experiência de voo do piloto e gravidade de acidentes na aviação geral brasileira

[![Code license: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Data & text: CC BY 4.0](https://img.shields.io/badge/data%20%26%20text-CC%20BY%204.0-lightgrey.svg)](CC-BY-4.0.md)

Estudo com dados abertos do CENIPA que testa se a experiência de voo do piloto em
comando (PIC) muda a chance de um acidente de avião da aviação geral brasileira
terminar em morte. O repositório traz o código, a base analítica, as figuras e o
manuscrito, para quem pesquisa segurança de voo e quer conferir a análise ou
reaproveitar os dados.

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

## Resultados principais

Valores copiados de [`resultados.md`](resultados.md), arquivo que `analise.py` gera.
O manuscrito discute cada um.

| Medida | Resultado |
|---|---|
| Acidentes na base | 819, dos quais 195 fatais (23.8%) |
| Horas totais do PIC, mediana [IIQ] | fatal 1300 [442–3485]; não fatal 1300 [345–4489]; Mann-Whitney p=0.890 |
| Horas totais, OR ajustado por ln(horas) | 0.91 (IC95% 0.83–1.01), p=0.071, N=796 |
| Teste de não linearidade (spline natural) | χ²=4.82, df=2, p=0.090 |
| Horas no tipo, OR por ln(horas no tipo) | 0.82 (IC95% 0.72–0.93), p=0.002, N=554 |
| Horas no tipo após imputação múltipla (32.2% faltantes) | OR 0.91 (0.83–1.01) |
| Fase de voo, OR contra aproximação/pouso | cruzeiro 4.56; decolagem/subida 3.60; manobra/especializada 6.28; outras 8.33 |
| Operação, OR contra privada | agrícola 0.50; instrução 0.32; táxi aéreo 0.92 |
| Fatalidade com e sem fator humano | 40% vs 10% |

As horas totais do PIC não separaram acidentes fatais de não fatais. As horas no
tipo da aeronave apontaram proteção, mas o manuscrito trata esse achado como
sugestivo: o dado falta em 32.2% dos acidentes e o efeito perde força na imputação
múltipla. As maiores razões de chances do modelo ficaram com a fase de voo e o tipo
de operação.

## Figuras

![Gráfico de barras com a porcentagem de acidentes fatais em cada faixa de horas totais do PIC: menos de 100, 100 a 500, 500 a 1000, 1000 a 5000 e 5000 ou mais](figuras/fig1_letalidade_faixa.png)

**Fig. 1.** Letalidade bruta por faixa de horas totais do PIC, sem ajuste, com IC95%
binomial e o n de cada faixa. O manuscrito registra 24%, 21%, 29%, 25% e 23% de
acidentes fatais, da faixa <100 h à faixa ≥5000 h.

![Gráfico de floresta com as razões de chances ajustadas de acidente fatal e seus IC95%, em escala logarítmica, com linha vertical tracejada em 1: ano, bimotor, ln(horas totais do PIC), motor a turbina, quatro fases de voo e três tipos de operação](figuras/fig3_forest.png)

**Fig. 3.** Razões de chances ajustadas de acidente fatal na regressão logística
multivariável (N=796), com IC95% por erro-padrão robusto por acidente, em escala
logarítmica. A linha tracejada marca OR=1. Fase de voo contra aproximação/pouso,
operação contra privada, motor a turbina contra pistão e horas totais por ln(horas). Os valores
estão na Tabela 2 do manuscrito.

![Curvas da probabilidade ajustada de acidente fatal em função das horas de voo do PIC: horas no tipo em linha contínua verde e horas totais em linha tracejada cinza](figuras/fig5_tipo_vs_total.png)

**Fig. 5.** Probabilidade ajustada de acidente fatal em função das horas no tipo
(linha contínua, p=0.002) e das horas totais (linha tracejada, p=0.07).

As outras duas figuras do manuscrito estão em [`figuras/`](figuras).

## Como reproduzir

O repositório inclui `dataset_analitico.csv`, então você refaz tabelas e figuras sem
baixar PDFs. Use Python 3.12; o `requirements.txt` fixa as versões que produziram os
resultados.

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

This repository contains the full pipeline — web scraping, PDF text and
flight-hour extraction, dataset assembly, statistical analysis — together with
the de-identified analytic dataset, the figures, and the manuscript.

### Key findings

- Among **819** GA airplane accidents (195 fatal, 23.8%), **total** PIC flight
  hours were **not** associated with accident fatality (adjusted OR 0.91 per
  ln-hour, 95% CI 0.83–1.01), with **no "killing-zone" nonlinearity**.
- Experience **specific to the accident aircraft type** was protective
  (OR 0.82 per ln-hour, 95% CI 0.72–0.93, p = 0.002), though this signal
  attenuated under multiple imputation of its 32% missing values.
- Severity was dominated by **flight phase** (cruise/manoeuvre ≫ approach/landing)
  and **type of operation** (agricultural/instruction less lethal than private).
- Accidents with **human contributing factors** were ~4× as lethal (40% vs 10%).

> Design note: the study models severity **conditional on an accident**; it does
> not estimate accident *rates*, which would require exposure data absent from the
> registry. See the manuscript's Discussion for this limitation.

![Forest plot of adjusted odds ratios for a fatal accident with 95% CIs on a log scale and a dashed vertical line at 1: year, multi-engine, ln(PIC total hours), turbine engine, four flight phases and three types of operation](figuras/fig3_forest.png)

**Fig. 3.** Adjusted odds ratios for a fatal accident from the multivariable
logistic regression (N=796), with cluster-robust 95% CIs, on a log scale. The
dashed line marks OR=1. Flight phase vs approach/landing, operation vs private,
turbine vs piston engine, and total hours per ln-hour. Values are in Table 2 of
the manuscript.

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
├── manuscrito.docx         # manuscript (formatted, submission-ready)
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
The de-identified `dataset_analitico.csv` is included, so you can reproduce all
results, tables and figures directly:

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
