# Arquitetura

```text
Painel/API PHP -> MySQL -> send_queue -> Worker Node.js + Baileys -> WhatsApp Web
```

O PHP concentra autenticacao, usuarios, instancias, API REST, historico, webhooks, auditoria e regras de envio. O worker mantem as conexoes Baileys, QR/PIN, recebimento de eventos e processamento da fila.

## Componentes

- `backend-php`: MVC simples, PDO MySQL, painel e API.
- `worker-baileys`: TypeScript, Baileys, Express e processador da fila.
- `MySQL`: instancias, mensagens, contatos, filas, webhooks e logs.
- `Redis`: opcional para evolucoes de fila e cache.
