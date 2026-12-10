# 📋 Plano de Resposta a Incidentes (IRP)

## 1. Propósito e Escopo
Estabelecer diretrizes, papéis, responsabilidades e fluxos operacionais para identificar, conter, erradicar e recuperar a organização de incidentes de segurança da informação e privacidade, alinhado ao **NIST SP 800-61 Rev. 2**, **ISO/IEC 27035** e à **LGPD (Lei nº 13.709/2018)**.

Este plano aplica-se a todos os colaboradores, terceiros, sistemas em nuvem, infraestrutura on-premises e ativos de informação sob responsabilidade da organização.

---

## 2. Estrutura de Governança e Papéis (CSIRT & Comitê de Crise)

| Papel | Responsabilidades Principais |
| :--- | :--- |
| **Incident Commander (IC)** | Coordena a resposta geral, toma decisões de contenção de alto impacto e gerencia o ritmo das atualizações. |
| **Analista de Segurança / CSIRT** | Executa triagem técnica, coleta de evidências forenses, isolamento de ativos e erradicação da ameaça. |
| **Encarregado pelo Tratamento de Dados (DPO)** | Avalia o impacto aos titulares de dados pessoais, documenta a análise de risco e conduz comunicações com a ANPD. |
| **Jurídico & Compliance** | Avalia obrigações contratuais, notificações regulatórias e preservação legal de evidências. |
| **Comunicação / Relações Públicas** | Gerencia comunicados internos, clientes e imprensa quando aprovados pelo Comitê de Crise. |

---

## 3. Fases do Ciclo de Resposta

### Fase 1: Preparação
- Manutenção de inventário de ativos críticos e contatos de emergência *out-of-band* (fora da rede corporativa).
- Realização periódica de simulações (*tabletop exercises*) e validação de backups imutáveis.

### Fase 2: Detecção e Análise
- Monitoramento contínuo via SIEM, EDR, firewalls e canais de reporte interno.
- Validação do evento, abertura de registro formal e atribuição do nível de severidade (P1 a P4).
- Preservação imediata de logs voláteis e cadeia de custódia antes de qualquer reinicialização.

### Fase 3: Contenção, Erradicação e Recuperação
- **Contenção de Curto Prazo:** Isolamento de rede, bloqueio de contas comprometidas e revogação de tokens.
- **Erradicação:** Remoção de artefatos maliciosos, fechamento de vulnerabilidades exploradas e rotação de credenciais.
- **Recuperação:** Restauração a partir de backups íntegros, monitoramento intensivo pós-retorno e validação funcional.

### Fase 4: Atividade Pós-Incidente (*Post-Mortem*)
- Reunião de lições aprendidas em até **5 dias úteis** após o encerramento técnico.
- Emissão do Relatório *Post-Mortem* com análise de causa raiz (RCA) e plano de ação preventivo.
