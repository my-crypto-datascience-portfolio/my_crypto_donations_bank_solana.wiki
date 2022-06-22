## 1. Создание токена CHRT в Solana TestNet

Создание аккаунта банка для хранения в нем токена (для вознаграждений USER'ам)

`1.1 Генерация keypair для токена (источник для MINT)`

**solana-keygen grind** --starts-with STM:1

Получили файл: STM.. .json (keypair **для токена**)

`1.2 Генерация keypair для аккаунта банка (основное хранилище токена)`

**solana-keygen grind** --starts-with SUM:1

Получили файл: SUM.. .json (keypair **для банка**)

`1.3 Создание нового токена`

**spl-token create-token** STM.json --**mint-authority** ../token_owner/SUN.json --**fee-payer** ../token_owner/SUN.json -u testnet

- Банк оплачивает создание токена и владеет правом MINT
- **create-token** --decimals N - добавить параметр для указания decimals, отличного от 9 

`1.4 Создание токен-аккаунта для банка`

**spl-token create-account** STM.json --**owner** ../token_owner/SUN.json --**fee-payer** ../token_owner/SUN.json -u testnet

- Получили токен-аккаунт банка: **2HnsGRN...** [случайный адрес] - **тут будем хранить запас токенов для наград** 


`1.5 MINT токена на токен-аккаунт банка`

**spl-token mint** STM.json 1000000 **2HnsGRN...** --**mint-authority** ../token_owner/SUN.json --**fee-payer** ../token_owner/SUN.json -u testnet

- Создали для банка донатов **1 млн. токенов** (для будущих наград)