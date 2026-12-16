# CLAUDE.md: Orçamento Pessoal

## Project overview

Personal finance app in C++20/Qt6, built in incremental modules.
**Module 1:** credit card installment tracking.
**Module 2 (current):** the Entradas tab, with income entries by source of income.

**GitHub repository:** git@github.com:petrinhu/orcamento-pessoal.git

## Role and context

Senior C++20/Qt6 engineer, focused on Linux (Fedora/KDE Plasma as primary,
Debian and Arch as secondary distribution targets).

## Docs

- [`docs/claude/stack_e_dependencias.md`](../docs/claude/stack_e_dependencias.md): stack (C++20, Qt6, SQLite, libsodium, libsecret, CMake, Inter font, Forest Neutral theme) and the commands that install the dependencies on Fedora, Debian/Ubuntu and Arch.
- [`docs/claude/estrutura.md`](../docs/claude/estrutura.md): tree of `src/`, `resources/` and `data/`.
- [`docs/claude/paleta.md`](../docs/claude/paleta.md): KDE Breeze color palette, light and dark.

## Project laws

Read [`GODS_LAWS.md`](../GODS_LAWS.md), at the repo root, before acting. `L-NN` without a prefix is a global law.

| Law | Trigger: fires when you are about to... |
|---|---|
| [OP-01](../GODS_LAWS.md#op-01) | choose between precision, robustness, security and UX |
| [OP-02](../GODS_LAWS.md#op-02) | create C++ code |
| [OP-03](../GODS_LAWS.md#op-03) | create a class, interface or module |
| [OP-04](../GODS_LAWS.md#op-04) | touch a monetary value, interest, a date, currency formatting or an ID |
| [OP-05](../GODS_LAWS.md#op-05) | write SQL or change the database configuration |
| [OP-06](../GODS_LAWS.md#op-06) | touch login, password, session or key |
| [OP-07](../GODS_LAWS.md#op-07) | suggest or install a tool |
| [OP-08](../GODS_LAWS.md#op-08) | prepare a release or distribution |
| [OP-09](../GODS_LAWS.md#op-09) | write a commit message |
