<h1 align="center">🏦 Bank System</h1>

<p align="center">
  The same banking system built twice: first as a <b>C++ console app</b>, then as a layered <b>C# ASP.NET Core Web API</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-OOP-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/C%23-ASP.NET%20Core%20Web%20API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET Core">
  <img src="https://img.shields.io/badge/SQL%20Server-Database-CC2927?style=for-the-badge" alt="SQL Server">
</p>

---

## 💡 The idea

A bank employee signs in and works on the accounts of the clients: opens an account, updates it, deposits, withdraws and transfers money between two clients. Every employee sees only the screens they have permission for, and the system keeps a record of every login and every transfer.

I built it first in C++ with text files to practice object-oriented design. Then I moved the same idea to C#, with a real database and a REST API, to see how the same rules fit in a layered application.

## 🔄 How a transfer works

```mermaid
flowchart LR
    A[Employee signs in] --> B{Has the<br/>permission?}
    B -->|no| C[Access denied]
    B -->|yes| D[Choose the two accounts<br/>and the amount]
    D --> E{Enough<br/>balance?}
    E -->|no| F[Rejected]
    E -->|yes| G[Balances updated]
    G --> H[Saved in the<br/>transfer log]
```

## 🖥️ Version 1 – C++ console app

A menu-driven console application written with object-oriented C++.

- 🔑 **Login** with three attempts. On the first run there are no users, so the app asks you to create the first one.
- 🛡️ **Permissions** stored as bit flags: one number holds all the permissions of the user.
- 👥 **Clients**: add, update, delete, find and list.
- 💵 **Transactions**: deposit, withdraw, transfer and total balances.
- 🧾 **Logs**: login history and transfer log with the date and time.
- 💱 **Currency exchange**: list currencies, update rates and convert amounts.
- 🗂️ **Storage**: text files, one line for each record.

Each screen and each entity has its own class, so every class has one job.

## 🌐 Version 2 – C# ASP.NET Core Web API

The same features as a REST API with separate layers.

```mermaid
flowchart LR
    A[BankSystemAPILayer<br/>Controllers] --> B[BusinessAccsesLayer<br/>Rules]
    B --> C[DataAcsessLayer<br/>ADO.NET]
    C --> D[(SQL Server)]
```

| Area | What it covers |
|---|---|
| `api/BankClient` | Clients, deposit, withdraw, transfer, transfer log and total balances |
| `api/users` | Users and their permissions |
| `api/FileRegisterHowLogin` | Login history |

## ▶️ How to run

- **C++ version:** open `OOP-SmallProject.sln` in Visual Studio and press **F5**.
- **C# version:** create the `BANKDATABASE` database in SQL Server, set the connection string in the data layer, then run `BankSystemAPILayer`. Swagger opens at `/swagger`.

---

<p align="center">Built by <a href="https://github.com/MohanadFuad2003">Muhannad Al-Oshaibe</a></p>
