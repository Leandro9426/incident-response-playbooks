# 🕒 Registo de Incidente e Linha do Tempo (*Timeline*)

Documento operacional para rastreabilidade cronológica, preservação de evidências e auditoria durante a resposta a incidentes.

---

## 1. Identificação do Incidente
- **ID do Incidente:** `INC-AAAA-MM-DD-001`
- **Título / Resumo:** [Ex.: Detecção de ransomware em servidor de ficheiros]
- **Severidade Classificada:** `[ ] P1 - Crítico  [ ] P2 - Alto  [ ] P3 - Médio  [ ] P4 - Baixo`
- **Data / Hora de Detecção (UTC / Local):** `AAAA-MM-DD HH:MM (-03:00)`
- **Data / Hora de Encerramento Técnico:** `AAAA-MM-DD HH:MM (-03:00)`
- **Incident Commander (IC):** `[Nome]`
- **DPO Acionado?** `[ ] Sim  [ ] Não` | **Envolve Dados Pessoais (LGPD)?** `[ ] Sim  [ ] Não  [ ] Em avaliação`

---

## 2. Linha do Tempo Cronológica

| Data / Hora | Origem / Fonte | Descrição do Evento ou Ação Executada | Responsável | Evidência / Referência |
| :--- | :--- | :--- | :--- | :--- |
| `AAAA-MM-DD HH:MM` | `SIEM / EDR / Utilizador` | Evento inicial detetado ou reportado. | `[Nome]` | `[ID Alerta / Ticket]` |
| `AAAA-MM-DD HH:MM` | `CSIRT` | Triagem concluída e severidade definida. | `[Nome]` | `[Nota de triagem]` |
| `AAAA-MM-DD HH:MM` | `CSIRT / Infra` | Contenção imediata aplicada (isolamento / bloqueio). | `[Nome]` | `[Log / Registo de alteração]` |
| `AAAA-MM-DD HH:MM` | `DPO / Jurídico` | Avaliação de impacto regulatório / LGPD iniciada. | `[Nome]` | `[Parecer / Registo interno]` |

---

## 3. Registo de Evidências e Cadeia de Custódia
- **Artefactos recolhidos:** [Ex.: imagem de memória, *logs* de firewall, *hashes* SHA-256 de ficheiros suspeitos]
- **Local seguro de armazenamento:** [Repositório de evidências restrito / cofre forense]
- **Observações de integridade:** [Registar quem acedeu, quando e com qual finalidade]
