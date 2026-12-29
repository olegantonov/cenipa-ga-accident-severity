# Resultados — Experiência do PIC e severidade (aviação geral BR, 2007–2024)

> **Superseded / Superado.** First version of the analysis, with some reports linked to the wrong aircraft. Do not cite these results. Corrected results: [README](README.md) and https://doi.org/10.17632/cztmk38x77.1

N total no dataset: 819 | fatais: 195 (23.8%)
Com h_total: 800 | com h_tipo: 555

## Tabela 1 — Características por desfecho (fatal vs não-fatal)

**Horas totais PIC** (mediana [IIQ]): fatal 1300 [442–3485] | não-fatal 1300 [345–4489] | Mann-Whitney p=0.890

**Horas no tipo** (mediana [IIQ]): fatal 223 [48–969] | não-fatal 400 [105–1275] | Mann-Whitney p=0.007

**Tipo de operação** — não-fatal n=621, fatal n=195 | χ² p=0.000
  - AGRÍCOLA: não-fatal 184 (30%) | fatal 54 (28%)
  - INSTRUÇÃO: não-fatal 129 (21%) | fatal 15 (8%)
  - PRIVADA: não-fatal 245 (39%) | fatal 100 (51%)
  - TÁXI AÉREO: não-fatal 63 (10%) | fatal 26 (13%)

**Fase de voo** — não-fatal n=624, fatal n=195 | χ² p=0.000
  - Aproximação/Pouso: não-fatal 236 (38%) | fatal 25 (13%)
  - Cruzeiro: não-fatal 59 (9%) | fatal 31 (16%)
  - Decolagem/Subida: não-fatal 152 (24%) | fatal 50 (26%)
  - Manobra/Especializada: não-fatal 120 (19%) | fatal 45 (23%)
  - Outras: não-fatal 57 (9%) | fatal 44 (23%)

**Tipo de motor** — não-fatal n=623, fatal n=195 | χ² p=0.260
  - PISTÃO: não-fatal 531 (85%) | fatal 159 (82%)
  - TURBINA: não-fatal 92 (15%) | fatal 36 (18%)

**Faixa de horas totais** — não-fatal n=606, fatal n=194 | χ² p=0.712
  - <100: não-fatal 66 (11%) | fatal 21 (11%)
  - 100–500: não-fatal 129 (21%) | fatal 35 (18%)
  - 500–1000: não-fatal 77 (13%) | fatal 31 (16%)
  - 1000–5000: não-fatal 204 (34%) | fatal 68 (35%)
  - ≥5000: não-fatal 130 (21%) | fatal 39 (20%)

## Paradoxo de Simpson — horas medianas por operação × desfecho

| Operação | n | %fatal | h_med FATAL | h_med NÃO-FATAL |
|---|---|---|---|---|
| PRIVADA | 345 | 29% | 1000 | 1200 |
| AGRÍCOLA | 238 | 23% | 1300 | 1700 |
| INSTRUÇÃO | 144 | 10% | 482 | 300 |
| TÁXI AÉREO | 89 | 29% | 4150 | 6792 |

## Modelo logístico multivariável (desfecho: fatal)

Quedas (primário): 800 com h_total; sem operação válida=3, sem motor=1, sem ano=0 → N=796
N complete-case: 796 | eventos: 194

### ORs ajustados
| Termo | OR | IC95% | p |
|---|---|---|---|
| C(operacao, Treatment('PRIVADA'))[T.AGRÍCOLA] | 0.50 | 0.28–0.88 | 0.016 |
| C(operacao, Treatment('PRIVADA'))[T.INSTRUÇÃO] | 0.32 | 0.16–0.62 | 0.001 |
| C(operacao, Treatment('PRIVADA'))[T.TÁXI AÉREO] | 0.92 | 0.46–1.82 | 0.804 |
| C(fase_g)[T.Cruzeiro] | 4.56 | 2.40–8.67 | 0.000 |
| C(fase_g)[T.Decolagem/Subida] | 3.60 | 2.01–6.47 | 0.000 |
| C(fase_g)[T.Manobra/Especializada] | 6.28 | 3.00–13.11 | 0.000 |
| C(fase_g)[T.Outras] | 8.33 | 4.45–15.59 | 0.000 |
| C(motor)[T.TURBINA] | 1.47 | 0.86–2.49 | 0.158 |
| log_h | 0.91 | 0.83–1.01 | 0.071 |
| bimotor | 1.51 | 0.90–2.54 | 0.123 |
| ano | 0.98 | 0.94–1.02 | 0.249 |

OR por aumento de 1 unidade em ln(horas) = 0.91 (IC95% 0.83–1.01)
→ OR por **duplicação** das horas de voo = 0.938

**Diagnósticos:** pseudo-R²(McFadden)=0.103 | AUC=0.720 | LLR p=9.8e-15 | Hosmer-Lemeshow p=0.183 (boa calibração)
VIF máx = 2.06 (sem colinearidade preocupante se <5)

## Não-linearidade (spline natural em log-horas)

Teste de não-linearidade (LR spline vs linear): χ²=4.82, df=2, p=0.090
→ sem evidência de não-linearidade (efeito ~log-linear)

## Modelo secundário — experiência NO TIPO de aeronave

Quedas (in-type): 555 com h_tipo; sem operação válida=0, sem motor=1, sem ano=0 → N=554
Missing in-type por operação (relevante p/ limitação de falta diferencial):
  - PRIVADA: 31% missing (n=345)
  - AGRÍCOLA: 34% missing (n=238)
  - INSTRUÇÃO: 44% missing (n=144)
  - TÁXI AÉREO: 11% missing (n=89)

N=554 | eventos=141
**OR por ln(horas no tipo) = 0.82 (IC95% 0.72–0.93), p=0.002**
→ OR por duplicação das horas no tipo = 0.872 (redução de 13% nas chances de fatalidade)
Ajustando AMBAS no mesmo modelo (N=554; só casos com as duas medidas): OR total=0.84 (p=0.056) | OR no_tipo=0.88 (p=0.109)
Colinearidade total × in-type (subconjunto conjunto, N=554): r=0.60

## Fatores contribuintes (CENIPA) × experiência do PIC

N com fatores codificados: 746 | fator humano em 50% | fator operacional em 96% | fator material em 3%

% com FATOR HUMANO por faixa de horas totais:
  - <100: 54% (n=80)
  - 100–500: 51% (n=153)
  - 500–1000: 47% (n=99)
  - 1000–5000: 50% (n=252)
  - ≥5000: 51% (n=152)

OR(fator humano) por ln(horas totais) = 0.97 (0.89–1.07), p=0.559

Fatalidade quando há fator humano: 40% vs sem fator humano: 10%

## Análises de sensibilidade

(a) Excluindo instrução (N=660): OR log_h = 0.92 (0.83–1.02), p=0.106
(b) Desfecho 'destruída' (N=796): OR log_h = 0.93 (0.83–1.04), p=0.175
(c) Horas NO TIPO (N=554): OR log_h_tipo = 0.82 (0.72–0.93), p=0.002
(d) Imputação múltipla (10 imp., missing h_total=2.3%): OR log_h = 0.93 (0.84–1.04) — materialmente igual ao complete-case (OR 0.91)
(e) Imputação múltipla do IN-TYPE (10 imp., missing h_tipo=32.2%): OR log_h_tipo = 0.91 (0.83–1.01) — vs complete-case (OR 0.82)