# MedCare CRM — Claude Project Instructions

## Project Context
- Legacy source: `legacy-project/training/` (MedCare CRM `v5.7.2-legacy`, PHP 5.6, MySQL 5.7 / MariaDB 12).
- Migration target: `migrated/` running **PHP 8.3** with `declare(strict_types=1);` and **PDO**.
- Database: Each trainee uses `traineeXX` with `medcare_legacy_XX` (legacy) and `medcare_php8_XX` (target). Never use `root`.

## Non-Negotiable Security & Compliance Rules
1. **Multi-Tenant Isolation**: Every SQL query on `patients`, `invoices`, `payments`, and `app.log` MUST scope strictly to `tenant_id` with proper parentheses around `OR` conditions.
2. **PCI DSS & PII Protection**: Never include raw card_number, `national_id`, or unredacted PII in prompts, logs, first_name, last_name, email, phone, address or test outputs. Fix any logger calls that dump raw payloads.
3. **Database Access**: Use PDO prepared statements (`PDO::ATTR_EMULATE_PREPARES => false`) and transactions (`beginTransaction` / `commit` / `rollBack`) for multi-table writes.

## TASK 2 Engineering & Review Discipline
- Legacy source: `legacy-project/training/` (MedCare CRM `v5.7.2-legacy`, PHP 5.6, MySQL 5.7 / MariaDB 12).
- Migration target: `migrated/` running **PHP 8.3** with `declare(strict_types=1);` and **PDO**.
- Database: Each trainee uses `traineeXX` with `medcare_legacy_XX` (legacy) and `medcare_php8_XX` (target). Never use `root`.
- Keep PHP 8.3 compatibility fixes separate from structural refactoring commits.
- **Multi-Tenant Isolation**: Every SQL query on `patients`, `invoices`, `payments`, and `app.log` MUST scope strictly to `tenant_id` with proper parentheses around `OR` conditions.
- **PCI DSS & PII Protection**: Never include raw card_number, `national_id`, or unredacted PII in prompts, logs, first_name, last_name, email, phone, address or test outputs. Fix any logger calls that dump raw payloads.
- Cite exact `file:line` references for all findings
- Separate **Confirmed Findings** from **Hypotheses**. 
- Never claim tests passed unless you ran them and observed the output.


### Task 3: End-to-End Request Trace Using Claude Code
Ask Claude to trace a single request **without modifying any code**:

> **Prompt:**
> Read `CLAUDE.md`, `docs/architecture.md`, `public/patients.php`, `includes/auth.php`, `classes/PatientManager.php`, and `config/db.php`.
> Trace `GET /public/patients.php?q=Chua&status=pending` when logged in as `admin_sunrise` (`tenant_id = 1`), step by step from session check to HTML rendering.
> Cite exact `file:line` for every step, list any PHP 8.3 incompatibilities or security/logic bugs you observe along that path, and separate **Confirmed Observations** from **Hypotheses**.

**Verify Manually:** Open each cited file and verify:
- [ ] Did Claude trace authentication (`require_login()`, `current_tenant_id()`) accurately?
- [ ] Did Claude inspect the SQL string constructed in `PatientManager::searchPatients()`?
- [ ] Did Claude spot any PHP 8.3 syntax/comparison issues and any data-isolation issues?