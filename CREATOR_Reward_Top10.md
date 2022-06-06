## Процесс награждения ТОП-10

Процесс награждения ТОП-10 донатеров запускает CREATOR в ручном режиме. 

---

### Механизм нахождения ТОП-10 донатеров

Используем существующий **Web3 API:**

**getProgramAccounts** - is a versatile RPC method that returns all accounts owned by a program

  const programAccounts = await connection.**getProgramAccounts**(programId, {
    **filters**: [],
  });

---

Для расчета ТОП-10 - нужно сделать **выборку всех аккаунтов (счетчиков статистики), привязанных к программе банка** и ранжировать.

Будем делать это из WEB-UI.

