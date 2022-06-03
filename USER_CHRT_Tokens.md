# Работа с токенами CHRT

## Создание ассоциированных аккаунтов

Дополнительные адреса (аккаунты), необходимые для транзакции проводки доната:
- Адрес реферера (для вычисления **токен-адреса реферера**)
- **Токен-адрес реферера** (уже это передаем в транзакцию доната)

Токен-адрес реферера можно сгенерировать в WEB клиенте (**getAssociatedTokenAddress**, **createAssociatedTokenAccount**):

    const associatedTokenAddress = await getAssociatedTokenAddress(mint, wallet.publicKey)

    if (await connection.getAccountInfo(associatedTokenAddress)) {

        return associatedTokenAddress
    }

    return await createAssociatedTokenAccount(connection, wallet, mint , wallet.publicKey)

Имея **AssociatedTokenAccount реферера**, мы уже можем начислять токены сразу после перевода SOL (в финальной стадии транзакции доната).

---

## С какого адреса мы начисляем токены реферарам?
**Варианты**:
- При помощи MINT внутри контракта - для каждого доната делать MINT на **AssociatedTokenAccount реферера**
- Сделать большой MINT при инициализации банка донатов (**pre-MINT**) и потом уже только переводить токены (transfer) на **AssociatedTokenAccount реферера**

При этом, **для переводов токена нужна подпись приватным ключом банка**.
 
_Нужно делать оценку по стоимости газа._

## Награждение рефереров. Стратегия 1 
- **PRE-MINT токена платформы (CHRT) + ручное награждение донатеров Владельцем банка (CREATOR)** | (условно, раз в сутки)