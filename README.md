# BankBond
# 🏦 BankBond

A lightweight, real-time shared fund tracker for groups splitting or pooling money together, families, roommates, trip groups, or small clubs. Every member gets their own running balance, backed by live sync so everyone sees the same numbers instantly.

## Features

- **Account-based access** — sign up with an account name + password (e.g. one account per household or group), then log in to view and manage shared funds.
- **Multiple people, one pool** — add any number of members to an account, each with their own transaction history and balance.
- **Deposits & withdrawals** — log money in or out per person, with an optional note and an automatic timestamp.
- **Balance protection** — withdrawals are blocked if they'd exceed a person's current balance.
- **Live grand total** — see the combined total across all members update instantly at the top of the app.
- **Real-time sync** — powered by Firebase Realtime Database, so changes from any device/session appear immediately without a refresh.
- **Clean, dark UI** — a custom "ledger" aesthetic built with DM Sans / DM Serif Display, no framework dependencies.

## Tech Stack

- **Frontend:** Vanilla HTML, CSS, and JavaScript (no build step, no framework)
- **Backend:** [Firebase Realtime Database](https://firebase.google.com/docs/database) (via the `firebase-compat` SDK, v10.12.2)
- **Fonts:** Google Fonts — DM Sans & DM Serif Display

## Project Structure

This is a single-file app:

```
index.html   → all markup, styles, and logic
```

Data is modeled as:

```
accounts/
  <account_key>/
    displayName: string
    password: string
    people: [
      {
        name: string,
        transactions: [
          { type: "deposit" | "withdraw", amount: number, desc: string, date: string }
        ]
      }
    ]
```

## Setup

1. Create a [Firebase](https://console.firebase.google.com/) project and enable **Realtime Database**.
2. Copy your Firebase web config into the `firebase.initializeApp({...})` call near the bottom of `index.html`.
3. Set your database security rules to restrict read/write access as appropriate for your use case (see note below).
4. Open `index.html` in a browser — no build tools or server required.

## Getting Started

1. **Sign up** with an account name (this becomes your shared workspace) and a password.
2. **Log in** to enter the account.
3. **Add people** to the group using the "Add a person" field.
4. For each person, log a **deposit (+ Add)** or **withdrawal (− Use)**, with an optional note.
5. Watch the grand total and individual balances update in real time.

## ⚠️ Security Note

This project is built for simplicity and demos, not production-grade security:

- Passwords are stored and compared as **plain text** in the database — do not reuse sensitive passwords.
- The Firebase config (including API key) is exposed client-side, which is normal for Firebase web apps, but your **database security rules** are what actually protect the data — make sure they're locked down before deploying publicly.

## License

Mit
