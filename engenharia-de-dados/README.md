# Engenharia de Dados

Espaço dedicado a **pipelines de dados (ETL / ELT)**, ingestão, modelagem dimensional, automação e qualidade de dados.

## Padrão sugerido para novos projetos

```text
engenharia-de-dados/
└── nome-do-pipeline/
    ├── README.md        # Arquitetura do pipeline, origem/destino e como executar
    ├── src/             # Scripts de extração, transformação e carga
    └── docker/          # Containers e orquestração (quando aplicável)
```
