In addition to Odoo standard, following are expected feature for Thai-Government

Technical
===
- Database audit log
- Auditing user - user based on specific role, but readonly to all models
- Queue job for heavy duty task
  - Offline reporting
  - Offline processes
  - Offline importing
- Mass User Management
  - Meta Group (group of groups)
  - Access Right allocation matrix
- Improved Name Search
- Allow using sudo() when running reports (avail in v13)
- Thai Datetime Format (i..e,  31/12/2561, 31 ธันวาคม 2561)
- Ability to suspend system for maintenance (only admin can access)
- Ability to mock user rights without relogin
- Update specific module without update all chained module (i.e., solt_odoo_update)
- Multiple doc search in search field by using comma to separate (i.e., CINV-1001,CINV-1002)

**Low priority**
- Dynamic Tree View, allowing user to select column to display on the fly.

Accounting
===
- Thai Localization (Taxes, WHT, etc.)
- Advance Clearing
- Petty Cash
- Account Document Cancel Reversal
- Link with eTax Invoice
- Bank statement reconcile
- Currency rate sync with Thai Banks (i.e., BOT)

Budgeting
===

### Budget Commitment

When PR/PO/EX is confirmed, budget commitment will occur.

  - PR/PO/EX commitment

Budget Management
* Ability to setup budget lock level, based on, i.e.,
  * Analytic Account (project/costcenter)
  * Combination of Activity (account code) and Analytic
* Budget Commitment for cases
  * PR, PO, EX
  * AV, Clearing
  * SO
* Budget Control Sheet
* Budget Transfer
* Budget Carry Forward

Procurement
===
- Purchase Request/Expense's Approval Workflow Engine (to be customized on procurement rules)
- Link with eGP ???

For NSTDA
===
- Everything by Operating Units (ศูนย์แห่งชาติ)
