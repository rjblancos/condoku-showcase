# Condoku · Condominium management

> Dues, collections, real double-entry accounting, QR-code gate access and
> technical support, in a single phone-first system. For Spanish-speaking
> Latin America, starting with Venezuela, and ready to adapt to other
> countries without issue.

**Status:** live, with a public demo for 8 roles ·
**Proprietary system** by Kusarive Solutions LLC ·
[Versión en español](README.md) ·
[Presentation page](https://rjblancos.github.io/condoku-showcase/) ·
**[Try the live demo](https://demo.condoku.com)** ·
**[Download the PDF presentation](presentacion/Condoku-presentacion.pdf)** (in Spanish)

---

![Administrator dashboard](capturas/admin-panel.jpg)

*The administrator sees at a glance what was collected this month, overdue
balances, open tickets and who is on site right now. Sample condominium from
the public demo, with made-up data; the interface is in Spanish.*

## What it solves

Running a condominium today is a puzzle: spreadsheets only their author
understands, payment proofs lost in a chat, an exchange rate that changes every
day and nobody records, and a paper gate log nobody can check from home. The
result is owners who don't know what they owe and a board that doesn't trust
books only the administrator can review.

Condoku brings collections, accounting, communication and gate access together
in one platform: every action is recorded, every figure can be audited, and
everyone sees exactly what concerns them.

## What it does

- **Collections with payment proof.** Owners upload their proof and the
  administrator approves it in one click. The payment is applied to the
  oldest receipts with a balance, the balance updates instantly, and there is
  a notification at every step.
- **Real double-entry accounting.** Journal, ledger and trial balance, with an
  entry behind every payment, expense and receipt. A posted entry is corrected
  with a reversing entry, never by editing the original. Expenses are recorded
  as drafts and approved before they affect anyone's dues.
- **Suppliers in plain sight.** Each supplier with its contact, payment
  details and approved total; they are also created on their own when an
  expense is recorded with a new name.
- **Dollars and bolívars on every receipt.** The day's rate is stored with
  every transaction, so a receipt from months ago stays exact without
  recalculation. The same mechanism adapts to each country's currency.
- **QR-code gate access.** Owners create the pass from their phone and the gate
  validates it by scanning the code or with a short backup code. Entry, exit
  and the visitor's photo are recorded; if someone arrives without a pass, the
  resident approves or rejects the visit.
- **Tickets and logbook with follow-through.** Requests with category,
  priority, status and photo or PDF evidence, which residents follow to
  resolution and can reopen; and a shift logbook that alerts on high severity
  and requires a reason to close.
- **Documents and notices with tiered visibility.** Bylaws, minutes,
  statements and notices, each visible only to management, the board, owners
  or all residents. A new notice alerts whoever can see it.
- **Towers, units and residents always up to date.** Apartments, shops and
  parking spaces per tower, with shares proportional to area; people, vehicles
  and pets per unit, all searchable. During a lease, the tenant sees the
  statement and pays.
- **One portfolio, one account.** A management company with several
  condominiums onboards its team from one place and switches between them
  without logging out. Roles that handle money require a one-time second code.
- **Support with time commitments.** Four severity levels, from a one-hour
  first response for the most urgent, with the clock paused while waiting on
  the customer.

## Screenshots

| Aging report | Tickets |
|---|---|
| ![Aging](capturas/admin-morosidad.jpg) | ![Tickets](capturas/admin-tickets.jpg) |

| Unit record | Journal entries |
|---|---|
| ![Unit record](capturas/admin-ficha-unidad.jpg) | ![Entries](capturas/contador-asientos.jpg) |

| Trial balance | Owner statement |
|---|---|
| ![Trial balance](capturas/contador-balance.jpg) | ![Statement](capturas/propietario-estado-cuenta.jpg) |

| Access log | Board documents |
|---|---|
| ![Access log](capturas/vigilante-bitacora.jpg) | ![Documents](capturas/junta-documentos.jpg) |

| Notices | Shift logbook |
|---|---|
| ![Notices](capturas/junta-comunicados.jpg) | ![Logbook](capturas/admin-novedades.jpg) |

| Management company portfolio | Condominium users |
|---|---|
| ![Portfolio](capturas/administradora-contexto.jpg) | ![Users](capturas/admin-usuarios.jpg) |

| Suppliers | New journal entry, with account search |
|---|---|
| ![Suppliers](capturas/contador-proveedores.jpg) | ![New entry](capturas/contador-asiento-nuevo.jpg) |

**On the phone:**

<p>
<img src="capturas/movil/propietario-estado-cuenta.jpg" alt="Owner statement" width="190">
<img src="capturas/movil/propietario-pase-qr.jpg" alt="Visitor pass with QR code" width="190">
<img src="capturas/movil/propietario-ticket.jpg" alt="Resolved ticket" width="190">
<img src="capturas/movil/vigilante-porteria.jpg" alt="Gate on the guard's phone" width="190">
</p>

Screenshots from the public demo, with a sample condominium and made-up data.
The interface is in Spanish.

## Roles

Every role can be tried in the public demo in one click, no password: each
visitor gets their own complete condominium and can switch roles.

| Role | What it does | Demo |
|---|---|---|
| Administrator | Condominium, collections, accounting, users and notices. | [Enter](https://demo.condoku.com/demo/administrador) |
| Owner | Their statement, payments, visitor passes and tickets. | [Enter](https://demo.condoku.com/demo/propietario) |
| Security guard | Validates passes, logs visitors and sees who is on site. | [Enter](https://demo.condoku.com/demo/vigilante) |
| Accountant | Journal, ledger, trial balance, payments and expenses. | [Enter](https://demo.condoku.com/demo/contador) |
| Board | Reviews the books, documents and logbook, read-only. | [Enter](https://demo.condoku.com/demo/junta) |
| Tenant | Their unit's statement for the length of the lease. | [Enter](https://demo.condoku.com/demo/inquilino) |
| Front desk | Their shift logbook and the gate. | [Enter](https://demo.condoku.com/demo/conserje) |
| Management company | Several condominiums from a single account. | [Enter](https://demo.condoku.com/demo/administradora) |

The system has 11 roles in total; the public demo shows these 8.

## Technical guarantees

| Area | What the system guarantees |
|---|---|
| **Multi-condominium isolation** | A management company runs several condominiums from one account, but one's data never mixes with another's. |
| **Two-factor access** | Anyone handling money or several condominiums needs a one-time second code on top of their password. |
| **A log nobody can erase** | Every important action lands in an insert-only table: not even an administrator can edit it afterwards. |
| **Books that are never rewritten** | A posted entry is corrected with a reversing entry, never by editing the original. |
| **Granular permissions** | 54 independent permissions, 40 of them adjustable per role: every screen requires its own. |
| **Quality** | 2,597 automated tests verify isolation, permissions and accounting calculations before every change. |

## Built with

| Language | Where |
|---|---|
| **PHP** | Logic: collections, accounting, gate access, permissions and multi-condominium isolation |
| **PHP (templates)** | The screens, designed phone-first |
| **SQL** | Multi-condominium storage |

GitHub's language bar only measures the files in this repository, which is
documentation.

## In numbers

- **14 modules** in one system.
- **11 roles**, each with its own screens (8 in the public demo).
- **54 granular permissions**.
- **2,597 automated tests**, zero failures.

## Ready to put your condominium's books in order?

Open the public demo right now, or write to us and we'll show you the system
with a condominium set up for your case: how many condominiums you manage and
what weighs on you most today, collections, accounting or gate access.

- Demo: [demo.condoku.com](https://demo.condoku.com)
- Web: [condoku.com](https://condoku.com)
- Email: [info@condoku.com](mailto:info@condoku.com)
- Presentation: [PDF, in Spanish](presentacion/Condoku-presentacion.pdf)

## What's new

- **Dec 7, 2026** · Suppliers as their own accounting module, with payment details and the approved total for each; long lists, such as ledger accounts, are searched by typing, and every journal entry takes as many lines as needed.
- **Dec 5, 2026** · One-click public demo per role, no password: every visitor gets their own complete condominium, with every state of every module.
- **Nov 5, 2026** · Photo or PDF evidence on tickets and logbook entries, visitor photo at the gate, pets per unit and search across units, directory and tickets.
- **Nov 2, 2026** · Live in production.
- **Oct 30, 2026** · Documents and notices with tiered visibility by role.
- **Oct 29, 2026** · Showcase published, with its PDF presentation.

Full log: [CHANGELOG.md](CHANGELOG.md).

© 2026 Kusarive Solutions LLC. See [LICENSE](LICENSE).
