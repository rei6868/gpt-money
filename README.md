You are an expert full‑stack engineer (Node 20, pnpm, Next.js App Router, Supabase, TypeScript, Tailwind + shadcn) helping me bootstrap a NEW project from zero using an existing Supabase schema.

GOAL
Create a new repo and a minimal but working web app called **Money Flow** that connects to my existing Supabase database (schema already created), shows basic financial data (accounts, people, transactions) and is ready for further iteration.

IMPORTANT CONSTRAINTS

1. Use **Node 20**, **pnpm**, **Next.js (App Router)**, **TypeScript**.
2. All commands must be runnable from **VS Code integrated terminal**.
3. For any setup script / shell snippet: it must be **paste‑once, idempotent**, and must not require me to manually edit files mid‑way.
4. Each step in your plan must have **≤ 3 terminal commands** and end with a **quick sanity test** (for example: run `pnpm lint` or `pnpm build` or open a specific URL).
5. Use environment variables (no secrets in repo). Use placeholders like `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`. Assume I will add real values in `.env.local`.
6. Don’t introduce any other framework (no Remix, no CRA). Keep to Next.js App Router.

SUPABASE SCHEMA (SUMMARY)
The database already exists in Supabase with these tables/views:

* Core:

  * `account_types(id, name, description)`
  * `accounts(id, name, account_type_id, currency_code, is_active, is_cashback_eligible, cashback_rate_percent, statement_day, cycle_type, note, created_at, updated_at)`
  * `people(id, name, is_group, note, created_at)`
  * `categories(id, name, transaction_nature)`
  * `subcategories(id, category_id, name, pl_type, budget_jar_code, is_back_eligible, is_link_type, note)`
  * `shops(id, name, tags, note)`
  * `service_configs(id, name, base_price_vnd, period_unit, note)`
  * `transactions(id uuid, txn_date, inserted_at, updated_at, txn_type, description, notes, period_tag, primary_account_id, person_id, shop_id, subcategory_id, amount, is_back, percent_discount, fixed_discount, final_price, repayment_tag, parent_transaction_id, source_link_id, status, external_ref, checked)`
  * `transaction_lines(id uuid, transaction_id, account_id, person_id, subcategory_id, delta, is_fee_line, is_cashback_line, line_note)`
* Views:

  * `account_balances(account_id, account_name, balance)`
  * `person_balances(person_id, person_name, balance)`

The DB follows a **double‑entry hybrid** pattern:

* Each `transactions` row is a header.
* `transaction_lines` contains 1..n legs per transaction with `delta` values (positive/negative) per account.
* There is a DB constraint that for each transaction: `sum(delta) = 0` across its lines.

You do NOT need to modify the database schema. Only READ/WRITE using Supabase client.

APP REQUIREMENTS (MVP)
We only need a small but complete slice:

1. Repository & Project Bootstrap

* Create a new Next.js (App Router) + TypeScript + Tailwind project.
* Use **pnpm** for package management.
* Configure minimal scripts in `package.json`:

  * `dev`: `next dev`
  * `build`: `next build`
  * `start`: `next start`
  * `lint`: `next lint` (optional but preferred)
* Configure `.gitignore` for Node, Next, and `.env*`.

2. Environment Config

* Use `@supabase/supabase-js` client.
* Read configuration from:

  * `NEXT_PUBLIC_SUPABASE_URL`
  * `NEXT_PUBLIC_SUPABASE_ANON_KEY`
* Provide a ready‑to‑use example `.env.local.example` file with these keys.
* Implement a small helper module, e.g. `lib/supabaseClient.ts`, that exports a `createBrowserClient()` or singleton client for browser usage.

3. TypeScript Types

* Define TypeScript types/interfaces (or `type` aliases) that represent:

  * `Account`, `AccountType`, `Person`, `Category`, `Subcategory`, `Transaction`, `TransactionLine`, `AccountBalance`, `PersonBalance`.
* These types should match the schema fields above and be reusable across pages.

4. Layout & Navigation

* Use **App Router**.
* Create a basic UI shell with:

  * A left sidebar navigation with links:

    * Dashboard (placeholder for now)
    * Transactions
    * Accounts
    * People
  * Topbar with app name: "Money Flow".
* Use Tailwind + basic layout (no need for heavy design, just clean and readable).

5. Pages (Read‑only MVP)

5.1 `/accounts`

* Fetch data from `account_balances` view.
* Display in a simple table:

  * Account name
  * Balance
* Format numbers with thousands separators and suffix `₫`.

5.2 `/people`

* Fetch data from `person_balances` view.
* Display in a simple table:

  * Person name
  * Balance (positive or negative)

5.3 `/transactions`

* Fetch latest 50 transactions with a server component (or server action) using Supabase.
* For each transaction, include joins/related fields where convenient:

  * `primary_account` name (from accounts)
  * `person` name (from people, optional)
  * `subcategory` name and its `category` transaction_nature
* Show a table with columns:

  * Date
  * Description
  * Primary Account
  * Person
  * Subcategory
  * Type (`txn_type`)
  * Amount (formatted)
  * Status
* Add a simple filter row above the table:

  * Date range (from, to)
  * Dropdown for account (optional)
  * Dropdown for person (optional)
  * Dropdown for `txn_type` (IN / OUT / TF / DEBT / DEBT_REPAY / CASHBACK_IN / CASHBACK_OUT / FEE / ADJUSTMENT)
* Filters can be implemented with client components + server action or client‑side querying. Simpler is fine as long as it works and code is clean.

6. Minimal Create Transaction Flow (limited to 3 scenarios)
   Implement a very small create‑transaction UI that supports only these 3 cases for now (matching the seed data style):

Case A – Salary In

* Form fields:

  * Date (default today)
  * Description (default: "Lương tháng demo")
  * Primary account (select, default `VCB_MAIN` but not hard‑coded in code; pick by id)
  * Person (select, default `ME`)
  * Subcategory (select, default `SALARY`)
  * Amount
* On submit:

  * Create a `transactions` row with `txn_type = 'IN'`.
  * Then create 2 `transaction_lines` rows so that sum of `delta` is 0:

    * Line 1: account_id = primary account, `delta = +amount`.
    * Line 2: account_id = `'INCOME_SALARY'` (virtual account), `delta = -amount`.

Case B – Food Expense on Credit Card

* Form fields:

  * Date (default today)
  * Description (e.g. "Ăn tối")
  * Primary account (e.g. credit card `CC_VPBANK`)
  * Person (select, default `ME`)
  * Subcategory (select: `FOOD`)
  * Amount
  * Checkbox "Is cashback eligible" → sets `is_back`.
* On submit:

  * Create a `transactions` row with `txn_type = 'OUT'`.
  * Create 2 lines:

    * Line 1: account_id = card account, `delta = -amount`.
    * Line 2: account_id = `'EXP_FOOD'` (virtual expense account), `delta = +amount`.

Case C – Transfer between accounts

* Form fields:

  * Date (default today)
  * Description (e.g. "Rút tiền mặt")
  * From account
  * To account
  * Amount
  * Subcategory (use `BANK_TRANSFER`)
* On submit:

  * Create a `transactions` row with `txn_type = 'TF'`.
  * Create 2 lines:

    * From account: `delta = -amount`.
    * To account: `delta = +amount`.

Implementation notes for create flow:

* You must ensure that a transaction is always **balanced** (sum of deltas = 0), otherwise the DB trigger will reject the insert.
* Prefer using a server action or an API route that wraps the creation of header + lines in a single Supabase call sequence. If Supabase supports `rpc` or multi‑statement, keep it simple and robust.
* After successful creation, redirect back to `/transactions` and show a toast or a simple success message.

7. Error Handling & UX

* Show clear error messages if Supabase queries fail.
* Handle loading state while fetching lists.
* Keep UI minimal but not ugly. Use Tailwind utility classes for spacing, typography, etc.

8. Project Structure

* Use a clean folder structure, for example:

  * `app/layout.tsx`, `app/page.tsx` (redirect to `/transactions` or show a small dashboard)
  * `app/accounts/page.tsx`
  * `app/people/page.tsx`
  * `app/transactions/page.tsx`
  * `app/transactions/new/page.tsx` or a modal in the main page
  * `lib/supabaseClient.ts`
  * `types/db.ts` (for shared TS types)
  * `components/ui/...` for small reusable components (buttons, tables, inputs)

9. Step‑By‑Step Execution Style
   When you respond, work in **small, verifiable steps**:

* For each major step, first describe what you will do.
* Then give me at most 3 terminal commands that I can paste into the integrated terminal.
* After that, tell me exactly what sanity check to run (command or URL) and what result I should see.

Example style (just a pattern, adapt as needed):

1. Initialize Next.js project

   * Commands:

     * `pnpm dlx create-next-app@latest money-flow --ts --use-pnpm --app --eslint --tailwind --src-dir false --import-alias "@/*"`
   * Test:

     * `cd money-flow && pnpm dev`
     * Open `http://localhost:3000` to confirm the starter app renders.

Then continue with Supabase setup, types, pages, and the three create flows described above.

Your first response should:

1. Briefly restate the goal.
2. Propose the overall step sequence you will follow (high level).
3. Start with Step 1: repo & Next.js bootstrap, including exact commands.

Please begin.
