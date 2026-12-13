# The treasury and job accounts

A job account is one account for a job, such as a newspaper, a saloon or the sheriff's office. The treasury is the server's own account, where fees, taxes and loan interest arrive. Both are run from one place: the **Treasury** tab at any bank counter.

## Who sees what

- **Members of a job** get a **Job Accounts** tab: their job's balance, what they may still take out today, **Deposit cash** and **Withdraw cash**, and the latest entries with who moved the money.
- **Admins and the treasurer job** get the **Treasury** tab. To let a job run the treasury, add it under `/poggy` → **Banking** → **Access & permissions** → **Treasurer**. Empty means admins only.

## The Treasury tab

Across the top: how much is in the treasury, how much is in job accounts, and the two together.

On the left, **Where the money is**: the treasury, then every job account, each with its balance and its share of the money. Click one to work with it.

**A job account picked:**

- **Move money**: choose the direction (treasury → account, or account → treasury), an amount and a reason, then **Move**. The money comes out of the treasury, never out of your pocket. The line under the button shows what each will hold afterwards.
- **Rules**: the job code, the account's name, the lowest rank that sees it and pays in, the lowest rank that takes money out, and the daily limit for each member (0 means none). With a limit, you choose whether everyone has it or senior ranks have none.
- **Latest entries**, with who moved the money.

**The treasury picked:** what came in and went out over the last 7 days, by kind, and the latest entries. Admins also have **Correct the balance**, which adds or removes money with a reason.

**+ Open a new job account**: give the job code (the job's name in your server's files, such as `newspaper`), a name, and the rules.

## What a treasurer cannot do

- Correct the treasury's balance. That makes money from nothing, so it is for admins.
- Move money for, or change the rules of, a job they hold themselves. An admin has to.
- Move more out of the treasury in 24 hours than **Treasurer's daily limit** (`/poggy` → Banking → Accounts & boxes; 0 means no limit).

## Giving an account to another job

Change the **Job code** under **Rules** and save. The balance and every entry move to the new job in one step, and members of the old job no longer see it. A job that already has an account, or still has money in the bank, cannot take another: close that one and send its money back to the treasury first. A treasurer cannot give an account to, or take one from, a job they hold.

## Closing an account

**Close the account** keeps its money. It stays in the list, marked closed, until you send the money back to the treasury or open the account again.

## Accounts in the settings

Accounts can also be listed under `/poggy` → **Banking** → **Accounts & boxes** → **Job accounts**. One opened on the Treasury tab is used over a settings row for the same job.

## Money from other scripts

Poggy Screens pays a job's advertising rent into its account by itself. Other scripts can use the exports in the README (`JobCredit`, `JobDebit`, `JobAccount`).

## Good to know

- With the ledger switched off (General → Modules) there is no treasury, so money cannot be moved into job accounts; the rest still works.
- Job accounts cannot be wired, borrowed against or frozen by a loan.
- A member's withdrawal pays the withdrawal levy, if you charge one. Moving money between the treasury and an account does not.
