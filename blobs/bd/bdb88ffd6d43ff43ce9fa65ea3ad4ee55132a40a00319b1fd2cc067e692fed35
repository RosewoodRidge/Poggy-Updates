--[[===========================================================================
    poggy_banking · config/loans.lua
    ---------------------------------------------------------------------------
    Loans and collateral. Only read when Config.Modules.loans is true.

    A loan is paid out into the borrower's account at a branch. On every
    payment day the bank takes the payment from that account by itself. A
    payment that cannot be taken is retried through the grace period, with a
    warning on the borrower's bank screen; after that the loan defaults and
    the collateral pledged against it is taken.

    WHAT counts as collateral (houses, horses, wagons, shops...) is not in
    this file. An admin sets it up in game: bank menu -> Collateral.
===========================================================================]]--

Config = Config or {}

Config.Loans = {
    -- Largest loan the bank will make, and how many open loans one character
    -- may hold.
    maxAmount        = 100000.0,
    maxPerCharacter  = 5,

    -- How interest is charged:
    --   "periodic"  on every payment day, baseRatePct of what is still owed
    --               is added to that payment. Pay early and you pay less.
    --   "flat"      applied once: total owed is principal * (1 + rate).
    interest         = "periodic",

    -- The rate, in percent. Loans a player takes out themselves start at
    -- baseRatePct and move with their credit score (see credit below); staff
    -- may offer any rate between the bounds.
    baseRatePct      = 5.0,
    minRatePct       = 1.0,
    maxRatePct       = 25.0,

    -- Payment schedules to pick from, in real days between payments.
    schedules = {
        { key = "weekly",   label = "Weekly",      days = 7  },
        { key = "biweekly", label = "Fortnightly", days = 14 },
        { key = "monthly",  label = "Monthly",     days = 30 },
    },

    -- Number of payments to pick from.
    termOptions      = { 4, 8, 12, 24 },

    -- A payment that cannot be taken is retried every sweep for this many
    -- real days. All that time the borrower's bank screen warns them how many
    -- days are left before the loan defaults and their collateral is taken.
    graceDays        = 3,

    -- How often the server looks for payments that are due (minutes).
    sweepMinutes     = 10,

    -- The staff member who issued a loan earns this share of its interest,
    -- paid into their own account as each payment lands. 0 to switch off.
    commissionPct    = 0.0,

    -- "flat" interest only: true forgives the interest not yet reached when
    -- a borrower repays early. ("periodic" never charges it in the first
    -- place.)
    earlyRepayForgivesInterest = false,

    -- Players apply at the counter themselves. They pledge collateral and
    -- may borrow up to its loan value, approved on the spot.
    selfService = {
        enabled      = true,
        -- Borrowing with nothing pledged, up to this much. 0 = collateral
        -- is always required.
        maxUnsecured = 0.0,
    },

    -- Standing with the bank: a credit score each character earns. Every
    -- payment taken on its day raises it, paying a loan off raises it more,
    -- a missed payment lowers it and a default lowers it a lot. A borrower
    -- sees their score on the bank screen.
    --
    -- The score moves two things for loans taken at the counter:
    --   the rate   baseRatePct at startScore, down to bestRatePct at
    --              maxScore, up to worstRatePct at minScore
    --   the share  of a thing's worth the bank lends: each collateral type
    --              has its own range (bank menu -> Collateral)
    -- Collateral must still cover the whole loan, whatever the score.
    credit = {
        enabled       = true,
        startScore    = 500,
        minScore      = 300,
        maxScore      = 850,

        -- Points for each thing the bank remembers.
        onTimePayment = 10,
        loanPaidOff   = 40,
        missedPayment = -30,
        loanDefaulted = -120,

        -- A loan smaller than this, or paid off sooner than this many real
        -- days, earns nothing: it stops a score being farmed with token loans.
        -- (Set minLoanDays to 0 while testing to see a pay-off count at once.)
        minLoanAmount = 100.0,
        minLoanDays   = 7,

        -- The rate at the best and the worst score, in percent.
        bestRatePct   = 2.0,
        worstRatePct  = 12.0,
    },

    -- Staff (Config.Jobs.banker, and admins) issue loans by hand from the
    -- Loans Desk tab, with or without collateral, at any allowed rate.
    staff = {
        enabled = true,
    },
}

-- ---------------------------------------------------------------------------
--  Collateral
--  The collateral types themselves are made in game (bank menu ->
--  Collateral, admins only) and kept in the database. These are the rules
--  that apply to all of them.
-- ---------------------------------------------------------------------------

Config.Collateral = {
    -- What happens to pledged collateral when a loan defaults:
    --   "confirm"  it waits in the Loans Desk list until staff press Seize
    --   "auto"     the bank takes it by itself the moment the loan defaults
    onDefault  = "confirm",

    -- Cash as collateral. The amount leaves the borrower's account at that
    -- branch and is held by the bank: they can see it but not spend it. It
    -- comes back when the loan is paid. On default the bank keeps what is
    -- still owed and returns the rest. percent is how much of the held cash
    -- may be borrowed against (100 = hold $10,000, borrow up to $10,000).
    cash = {
        enabled = true,
        percent = 100,
    },

    -- Banker grade needed to seize or return collateral by hand. Admins
    -- always may.
    minGrade   = 2,

    -- Liens. The bank cannot stop another script trading a horse or selling
    -- a house, so the debt follows the thing. Every sweep the bank checks
    -- that what was put up is still the borrower's. When it is not:
    --   * the loan is called in: the borrower has graceDays to pay it off or
    --     get the thing back, or the loan defaults;
    --   * freeze: until then the borrower can pay in but not withdraw,
    --     transfer, wire or borrow;
    --   * takeFromHolder: on default the bank takes the thing from whoever
    --     holds it now. false = the bank takes nothing it cannot find with
    --     the borrower (debt, freeze and the hit to their standing only);
    --   * holderCanPay: the new holder may pay the lien off at any bank (the
    --     smaller of what is owed and what was lent against that thing) and
    --     keep it, free of the loan.
    -- Something sold back to a stable or deleted is treated the same way,
    -- except there is nothing left to take.
    lien = {
        enabled        = true,
        graceDays      = 3,
        freeze         = true,
        takeFromHolder = true,
        holderCanPay   = true,
    },

    -- Poggy Markets: when it is running, its player shops become collateral
    -- by themselves. The bank makes a "Shop" type once (worth the shop's
    -- price, lending connectMarketsPercent of it) and repossesses through
    -- Poggy Markets itself. Change or switch the type off in the Collateral
    -- tab; false here stops the bank making it at all.
    connectMarkets        = true,
    connectMarketsPercent = 60,

    -- How long a price list read from another script's config is kept before
    -- it is read again (minutes).
    priceCacheMinutes = 10,
}

-- ---------------------------------------------------------------------------
--  Buying shops back (needs Poggy Markets 1.9.0 or newer)
--  OFF until you switch it on. On, the owner of a Poggy Markets shop can ask
--  the bank, at any counter, to buy it. The bank takes waitHours to answer,
--  and its offer stays open for offerDays. Accepting puts the money in the
--  owner's account. A storefront goes back on sale with the stock on its
--  shelves still in it; the sold items in its back room, its staff and its
--  ledger are cleared. With the ledger on, the money comes out of it.
--
--  The offer is:
--    * what the owner paid for the shop (or its price in Poggy Markets when
--      nothing was recorded), less earlyCutPercent;
--    * plus weeksOfSales weeks of its average sales, once it has been owned
--      for minDays and sold on at least minSaleDays separate days of the
--      last windowDays. What the owner and the staff buy never counts, no
--      one customer counts for more than customerSharePercent of the trade,
--      and this part is never more than capPercent of what was paid;
--    * plus stockPercent of what stores pay for the stock left in it (items
--      no store in Poggy Markets trades are worth nothing to the bank);
--    * plus the cash in the shop's ledger.
--  A shop put up against a loan, or repossessed, cannot be sold.
-- ---------------------------------------------------------------------------
Config.ShopBuyback = {
    enabled = false,

    -- A daily rate instead of an offer. On, there is no waiting and nothing
    -- to work out: the government buys a shop on the spot for a share of what
    -- it cost, and that share is drawn afresh every day between min and max
    -- (percent), the same for every shop. The stock left in it (stockPercent)
    -- and the cash in its ledger are paid on top. Sales do not count. It goes
    -- back on sale at its full cost plus what was paid for the stock.
    -- Of the settings below only deedPrice, countSlotUpgrades, stockPercent,
    -- maxOffer and minShopValue (a storefront with no price on record) apply
    -- then. An offer made before you switched this on stays good.
    dailyRate = {
        enabled = false,
        min     = 50,
        max     = 70,
    },

    waitHours = 24,          -- how long the bank takes to make its offer
    offerDays = 3,           -- how long the offer stays open

    earlyCutPercent = 20,    -- taken off what was paid for the shop
    minShopValue    = 1000,  -- the least the bank offers for the shop itself, before sales, stock and ledger

    -- A shop founded with a deed (Poggy Markets' creation item) has no
    -- purchase price. Say here what a deed costs on your server and the bank
    -- treats that as the price paid. 0 = such a shop cost nothing.
    deedPrice = 0,
    -- true = what the owner spent on extra storage slots counts as paid too.
    countSlotUpgrades = true,

    minDays     = 30,        -- owned this long before sales count at all
    windowDays  = 30,        -- sales are read this far back
    minSaleDays = 10,        -- and must fall on this many separate days
    weeksOfSales = 8,        -- weeks of average sales added to the offer
    capPercent  = 200,       -- the sales part, at most this share of what was paid
    customerSharePercent = 25,
    countGhostSales = true,  -- Poggy Markets' ghost buyers count as sales

    stockPercent = 50,       -- share of store prices paid for stock left in the shop

    maxOffer = 0,            -- the most the bank offers before stock and ledger (0 = no limit)

    -- What the shop is sold for next. true = a storefront goes back on sale
    -- for what the bank gave for the shop and the stock left on its shelves,
    -- plus resaleMarkupPercent; that stock stays in it for the buyer. false =
    -- it goes back on sale at its usual price in Poggy Markets.
    setResalePrice      = true,
    resaleMarkupPercent = 25,
}

-- ---------------------------------------------------------------------------
--  Selling things outright
--  OFF until you switch it on. On, a player can sell anything the bank takes
--  as collateral (your collateral types: horses, wagons, houses...) to the
--  government for money in their account, with no loan. The bank takes the
--  thing the way that type takes it on a default. It is for good: the bank
--  has no button to give a sold thing back.
--
--  Not for sale this way: something put up against a loan, a type set to
--  "only record it" (the player would keep the thing and the money), cash,
--  and Poggy Markets shops (they have their own switch above).
--  With the ledger on, the money comes out of it.
-- ---------------------------------------------------------------------------
Config.CollateralSale = {
    enabled = false,

    -- What is paid, as a share of what the bank would lend this player
    -- against the same thing. 100 = the same as the loan. Below 100, taking
    -- the loan and never paying it back leaves a player with more money than
    -- selling honestly does. Never more than the thing is worth.
    percentOfLoan = 100,

    -- The most one character may sell in 24 hours (0 = no limit).
    maxPerDay = 3,

    -- The same thing is not bought from the same character again for this
    -- many days (0 = no wait).
    sameThingDays = 30,
}
