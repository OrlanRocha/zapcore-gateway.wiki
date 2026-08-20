# Operacao

## Servicos

```bash
systemctl status nginx
systemctl status php8.4-fpm
systemctl status zapcore-worker
```

## Logs

```bash
journalctl -u zapcore-worker -f
tail -f /var/log/nginx/error.log
```

## Atualizacao

```bash
git pull origin main
cd worker-baileys && npm install && npm run build
systemctl reload php8.4-fpm
systemctl restart zapcore-worker
```

Antes de atualizar em producao, faça backup do banco e valide as migracoes SQL.
