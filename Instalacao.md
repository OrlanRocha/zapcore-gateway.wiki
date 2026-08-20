# Instalacao

## Docker

1. Copie `backend-php/.env.example` para `backend-php/.env`.
2. Copie `worker-baileys/.env.example` para `worker-baileys/.env`.
3. Troque todas as chaves e secrets de exemplo.
4. Execute `docker compose up -d --build`.
5. Acesse `http://localhost:8080`.

## Manual

Instale PHP 8.2+, Composer, MySQL 8+ e Node.js 20+. Importe `backend-php/database/schema.sql`, configure os ambientes, execute `composer install`, compile o worker com `npm install && npm run build` e inicie PHP-FPM/Nginx e `node dist/index.js`.

Detalhes completos: `docs/installation.md` no repositorio.
