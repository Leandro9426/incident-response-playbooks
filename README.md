# 🛡️ Incident Response Plan & Operational Playbooks

Framework prático de **Gestão e Resposta a Incidentes de Segurança da Informação e Privacidade**, estruturado com base no **NIST SP 800-61 Rev. 2**, **ISO/IEC 27035** e nos requisitos de comunicação de incidentes da **LGPD (Lei nº 13.709/2018)** e **Resolução CD/ANPD nº 15/2024**.

---

## 🎯 Objetivo do Projeto
Demonstrar a integração entre **resposta técnica operacional** e **governança/conformidade (GRC)** durante crises cibernéticas, garantindo:
- Triagem rápida e classificação objetiva de severidade (P1 a P4);
- Ações padronizadas de contenção, erradicação e recuperação;
- Rastreabilidade completa de evidências e linha do tempo (*chain of custody*);
- Governança de comunicação interna, executiva e regulatória (ANPD / titulares).

---

## 📂 Estrutura do Repositório

| Diretório | Conteúdo | Foco |
| :--- | :--- | :--- |
| `01-governanca/` | Plano de Resposta a Incidentes (IRP) e Matriz de Severidade & Escalonamento | Papéis (CSIRT, DPO, Jurídico), SLAs e critérios de crise |
| `02-playbooks/` | Playbooks de **Ransomware**, **Vazamento de Dados (LGPD)** e **Comprometimento de Credenciais** | Execução passo a passo (Preparação → Lições Aprendidas) |
| `03-templates-operacionais/` | Registro de Linha do Tempo e Relatório *Post-Mortem* (RCA) | Evidências de auditoria e melhoria contínua |

---

## 🔄 Ciclo de Vida Adotado (NIST SP 800-61)
1. **Preparação:** Definição de papéis, canais de crise fora de banda (*out-of-band*) e ferramentas de monitoramento.
2. **Detecção e Análise:** Triagem de alertas, validação de falsos positivos e classificação de severidade.
3. **Contenção, Erradicação e Recuperação:** Isolamento do escopo afetado, remoção da causa raiz e retorno seguro à operação.
4. **Atividade Pós-Incidente:** Relatório *Post-Mortem*, revisão de controles e avaliação de obrigações regulatórias.
