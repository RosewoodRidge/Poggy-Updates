--[[===========================================================================
    poggy_banking · translations.lua
    ---------------------------------------------------------------------------
    Every player-facing string. %s markers are filled in order.
===========================================================================]]--

PB = PB or {}
PB.Locale = {

    -- Prompts
    open_bank            = "Open Bank",
    bank_closed          = "Bank Closed",

    -- Accounts
    account_opened       = "An account has been opened for you at %s.",
    deposited            = "Deposited %s at %s.",
    withdrew             = "Withdrew %s from %s.",
    withdrew_levy        = "Withdrew %s from %s. Levy: %s.",
    not_enough_cash      = "You do not have that much on you.",
    not_enough_balance   = "There is not that much in your account at this branch.",
    invalid_amount       = "That is not a valid amount.",
    minimum_amount       = "The minimum is %s.",
    no_account_here      = "You have no account at this branch.",
    transaction_failed   = "The clerk could not complete that.",

    -- Job accounts
    job_deposited        = "Deposited %s into %s.",
    job_withdrew         = "Withdrew %s from %s.",
    job_not_allowed      = "Your rank may not do that with this account.",
    job_not_enough       = "There is not that much in the account.",
    treasury_moved_in    = "Moved %s from the treasury to %s.",
    treasury_moved_out   = "Moved %s from %s to the treasury.",
    treasury_own_job     = "You hold that job yourself, so an admin has to do this.",
    treasury_limit       = "You may move %s more out of the treasury today.",
    treasury_off         = "The treasury is switched off on this server.",
    job_saved            = "The account %s is set up.",
    job_removed          = "The account is closed. Its money is still there: send it back to the treasury, or open the account again.",
    job_moved            = "The account %s now belongs to the job %s. Its money and entries went with it.",
    job_taken            = "The job %s already has an account, or money in the bank. Pick another job, or send that money back to the treasury first.",
    job_bad_name         ="Give the job's name as your server has it: letters, numbers, _ and - only.",
    job_limit            = "You may take out %s more today. Your limit is %s a day.",

    -- Transfers and wires
    transferred          = "Transferred %s to %s. Fee: %s.",
    received_transfer    = "%s transferred %s to your account at %s.",
    wire_sent            = "Wire of %s sent to %s. It arrives in about %s. Fee: %s.",
    wire_arrived         = "A wire of %s has arrived at %s.",
    wire_cancelled       = "The wire was recalled; %s returned to %s.",
    wire_not_pending     = "That wire has already arrived.",
    recipient_not_found  = "No account holder by that name.",
    recipient_no_account = "%s has no account at %s.",
    cannot_pay_self      = "You cannot transfer to yourself here; use a wire.",
    wires_disabled       = "Wires are not available.",
    same_branch_wire     = "Both accounts are at the same branch; use a transfer.",

    -- Safe box
    safebox_opened       = "Safe deposit box opened.",
    safebox_none         = "This branch has no safe deposit boxes.",
    safebox_upgraded     = "Bought %s slot(s) for %s. Your box now holds %s.",
    safebox_max          = "Your box is at its largest (%s slots).",

    -- Loans
    loan_issued          = "A loan of %s is in your account at %s: %s payments, the first of %s.",
    loan_issued_banker   = "Loan of %s issued to %s.",
    loan_payment_taken   = "Loan payment of %s taken from your account at %s.",
    loan_payment_missed  = "A loan payment of %s could not be taken from %s. You have %s day(s) to pay at a bank or what you put up will be taken.",
    loan_defaulted       = "Your loan at %s has defaulted. What you put up against it can now be taken.",
    credit_up            = "Your standing with the bank rose to %s (+%s).",
    credit_down          = "Your standing with the bank fell to %s (-%s).",
    credit_too_soon      = "Loan cleared. It was paid off inside %s days, so it does not count toward your standing.",
    loan_paid            = "Your loan at %s is paid in full. Anything you put up is yours again.",
    loan_repaid          = "Paid %s on your loan.",
    loan_written_off     = "The bank has written off your loan at %s.",
    loan_too_large       = "The largest loan the bank will make is %s.",
    loan_too_many        = "That character already holds the most loans allowed.",
    loan_bad_rate        = "The rate must be between %s%% and %s%%.",
    loan_not_found       = "No such loan.",
    loan_no_funds        = "The bank cannot fund that loan at present.",
    loan_over_collateral = "What you have put up covers a loan of %s at most.",
    loan_no_gain         = "You would borrow %s and the bank would lock %s of your own money, so you would gain nothing. Put up something you own instead.",
    commission_paid      = "Commission of %s paid to your account.",
    no_permission        = "You are not permitted to do that.",

    -- Collateral
    collateral_gone      = "Something you chose is not yours to put up any more.",
    collateral_pledged   = "Something you chose is already put up against another loan.",
    collateral_no_value  = "The bank has no price for something you chose.",
    collateral_none      = "Nothing was put up against that loan.",
    collateral_taken     = "The bank has taken what you put up against your loan: %s.",
    collateral_seized_staff = "Taken: %s.",
    collateral_type_in_use  = "Things are still put up or held under that type, so it was switched off instead of removed.",
    collateral_type_kept   = "Switched off. The bank made this type for Poggy Markets; if it were removed it would only be made again.",
    restored             = "%s has been returned to its owner.",
    lien_called          = "What you put up for a loan is no longer yours: %s. The bank has called the loan in. Pay %s or get it back within %s day(s). Until then you cannot take money out.",
    lien_called_login    = "Your loan at %s has been called in: what you put up is no longer yours. Pay %s or get it back within %s day(s).",
    lien_lifted          = "Your loan at %s is back in good order. Your accounts are open again.",
    lien_holder          = "%s is put up against a bank loan owed by %s. If the debt is not settled in %s day(s) the bank will take it from you. You can pay the lien off at any bank to keep it.",
    lien_holder_safe     = "%s is put up against a bank loan owed by %s. The bank has called that loan in (%s day(s) to settle).",
    lien_taken           = "The bank has taken %s. It was put up against a loan by %s, and the loan was not paid.",
    lien_cleared         = "The lien on %s is paid off (%s). It is yours, free of the loan.",
    lien_cleared_borrower = "%s paid %s off your loan to keep %s.",
    buyback_off          = "The bank is not buying shops.",
    buyback_not_yours    = "That shop is not yours to sell.",
    buyback_repo         = "That shop has been repossessed. It cannot be sold.",
    buyback_pledged      = "That shop is put up against a loan. Pay the loan off before selling it.",
    buyback_already      = "The bank is already looking at that shop.",
    buyback_asked        = "The bank will look %s over. Come back in about %s for its offer.",
    buyback_ready        = "The bank has an offer for %s. See it at any counter.",
    buyback_no_offer     = "There is no offer to take. Ask the bank again.",
    buyback_no_funds     = "The bank cannot pay that much just now.",
    buyback_in_use       = "Someone is in the shop's back office. Try again when it is empty.",
    buyback_failed       = "The shop could not be handed over. Nothing was paid.",
    buyback_sold         = "%s is the bank's now. %s is in your account.",
    buyback_declined     = "The bank has put its offer away.",
    buyback_daily_sold   = "%s is the government's now. %s is in your account.",
    buyback_rate_changed = "A new day, a new rate: the government pays %s%% now. Look at the new price first.",
    buyback_no_price     = "The government has no price for that shop.",
    sale_off             = "The government is not buying.",
    sale_gone            = "That is not yours to sell any more.",
    sale_pledged         = "That is put up against a loan. The loan has to be paid off before it can be sold.",
    sale_too_soon        = "The government bought that from you not long ago. It will not buy it again yet.",
    sale_limit           = "The government buys %s thing(s) a day from one person. Come back tomorrow.",
    sale_changed         = "The price is %s now. Look at it again before you sell.",
    sale_no_funds        = "The treasury cannot pay that much just now.",
    sale_done            = "%s is the government's now. %s is in your account.",
    one_at_a_time        = "The clerk is still busy with your last request.",
    accounts_frozen      = "The bank has called in one of your loans. Until it is settled you can pay in, but not take out.",

    -- Admin
    admin_adjusted       = "Adjusted %s's account at %s by %s.",
    admin_notified       = "The bank has adjusted your account at %s by %s. Reason: %s",

    -- The ledger
    treasury_no_funds    = "The ledger does not hold that much.",
    reason_needed        = "A reason is needed.",
}
