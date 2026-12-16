# GODS_LAWS.md: Orçamento Pessoal

> The leader's orders for this project. Each law has a trigger, checked at the moment of action.

## Usage protocol

1. Before acting, check the Trigger index in this project's `.claude/CLAUDE.md`; if a trigger matches, read the whole law before the first command.
2. Follow the Usage protocol in `~/.claude/GODS_LAWS.md`. Where this file is silent, the global law applies; `L-NN` without a prefix is a global law and `OP-NN` is a law of this project.

---

## OP-01

**Data:** regra permanente.

Decide by the project's priority order: **Financial precision > Robustness > Security > UX**.

## OP-02

**Data:** regra permanente.

**Do not create C++ code without asking the user first.**

## OP-03

**Data:** regra permanente.

Follow SOLID. Single responsibility (SRP) is the one in global L-34. Beyond it:

- **OCP:** keep the app extensible to new modules without modifying the existing ones.
- **LSP:** make each implementation work in place of its interface without breaking behavior.
- **ISP:** keep the interfaces small and specific (ICryptoService, ISecretStore, IRepository).
- **DIP:** depend on abstractions, not on concrete implementations.

## OP-04

**Data:** regra permanente.

- Always store monetary values in **cents (qint64)**, never in float/double.
- Store interest as an integer: `% × 10000` (for example, 1,5% = 15000).
- Use `QDate` internally and `dd/MM/yyyy` in the UI.
- Format with `centavosParaTexto()` → "R$ 0,00" (the symbol varies by currency).
- Use the IDs like this: 0 = not persisted, -1 = TOTAL row in the tables.

## OP-05

**Data:** regra permanente.

- Write every SQL query with `bindValue`, without string concatenation.
- Turn on `PRAGMA foreign_keys = ON`, with `ON DELETE CASCADE/SET NULL` on the FKs.
- Use `PRAGMA journal_mode = MEMORY`, with no journal files on disk.

## OP-06

**Data:** regra permanente.

Keep the login and the session like this:

- `#ifdef QT_DEBUG`: username only, no password, last username saved via QSettings.
- Release: username + password + checklist (≥8 chars, uppercase letter, digit).
- AES key stored via libsecret (KWallet/GNOME Keyring).

## OP-07

**Data:** regra permanente.

Use **ONLY** free, open-source tools available via dnf/apt/pacman. Do not suggest PVS-Studio, Coverity, paid SonarCloud, Squish or any tool with a login or a paid key. When recommending tools, always give the equivalents for the 3 distros (dnf/apt/pacman).

## OP-08

**Data:** regra permanente.

Before any release, cover this checklist inside the single gate of L-35 (the repo's CI), and run in isolation, per L-50, whatever opens a window:

1. Static analysis: `clang-tidy`, `cppcheck`
2. Sanitizers: ASan, UBSan + `valgrind`
3. Security/CVE/hardening: `checksec`, `grype` or `trivy`
4. Functional QA: `ctest`
5. UX/UI: GammaRay, manual review

For each item, give the exact command and the reason why it is critical.

## OP-09

**Data:** regra permanente.

Always write commits in Portuguese.
