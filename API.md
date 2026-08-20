# API

Base URL: `http://localhost:8080`

Todas as rotas publicas exigem:

```http
Authorization: Bearer SUA_API_KEY
Content-Type: application/json
```

## Principais rotas

- `GET /api/instances`
- `POST /api/instances`
- `GET /api/instances/{uuid}/status`
- `POST /api/instances/{uuid}/connect`
- `POST /api/messages/text`
- `POST /api/messages/media`
- `GET /api/messages`
- `GET /api/messages/{id}/media`
- `POST /api/webhooks`
- `GET /api/webhook-logs`

Envio de texto:

```json
{
  "instance_uuid": "UUID_DA_INSTANCIA",
  "chat_type": "user",
  "to": "5511999999999",
  "text": "Mensagem autorizada"
}
```

Consulte `docs/api.md` e a colecao Postman para payloads completos.
