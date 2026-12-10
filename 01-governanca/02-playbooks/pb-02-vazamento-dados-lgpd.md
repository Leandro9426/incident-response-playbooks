# 🔐 Playbook PB-02: Vazamento ou Exposição Indevida de Dados Pessoais (LGPD)

- **Severidade Padrão:** P1 (Crítico) ou P2 (Alto), conforme volume, sensibilidade e impacto aos titulares
- **Responsáveis Principais:** DPO, Incident Commander, Analista CSIRT / Segurança e Jurídico
- **Referência:** LGPD (Lei nº 13.709/2018, art. 48) e Resolução CD/ANPD nº 15/2024

---

## 1. Gatilhos de Ativação
- Exposição pública indevida de *buckets*, bases de dados, APIs sem autenticação ou repositórios com dados pessoais.
- Exfiltração confirmada ou suspeita de dados por atacante interno ou externo.
- Envio acidental de ficheiros ou relatórios com dados pessoais a destinatários não autorizados.

---

## 2. Contenção e Preservação de Evidências
1. **Estancar o fluxo:** Revogar acessos expostos, corrigir permissões, desativar *tokens*/*links* comprometidos ou bloquear IPs/contas de origem.
2. **Preservar registos:** Guardar *logs* de acesso, *hashes* de ficheiros, *timestamps* e evidências de configuração sem alterar o estado original relevante para investigação.
3. **Abrir registo formal:** Iniciar a linha do tempo detalhada do incidente e atribuir o nível de severidade conforme a matriz.

---

## 3. Avaliação de Risco e Fluxo Regulatório (DPO & Jurídico)
1. **Caracterização do incidente:** Identificar categorias de dados (comuns, sensíveis, crianças/adolescentes, financeiros), quantidade estimada de titulares, natureza do evento e se há indícios de uso malicioso.
2. **Análise de risco ou dano relevante:** O **DPO** avalia se o incidente pode acarretar risco ou dano relevante aos titulares.
3. **Comunicação à ANPD e titulares:** Quando aplicável segundo a **Resolução CD/ANPD nº 15/2024**, acompanhar os prazos legais (incluindo o prazo de **3 dias úteis** a partir do conhecimento do incidente, quando preenchidos os requisitos normativos) e alinhar a redação com o Jurídico e a liderança.

---

## 4. Erradicação, Mitigação e Pós-Incidente
- Corrigir a falha de controlo que permitiu a exposição ou o acesso indevido e aplicar medidas técnicas adicionais (ex.: cifragem, MFA, revisão de permissões, DLP).
- Orientar equipas de atendimento caso haja contacto de titulares e registar lições aprendidas no relatório *post-mortem*.
