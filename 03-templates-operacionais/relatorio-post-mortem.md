# 📊 Relatório *Post-Mortem* e Análise de Causa Raiz (RCA)

Modelo para análise pós-incidente focada em aprendizagem sistémica, eliminação de causas raiz e acompanhamento de planos de ação.

---

## 1. Resumo Executivo
- **ID do Incidente:** `INC-AAAA-MM-DD-001`
- **Data da Reunião de *Post-Mortem*:** `AAAA-MM-DD` (meta: até 5 dias úteis após o encerramento)
- **Impacto Resumido:** [Descrever serviços afetados, duração da indisponibilidade, impacto financeiro ou regulatório e titulares envolvidos, se aplicável]
- **Métricas Chave:**
  - **MTTD (Tempo Médio para Detetar):** `[Ex.: 25 min]`
  - **MTTC (Tempo Médio para Conter):** `[Ex.: 40 min]`
  - **MTTR (Tempo Médio para Recuperar):** `[Ex.: 4h 30min]`

---

## 2. Análise de Causa Raiz (RCA)
- **Causa Técnica / Operacional Raiz:** [O que falhou no sistema, configuração, processo ou controlo que permitiu o incidente ou a sua propagação]
- **Fatores Contribuintes:** [Ex.: alerta sem prioridade adequada, falta de segmentação, documentação desatualizada]
- **O que Funcionou Bem:** [Pontos fortes da resposta, deteção ou coordenação entre equipas]
- **O que Pode Melhorar:** [Gargalos, atrasos de comunicação ou lacunas técnicas identificadas]

---

## 3. Plano de Ação Preventivo e Corretivo

| ID Ação | Descrição da Melhoria / Controlo | Framework / Requisito | Responsável | Prazo | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `AC-01` | [Ex.: Implementar MFA resistente a *phishing* em contas privilegiadas] | `ISO 27002 / NIST CSF` | `[Nome / Área]` | `AAAA-MM-DD` | `Aberto` |
| `AC-02` | [Ex.: Rever regra de alerta e automatizar isolamento de *endpoint*] | `NIST SP 800-61` | `[Nome / Área]` | `AAAA-MM-DD` | `Em curso` |
| `AC-03` | [Ex.: Atualizar inventário de dados pessoais / RoPA afetado] | `LGPD Art. 37 / 48` | `DPO / Segurança` | `AAAA-MM-DD` | `Aberto` |
