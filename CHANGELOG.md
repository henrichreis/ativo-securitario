# Changelog

## [1.0.0] — 2026-05-11

### Release inicial

#### Cenário: Novo Ativo
- Inputs: produto (WL05/WL10/WV10), sexo, idade, CS, IPCA projetado, CDI, classe
- DB1: prêmio unitário por R$1.000 CS (todas idades 14-65, M/F)
- DB2: tabela de resgates (60 anos × idades, WL10 completo)
- DB3: engine de cálculo (60 linhas × 20+ colunas)
- KPI cards: Prêmio Y1 IPCA, Prêmio Yfim IPCA, Prêmio Total IPCA, Custo do Capital
- Marcos do Plano: 3 anos selecionáveis com todos os indicadores
- Gráfico Profile: CS IPCA, Resgate IPCA, RF CDI, Prêmio IPCA Ac.
- Gráfico ROI: ROI WL real vs CDI nominal
- Gráfico Alavancagem & Custo (dual axis)
- Tabela DB3 completa com destaque de marcos

#### Cenário: Acompanhar Ativo
- Import PDF espelho Prudential (PDF.js, 3 estratégias de parsing)
- Extração automática: apólice, nome, CPF, DOB, sexo, produto, CS atual, prêmio
- Cálculo IPCA Apólice: (csAtual/csEmissao)^(1/anos) - 1
- Cálculo IPCA PMBAC: (resgateAtual/resgNomDB2)^(1/anos) - 1
- Prêmio Y1 retrocomputado do espelho PDF (premioY7 / ipcaApol^6)
- Curva CS real: ipcaApolice histórico + ipcaInput futuro
- Curva Resgate real: DB2 x (1+ipcaApolice)^n (nova coluna DB3)
- Cards IPCA Apólice + IPCA PMBAC lado a lado
- IPCA projetado editável com re-render em tempo real

#### Interface
- Temas automáticos por horário: madrugada, manhã (azul), tarde (verde), noite
- Geolocalização via Nominatim/OpenStreetMap
- Salvar/restaurar exibição (ranges, séries, marcos) em localStorage
- Persistência localStorage + export/import JSON
- Busca por apólice, nome ou CPF
- Linha vertical "hoje" nos 3 gráficos
