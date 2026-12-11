# Loans and collateral

Players borrow against something they own. The bank takes the payments by
itself, and takes what they put up if they stop paying.

## 1. Say what counts as collateral

Stand at a bank as an admin, open it, and go to the **Collateral** tab.
Cash is there already. Press **Add a type** for anything else:

1. **Where they are kept.** Pick the table from the list the bank found.
   Not there? *Show every table*.
2. **Which column is which.** Check the owner and id the bank guessed. Add
   the name and "what it is" (model, breed) if the table has them. One table
   for horses and wagons together? Use *Only rows where* and make two types.
   Should some not count, such as a dead horse? Open *Leave out when* and add
   a rule: pick a column, a comparison (is, is at least, is a date that has
   passed...) and a value, for example `deaths is at least 5`. Add as many as
   you need; a row is left out when any one of them is true.
3. **What one is worth.** A set amount, a price column, or a price list in
   the script's config (name the script, pick the file, click down to the
   list, pick the price field). Prices can also come from another table,
   alone or beside the config, so one type covers a script that keeps prices
   in two places.
4. **How much to lend.** For example 60 percent of its worth. You can also
   give a range for credit: up to 75 with the best score, as little as 40
   with a poor one.
   Running Poggy Markets? Its shops are already there: the bank makes a
   Shop type by itself. Change the share lent or switch it off like any other.
5. **How the bank takes one.** *Change the owner to the bank* suits almost
   every script.

Press **Test it**. You should see real rows with a worth and a loan value.
Then **Save**.

## 2. Set the terms

`/poggy` → **Banking** → **Wires & loans**.

| Setting | Meaning |
|---|---|
| How interest is charged | On each payment on what is still owed, or once on the whole loan |
| Base rate | The rate a player with the starting credit score gets |
| Credit score | Where it starts and ends, the points for paying on time, paying off, missing and defaulting, and the rate at the best and worst score |
| Largest loan, loans per character | The limits |
| Grace period | Days a missed payment is retried before default |
| When a loan defaults | Staff confirm each seizure, or taken automatically |
| Players apply at the counter | Self-service on or off |
| Cash as collateral | On or off, and the share lent |

## 3. What players do

Bank → **Loans** → **Apply for a loan**. The application opens in its own
window with three steps: pick what to put up (a card for each horse, house
and so on, and cash), set the amount and the payments, then read the
contract, sign it and press the seal. The money is in their account at that
branch.

The Loans tab also shows their **standing with the bank**: a credit score.
Payments taken on their day and loans paid off raise it; a missed payment or
a default lowers it. A better score means a lower rate and more lent against
the same property, inside the range you gave each collateral type. Collateral
must still cover the whole loan.

## 4. When a payment is missed

- The bank retries every few minutes.
- The player's bank screen shows how many days are left and what will be
  taken, with **Pay now**. They are told again each time they log in.
- After the grace period the loan defaults. With *Staff confirm*, it waits
  under **Loans Desk → Open loans** with a **Seize collateral** button. With
  *Taken automatically*, the bank takes it at once.
- Taking the collateral closes the loan.

## 5. When what was put up is traded away

The bank cannot stop another script letting a player trade a horse or sell a
house. So the debt follows the thing (**Collateral → Liens** in the settings):

- Every sweep the bank checks that everything put up is still the
  borrower's. If it is with someone else, or gone, the loan is **called in**.
- The borrower is told, and has *Days to settle* to pay the loan off or get
  the thing back. Until then they can pay in but not take money out.
- Whoever holds the thing now is told too, and sees it on their bank screen.
  They can **pay the lien off** (the smaller of what is owed and what was
  lent against it) and keep it, free of the loan.
- If nobody settles, the loan defaults and the bank takes the thing from
  whoever holds it. Switch *Take it from the new holder* off to leave an
  innocent buyer alone; the debt and the freeze remain.
- A shop from Poggy Markets cannot be handed over at all while it is put up.
- A script of your own can ask first:
  `exports.poggy_banking:IsPledged("horses", horseId)`.

The law can read all of this at any bank: the **Records** tab (the jobs in
**Access → Records**) shows a person's loans, what they put up, and who
holds it now. It changes nothing.

## 6. Giving something back

**Loans Desk → Held by the bank → Return to owner**, or in `/poggy`: open
the loan's row and use **Return to owner** on the item.

## Limits worth knowing

- An encrypted config cannot be read for prices.
- A script that keeps ownership in memory lets the player keep a seized
  thing until they relog or it restarts.
- A thing sold back to a stable or deleted cannot be taken: the loan is
  still called in and defaults, but there is nothing left to seize.
- The owner column must hold the character's id.
