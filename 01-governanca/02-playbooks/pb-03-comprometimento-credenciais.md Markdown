# 🔑 Playbook PB-03: Comprometimento de Credenciais e *Account Takeover*

- **Severidade Padrão:** P1 (Crítico) para contas privilegiadas/admin ou P2 (Alto) para contas corporativas padrão
- **Responsáveis Principais:** Analista CSIRT / IAM, Incident Commander e DPO (se envolver acesso a dados pessoais)
- **Referência:** NIST SP 800-61 Rev. 2 e ISO/IEC 27002

---

## 1. Indicadores de Comprometimento
- Início de sessão a partir de geolocalização, dispositivo ou horário atípico, ou *impossible travel*.
- Alteração de regras de encaminhamento de e-mail, criação de novas chaves de API/MFA ou alterações de privilégios não autorizadas.
- Alertas de *phishing* com entrega de credenciais ou fadiga/aprovação indevida de MFA.

---

## 2. Contenção de Identidade e Sessões
1. **Bloquear a conta:** Suspender ou desativar temporariamente a conta comprometida no *Identity Provider* (IdP) / diretório.
2. **Revogar sessões e *tokens*:** Invalidar *refresh tokens*, sessões ativas e *cookies* de aplicação para impedir que o atacante continue autenticado após a troca de palavra-passe.
3. **Reconfigurar MFA e redefinir credenciais:** Remover métodos MFA adicionados recentemente, exigir MFA resistente a *phishing* quando aplicável e definir nova palavra-passe forte.

---

## 3. Investigação, Erradicação e Recuperação
1. **Auditar atividade da conta:** Verificar *logs* de autenticação, acessos a dados, alterações de configuração, regras de caixa de correio e acessos em *cloud*/*SaaS* durante a janela de comprometimento.
2. **Reverter alterações maliciosas:** Remover regras de reencaminhamento, *webhooks* ou chaves criadas pelo atacante e validar se houve movimentação lateral ou exfiltração.
3. **Restaurar acesso com segurança:** Reativar a conta apenas após validar o *endpoint* do utilizador e confirmar que a causa raiz foi tratada.
4. **Encerramento e melhoria contínua:** Registar a cronologia do evento e documentar melhorias de autenticação, alertas ou sensibilização no *post-mortem*.
