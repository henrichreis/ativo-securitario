# Ativo.Securitário · Lâmina Dinâmica

Dashboard HTML single-file para análise e acompanhamento de ativos securitários WL05 / WL10 / WV10 da Prudential.

## Features

- **Novo Ativo** — simulação completa com DB1 (prêmio unitário) e DB2 (resgate), projeção 60 anos
- **Acompanhar Ativo** — import de espelho PDF, cálculo de IPCA Apólice e IPCA PMBAC
- **Gráficos interativos** — Profile (CS, Resgate, RF CDI, Prêmio), ROI, Alavancagem
- **Temas automáticos** — madrugada / manhã / tarde / noite por horário local
- **Geolocalização** — cidade detectada automaticamente
- **Persistência local** — localStorage, export/import JSON

## Uso

Abrir `ativo_securitario.html` diretamente no browser. Sem servidor necessário.

## Versões

| Versão | Data | Descrição |
|--------|------|-----------|
| v1.0.0 | 2026-05-11 | Release inicial |

## Tecnologias

- Chart.js 4.4.1 · PDF.js 3.11.174
- Fontes: DM Mono, Syne, Fraunces
- Dados DB1/DB2 embarcados (STANDARD class)

---
*Lâmina dinâmica · Análise de WL05 / WL10 / WV10*