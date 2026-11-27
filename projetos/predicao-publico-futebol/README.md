# Predição de Público em Jogos de Futebol

> Produto de dados que estima o público pagante de uma partida (Brasileirão Séries A e B e demais competições) ponderando popularidade do adversário, rivalidade, dia da semana, feriados, dia do mês (ciclo financeiro) e clima.

## Objetivo & Contexto de Negócio

Prever o público de uma partida a partir de fatores de calendário, perfil do confronto e clima, e entregar um **app interativo**: o usuário seleciona o time/partida e vê o público previsto com a decomposição do peso de cada fator.

Hipóteses a validar:
- Clássicos e adversários populares → público maior.
- Jogos em dia de semana e contra times pequenos → público menor.
- Feriado (e véspera) → público maior.
- Fim de mês (endividamento) → público menor.
- Chuva forte → público menor.

## Escopo

- **Clubes-alvo:** os 20 da Série A 2026 + os 20 da Série B 2026.
- **Janela:** temporadas 2024, 2025 e 2026.
- **Fora do Git:** a coleta (scripts e dados brutos) fica em `coleta-local/` e `data/raw/`, ambos ignorados no `.gitignore`.

## Estrutura

```text
predicao-publico-futebol/
├── coleta-local/        # (NÃO versionado) coletor da fonte
├── data/raw/            # (NÃO versionado) CSVs brutos por ano
├── engenharia-de-dados/ # (a fazer) PostgreSQL, Bronze/Silver/Gold, APIs de clima e feriados
├── sql/                 # (a fazer)
├── analise-de-dados/    # (a fazer) EDA e validação das hipóteses
├── ciencia-de-dados/    # (a fazer) features, modelo, SHAP
├── produto-de-dados/    # (a fazer) app Streamlit
└── README.md
```

## Status atual (26/11/2026)

### Etapa 1 - Coleta: parcialmente concluída

| Ano | Série A | Série B | Arquivo |
|---|---|---|---|
| 2024 | 380 | 380 | `data/raw/partidas_2024.csv` |
| 2025 | 380 | 380 | `data/raw/partidas_2025.csv` |
| 2026 | 380 (361 encerradas) | 388 (384 encerradas) | `data/raw/partidas_2026.csv` |

Total: **2.288 partidas**, 1 linha por jogo. Colunas: `id_partida, ano, competicao, serie, id_campeonato, fase, rodada, datahora, id_clube_mandante, mandante, uf_mandante, id_clube_visitante, visitante, uf_visitante, placar_mandante, placar_visitante, estadio, cidade, publico_pagante, publico_total, ocupacao_pct, renda_bruta, renda_liquida, status, arbitro_principal`.

Como reexecutar (a partir de `coleta-local/`):

```bash
python coletar_partidas.py --ano 2026 --series Serie-A Serie-B --pausa 2
```

O coletor usa pausa fixa de 2s entre chamadas, interrompe em 403/429 e grava checkpoint por rodada em `data/raw/checkpoints/` (reexecutar não repete requisições).

### Pendências conhecidas de qualidade (tratar na Silver)
- 4 IDs de partida duplicados (playoffs da Série B 2026) → deduplicar por `id_partida` + fase.
- 12 jogos encerrados sem público (8 em 2024, 4 em 2026) → filtrar.
- 23 jogos de 2026 ainda agendados (sem público) → fora do treino.
- Renda líquida pode ser negativa em jogos pequenos (dado real).
- 2024/2025 incluem clubes que não estão nas Séries A/B de 2026 → filtrar pelos 40 clubes-alvo.

## Próximos passos (retomar daqui)

1. **Decidir competições adicionais** e coletar: Copa do Brasil, estaduais dos clubes A/B, Copa do Nordeste/Verde, Libertadores/Sul-Americana. O coletor hoje trata uma competição por vez; precisa de modo multi-competição filtrando jogos com algum dos 40 clubes (IDs de clube são globais no site). Séries C e D ficam de fora.
2. **Etapa 2 - Engenharia de dados:** PostgreSQL (Docker), camadas Bronze → Silver → Gold, tabelas seed (40 clubes, estádios com capacidade e lat/lon, rivalidades, feriados locais), integração Open-Meteo (clima) e BrasilAPI (feriados).
3. **Etapa 3 - EDA:** validar as hipóteses (fim de mês, feriado, chuva, clássico).
4. **Etapa 4 - Modelo:** baseline + LightGBM/XGBoost com validação temporal e SHAP.
5. **Etapa 5 - Produto:** app Streamlit com seleção de partida e gráfico de ponderação.

## Notas de ambiente
- Python 3.15 em `C:\Users\rodrigo\AppData\Local\Python\bin\python.exe` (pandas e numpy instalados; falta requests, SQLAlchemy, psycopg, scikit-learn, lightgbm, shap, streamlit).
- Git em `C:\Users\rodrigo\AppData\Local\Programs\Git\cmd\git.exe` (fora do PATH).
- Docker não está instalado (necessário para a Etapa 2, ou usar PostgreSQL local).
