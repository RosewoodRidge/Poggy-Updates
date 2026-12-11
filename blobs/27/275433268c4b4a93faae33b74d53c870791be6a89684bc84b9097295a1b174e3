--[[===========================================================================
    poggy_banking · config/treasury.lua
    ---------------------------------------------------------------------------
    The ledger. Only read when Config.Modules.treasury is true.

    One account that every fee and all loan interest lands in, with a line
    for each entry. An admin reads it from the bank menu (the Treasury tab)
    or from /poggy, and may add to it or take from it with a reason.

    Other Poggy scripts (Markets, the Auction House) pay their taxes and fees
    into it by themselves when this is on.
===========================================================================]]--

Config = Config or {}

Config.Treasury = {
    -- Name shown on the admin's Treasury tab.
    label = "Treasury",

    -- true: a loan's principal is paid out of the ledger and comes back into
    -- it as the borrower repays, so the bank can only lend what it holds.
    -- false: principal is created when a loan is issued and deleted as it is
    -- repaid (only the interest reaches the ledger).
    lendFromLedger = false,

    -- Ledger lines are kept this many days (0 = for ever). The balance is
    -- never affected by old lines being cleared.
    keepDays = 180,
}

-- Which kinds of money are collected at all. A kind set false is deleted,
-- as it would be with the ledger off.
Config.Treasury.Collect = {
    sales_tax       = true,
    listing_fee     = true,
    shop_tax        = true,
    shipping_fee    = true,
    withdrawal_levy = true,
    transfer_fee    = true,
    wire_fee        = true,
    loan_interest   = true,
    fine            = true,
}
