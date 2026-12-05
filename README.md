# WordPress + Nginx + MySQL (Docker Compose)

1. Додайте рядок `127.0.0.1 maksym-matseliukh.local` у hosts.
2. Створіть `.env` за зразком `.env.example`.
3. Згенеруйте SSL-сертифікат у `nginx-conf` (openssl).
4. Запустіть: `docker compose up -d`
5. Відкрийте https://maksym-matseliukh.local
