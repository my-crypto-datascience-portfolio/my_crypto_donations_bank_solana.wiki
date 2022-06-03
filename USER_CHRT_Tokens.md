# Работа с токенами CHRT

## Создание ассоциированных аккаунтов

Дополнительные адреса (аккаунты) для транзакции проводки доната:
- Адрес реферера
- Токен-адрес реферера 

Токен-адрес реферера можно сгенерировать в WEB клиенте (**getAssociatedTokenAddress**, **createAssociatedTokenAccount**):

    const associatedTokenAddress = await getAssociatedTokenAddress(mint, wallet.publicKey)

    if (await connection.getAccountInfo(associatedTokenAddress)) {

        return associatedTokenAddress
    }

    return await createAssociatedTokenAccount(connection, wallet, mint , wallet.publicKey)

Имея эти адреса, мы можем начислять токены сразу после перевода SOL (в финальной стадии транзакции доната).

---

## С какого адреса мы начисляем токены реферарам?