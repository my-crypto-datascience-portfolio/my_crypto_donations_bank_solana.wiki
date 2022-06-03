## Процесс награждения ТОП-10

Процесс награждения ТОП-10 донатеров запускает CREATOR в ручном режиме. 

---

### Механизм нахождения ТОП-10 донатеров

**getProgramAccounts** - is a versatile RPC method that returns all accounts owned by a program

  const programAccounts = await connection.**getProgramAccounts**(programId, {
    **filters**: [],
  });

---