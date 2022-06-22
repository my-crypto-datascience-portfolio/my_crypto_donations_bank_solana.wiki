## 1. Создание токена CHRT в Solana TestNet

Создание аккаунта банка для хранения в нем токена (для вознаграждений USER'ам)

`1.1 Генерация keypair для токена (источник для MINT)`

**solana-keygen grind** --starts-with STM:1

Получили файл: STM.. .json (keypair для токена)

`1.2 Генерация keypair для аккаунта банка (основное хранилище токена)`

**solana-keygen grind** --starts-with SUM:1

Получили файл: SUM.. .json (keypair для банка)