# Changelog

## [1.0.1] — 2026-05-12

### Correções

- **Gráfico em branco ao trocar ativo** — range X salvo era de outro ativo (ex: 2020–2040) e era aplicado ao novo ativo (emissão 2022), sem intersecção com os dados. Agora o restore clampra o range ao intervalo disponível do ativo atual; se não houver intersecção, reseta para o range completo.
- **Salvar/restaurar exibição por ativo** — chave de localStorage era genérica (`display_prefs_atv-mount`), compartilhada por todos os ativos. Agora usa `display_prefs_ativo_<ID>` — cada ativo tem sua própria chave. Salvar/restaurar e auto-restaurar são completamente isolados entre ativos.
- **Geolocalização** — cidade detectada via Nominatim/OpenStreetMap em vez de hardcode "São Paulo".
- **Temas manhã/tarde** — paleta atualizada para azul (manhã) e verde (tarde) em vez de âmbar/marrom.
- **ResizeObserver** para render dos charts — resolve gráfico em branco quando o container ainda não tinha dimensões ao montar.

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
- Prêmio Y1 retrocomputado do espelho PDF
- Curva CS real: ipcaApolice histórico + ipcaInput futuro
- Curva Resgate real: DB2 x (1+ipcaApolice)^n
- Cards IPCA Apólice + IPCA PMBAC lado a lado
- IPCA projetado editável com re-render em tempo real

#### Interface
- Temas automáticos por horário: madrugada, manhã, tarde, noite
- Salvar/restaurar exibição por ativo em localStorage
- Persistência localStorage + export/import JSON
- Busca por apólice, nome ou CPF
