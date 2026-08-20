# Seguranca e uso responsavel

- Nunca versione `.env`, tokens, senhas ou arquivos de sessao.
- Use `password_hash` para senhas e API tokens com hash no banco.
- Mantenha `INTERNAL_SECRET`, `WORKER_SECRET` e `APP_KEY` fortes e diferentes.
- Restrinja API e painel por HTTPS, firewall e permissao de usuario.
- Envie somente para contatos autorizados/opt-in.
- Respeite opt-out, limites de cadencia e politicas do WhatsApp.
- Monitore falhas, fila, logs e consumo de armazenamento.

O modulo de seguranca de mensageria aplica consentimento, cooldown, deduplicacao, cotas e cancelamento de envios pendentes.
