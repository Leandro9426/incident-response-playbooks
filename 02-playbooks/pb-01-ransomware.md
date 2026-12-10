# 🦠 Playbook PB-01: Resposta a Incidente de Ransomware

- **Severidade Padrão:** P1 (Crítico)
- **Responsáveis Principais:** Incident Commander, Analista CSIRT / Infraestrutura, DPO e Jurídico
- **Referência:** NIST SP 800-61 Rev. 2, ISO/IEC 27035 e LGPD (Lei nº 13.709/2018)

---

## 1. Sinais de Detecção e Triagem Inicial
- Múltiplos ficheiros renomeados com extensões desconhecidas ou notas de resgate (`README`, `.txt`, `.hta`) em *endpoints* ou partilhas de rede.
- Alertas de EDR/AV sobre execução de *scripts* suspeitos, desativação de defesas, eliminação de *shadow copies* ou tentativas de movimento lateral.
- Indisponibilidade súbita de servidores, bases de dados ou aplicações críticas.

---

## 2. Contenção Imediata (Curto Prazo)
1. **Isolar na rede:** Colocar as estações e servidores afetados em quarentena/VLAN isolada ou desligar interfaces de rede sem desligar abruptamente máquinas críticas se for necessário preservar memória volátil (quando autorizado pelo CSIRT).
2. **Bloquear propagação lateral:** Desativar contas de serviço ou administrativas suspeitas, revogar sessões ativas e restringir SMB/RDP/WinRM entre segmentos de rede.
3. **Proteger backups e infraestrutura:** Verificar a integridade e a imutabilidade dos *backups* e restringir acessos administrativos às consolas de gestão (*cloud*, hipervisores e *identity provider*).
4. **Comunicação *out-of-band*:** Utilizar canais alternativos seguros (fora de sistemas comprometidos) para coordenar o CSIRT e o Comitê de Crise.

---

## 3. Erradicação e Recuperação
1. **Identificar vetor inicial e escopo:** Determinar como o atacante entrou (ex.: *phishing*, credencial exposta, vulnerabilidade em serviço exposto) e mapear todos os sistemas afetados.
2. **Limpar e reconstruir:** Remover persistências, tarefas agendadas, *web shells* e contas criadas indevidamente; sempre que possível, restaurar ou reconstruir sistemas a partir de imagens e *backups* limpos e validados.
3. **Rotação de credenciais:** Alterar palavras-passe de contas privilegiadas, chaves de API, *tokens* e certificados após a contenção.
4. **Validação antes do retorno:** Confirmar integridade de dados, testes funcionais e monitorização reforçada antes de devolver os serviços à produção.

---

## 4. Governança, Privacidade (LGPD) e Pós-Incidente
- Acionar o **DPO** e o **Jurídico** caso haja indícios de acesso, leitura ou exfiltração de dados pessoais, para avaliação de risco relevante aos titulares e obrigações perante a **ANPD**.
- Registar toda a linha do tempo em `03-templates-operacionais/registro-incidente-timeline.md` e conduzir o *post-mortem* em `03-templates-operacionais/relatorio-post-mortem.md`.
