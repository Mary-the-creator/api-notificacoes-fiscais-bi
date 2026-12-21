# Notificações fiscais para Power BI

API somente leitura, com documentação, Power Query e medidas DAX.

**Área:** Integrações e APIs

![Protótipo](tela.png)

## Problema
O time de dados precisava analisar notificações e prazos fora do ServiceNow.

## Solução
- Scripted REST com paginação e carga incremental
- Acesso por usuário de serviço, função e ACLs dedicadas
- Power Query com categorização por órgão
- Calendário civil e de safra, situação de prazo e conversão em dólar

## Como funciona
```mermaid
flowchart LR
  T[(Tabela de notificações)] --> A[API somente leitura] --> Q[Power Query] --> B[Painel Power BI]
```

## Tecnologias
Scripted REST API · GlideRecordSecure · ACLs · Power Query · DAX

## Neste repositório
- `prototipo.html`: protótipo navegável no navegador (baixe e abra)

> Projeto desenvolvido na Agro Amazônia. Telas recriadas para portfólio no padrão visual do ConectAA, com dados fictícios; trechos de código, quando há, foram reescritos e resumidos e não são o código de produção.
