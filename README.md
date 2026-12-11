# SplitExpense

Android app for splitting group expenses — create a group, add members, log who paid for what, and see exactly who owes whom. Everything is stored on-device; no account, no backend, no sync.

## What it does

- **Groups** — create a group with a name and members; groups can be pinned to the top of the list.
- **Expenses** — add an expense with a title, amount, who paid, and which members share it. Each expense is split equally among its participants.
- **Balances** — per-member balance computed from all expenses in the group (paid minus share owed).
- **Settle up** — greedy debtor → creditor settlement plan that minimises the number of payments needed to clear all balances.
- **CSV export** — export a group's expenses or its settlement plan as CSV and share it from the app (FileProvider).

## Stack

- Kotlin, Jetpack Compose (Material 3) + ViewBinding screens
- Room 2.6.1 (KSP) with `Flow`-based DAOs, MVVM with `StateFlow`
- Navigation Compose, Coroutines
- compileSdk / targetSdk 36, minSdk 24, Java 11, Compose BOM 2024.10.00

## Run it

1. Open the project in Android Studio (Ladybug or newer — AGP 8.x, Kotlin 2.x via the version catalog).
2. Run on an emulator or device (API 24+). No API keys or backend setup needed.

## Data model

`Group` → `Member` → `Expense` + `ExpenseParticipant` (who shares each expense), all in a local Room database (`AppDatabase`). Balances are derived, not stored: for each expense, every participant's balance drops by `amount / participants`, and the payer's balance rises by the full amount.

## Status

Practice project, January 2026, v1.0. Works fully offline. Known limits: equal split only (no custom shares or percentages), no cloud sync or backup, no per-expense edit — delete and re-add instead. Not on the CV; kept as a working example of Room + Compose expense tracking.
