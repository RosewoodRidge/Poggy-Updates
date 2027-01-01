--[[===========================================================================
    poggy_markets · translations.lua
    ---------------------------------------------------------------------------
    Every player-facing string.  Translate this file and you have translated
    the script.

    %s markers are filled in order by whatever the caller passes.  Keep them in
    place -- reorder them for your language using positional markers if needed:
        bought = "%1$s x %2$s gekauft"
===========================================================================]]--

PM = PM or {}
PM.Locale = {

    -- ── Interaction prompts ────────────────────────────────────────────────
    open_store       = "Open Store",
    open_manager     = "Manage Store",
    buy_store        = "Purchase Storefront",
    sale_prompt      = "%s - For Sale, %s%s",
    sale_blip        = "For Sale: %s (%s%s)",

    -- ── Trading ────────────────────────────────────────────────────────────
    bought           = "Bought %sx %s for %s",
    sold             = "Sold %sx %s for %s",
    sold_all         = "Sold %s items for %s in total",
    sold_some_failed = "Some of it could not be sold.",
    cannot_afford    = "You cannot afford that.",
    inventory_full   = "You cannot carry any more of that.",
    not_enough_stock = "The store does not have that many in stock.",
    not_enough_items = "You do not have that many.",
    shop_not_buying  = "This shop is not buying that.",
    shop_cannot_afford = "This shop does not have enough money in its ledger.",
    nothing_to_sell  = "You have nothing this shop wants.",
    sold_eased       = "They have bought a lot from you lately, so some of that went at a lower price. The full price comes back with time.",
    sell_limit       = "You have sold all they can pay you for just now. Come back in a while.",
    store_full       = "The store has all it wants of that for now. Come back later.",
    cannot_buy_own   = "You cannot buy from your own shop.",
    cannot_sell_own  = "You cannot sell to your own shop.",
    transaction_failed = "That transaction could not be completed.",
    item_unavailable = "That item is not available on this server.",
    store_joblocked  = "You are not permitted in this store.",

    -- ── Shop ownership ─────────────────────────────────────────────────────
    shop_created     = "Your shop has been opened.",
    shop_purchased   = "You are now the owner of %s.",
    shop_discount_used = "%s used: you paid %s instead of %s.",
    shop_sold        = "You have sold %s.",
    shop_deleted     = "That shop has been deleted.",
    shop_renamed     = "Shop renamed to %s.",
    shop_moved       = "Shop relocated.",
    shop_in_use      = "Someone else is using that shop right now.",
    shop_too_close   = "That is too close to another shop.",
    shop_max_reached = "You already own the maximum number of shops.",
    shop_no_deed     = "You need a shop deed to do that.",
    shop_invalid_name = "That is not a valid shop name.",
    shop_not_for_sale = "That storefront is not for sale.",
    shop_already_owned = "That storefront already has an owner.",
    shop_purchase_job = "Only someone with the job %s may buy this storefront.",

    -- ── Ledger ─────────────────────────────────────────────────────────────
    ledger_deposited = "Deposited %s into the shop ledger.",
    ledger_withdrew  = "Withdrew %s from the shop ledger.",
    ledger_short     = "The ledger does not hold that much.",
    ledger_invalid   = "Enter a valid amount.",

    -- ── Running a shop ─────────────────────────────────────────────────────
    saved            = "Saved.",
    price_needed     = "Type a price first.",
    amount_needed    = "Type how many first.",
    price_ask_manager = "This has no price yet. Ask the owner or a manager to set one.",
    price_saved      = "%s now costs %s.",
    prices_saved     = "Saved %s prices.",
    shelved          = "Put %sx %s on the shelf at %s each.",
    stored           = "Put %sx %s in the storeroom.",
    took             = "Took %sx %s.",
    took_some        = "Took %s of %sx %s. You cannot carry any more.",
    buying           = "Buying up to %sx %s at %s each.",
    buying_stopped   = "No longer buying %s.",
    item_not_allowed = "Shops may not trade that.",
        only_these_goods = "This shop only trades in: %s.",
    item_no_price    = "The owner has not put a price on that yet.",
    webhook_bad      = "That is not a Discord webhook address.",

    -- In the back office.  %s is a price or a name.
    mgr_ask          = "Stores ask %s",
    mgr_ask_range    = "Stores ask %s to %s",
    mgr_pay          = "Stores pay %s",
    mgr_ask_at       = "Cheapest at %s.",
    mgr_pay_at       = "Best paid at %s.",
    mgr_use          = "Click to use %s.",
    mgr_below_pay    = "Stores pay %s: customers could sell it on for more",
    mgr_above_ask    = "Stores only ask %s for it",
    mgr_filled       = "Filled in from store prices. Change it if you like.",
    mgr_last         = "Your last price",
    mgr_sold_out     = "Sold out",
    mgr_save_all     = "Save all prices (%s)",
    mgr_unsaved      = "Not saved yet",
    mgr_sure         = "Click again to confirm",
    mgr_newest       = "Only the newest %s are listed.",
    mgr_no_price     = "Ask a manager to price it",

    -- ── Storage ────────────────────────────────────────────────────────────
    storage_full     = "The shop has no room for that.",
    weapons_shelf_only = "Guns can only go on the shelves, not into storage.",
    slots_upgraded   = "Storage upgraded to %s slots.",

    -- ── Staff ──────────────────────────────────────────────────────────────
    staff_hired      = "%s has been hired as %s.",
    staff_fired      = "%s has been let go.",
    staff_not_found  = "No such character is nearby.",
    staff_already    = "That person already works here.",
    item_job_given   = "You are now a licensed %s.",
    item_job_taken   = "Licence surrendered. You are no longer a %s.",

    -- ── Shop wages (Config.Wages) ──────────────────────────────────────────
    wage_paid         = "You were paid %s in wages.",
    wage_clocked_in   = "On duty at %s for %s an hour.",
    wage_clocked_out  = "You clocked out.",
    wage_shift_total  = "You earned %s this shift.",
    wage_not_staff    = "You do not work here.",
    wage_already      = "You are already on duty at %s.",
    wage_no_wage      = "Your wage has not been set. Ask the owner.",
    wage_too_far      = "You need to be at the shop to clock in.",
    wage_limit_today  = "You have reached your pay limit for today.",
    wage_ledger_low   = "The shop cannot afford to pay wages right now.",
    wage_not_own      = "You cannot set your own pay.",
    wage_bad_amount   = "Enter a valid amount.",
    wage_saved        = "Pay saved for %s.",
    wage_end_limit    = "You reached your pay limit for today and were clocked out.",
    wage_end_ledger   = "The shop ran out of money for wages and you were clocked out.",
    wage_end_away     = "You left the shop and were clocked out.",
    wage_end_idle     = "You were idle too long and were clocked out.",
    wage_end_staff    = "You no longer work at this shop, so your shift has ended.",
    wage_end_gone     = "This shop has closed, so your shift has ended.",
    wage_end_shop     = "This shop is gone, so your shift has ended.",
    wage_end_off      = "Shop wages were switched off, so your shift has ended.",
    wage_log_label    = "Wages",
    wage_ui_title     = "Shift",
    wage_ui_on        = "On duty",
    wage_ui_off       = "Off duty",
    wage_ui_elsewhere = "On duty at %s",
    wage_ui_no_wage   = "No wage set",
    wage_ui_rate      = "%s an hour",
    wage_ui_today     = "Paid today: %s",
    wage_ui_today_max = "Paid today: %s of %s",
    wage_ui_shift     = "This shift: %s",
    wage_ui_clock_in  = "Clock In",
    wage_ui_clock_out = "Clock Out",
    wage_ui_browse    = "Browse Shop",
    wage_ui_close     = "Close",
    wage_ui_column    = "Pay",
    wage_ui_wage      = "Per hour",
    wage_ui_wage_tip  = "What they earn for each hour on duty, paid from the ledger. Press Save to apply.",
    wage_ui_daily     = "Max/day",
    wage_ui_daily_tip = "The most they can be paid by this shop in one day. Leave empty for no limit. Press Save to apply.",
    wage_ui_clerk     = "Clerk",
    wage_ui_note_on   = "On duty. Paid today: %s",
    wage_ui_note_off  = "Off duty. Paid today: %s",

    -- ── Shop jobs (Config.ShopJobs) ────────────────────────────────────────
    shopjob_given    = "You have been given the job: %s.",
    shopjob_taken    = "You no longer have the job: %s.",
    shopjob_unknown  = "There is no job called %s on this server.",
    shopjob_bad_name = "A job name may only use letters, digits, _ - and . (at most 64).",
    shopjob_saved_off = "Saved, but shop jobs are off (Config.ShopJobs.enabled), so nobody is given it yet.",
    shopjob_admin_show = "Shop #%s (%s): job %s (%s).",
    shopjob_from_config = "From stores.lua",
    shopjob_from_none   = "None",

    -- Poggy hub (/poggy), the "Shop jobs" panel.  Seen by server staff.
    hub_kind_storefront = "Buyable storefront",
    hub_kind_config     = "Storefront",
    hub_kind_player     = "Player shop",
    hub_note_nojob      = "Has staff but no shop job: they are given no job.",
    hub_note_repo       = "Repossessed: its owner and staff hold no shop job until it is restored.",
    hub_note_norow      = "No playershops row yet (no shopId, or never sold), so its job cannot be changed here; it uses the job in stores.lua.",
    hub_only_job        = "Only the shop job can be changed here.",
    hub_shopjobs_loading = "poggy_markets is still loading its shops. Try again in a moment.",
    hub_shopjobs_off    = "Shop jobs are off (Config.ShopJobs.enabled): jobs set here are saved, but nobody is given them until it is on.",
    hub_shopjobs_no_multijob = "poggy_multijob is not running: shop jobs are set directly (replacing the current job), online players only.",

    -- Poggy hub (/poggy): player shops, prices and exchange panels.
    hub_bad_charid      = "Enter a character id (VORP: the number; RSG/QBR: the citizenid).",
    hub_same_owner      = "That character already owns this shop.",
    hub_no_character    = "There is no character with the id %s.",
    hub_transferred     = "%s now belongs to %s.",

    admin_bad_balance      = "Enter a balance of 0 or more.",
    admin_ledger_same      = "The ledger already holds that amount.",

    -- ── Handing a shop over (Config.Transfers) ─────────────────────────────
    transfer_off           = "Shops can only be given to a new owner by staff.",
    transfer_not_owner     = "Only the shop's owner can hand it over.",
    transfer_repo          = "A repossessed shop cannot be handed over.",
    -- (the inspection itself needs no lines of its own: its text is in the page)
    transfer_pledged       = "This shop is put up against a bank loan. Pay the loan off before handing it over.",
    transfer_no_player     = "That player is not here any more.",
    transfer_self          = "You already own this shop.",
    transfer_too_far       = "They need to be standing near you.",
    transfer_max           = "They already own as many shops as they are allowed.",
    transfer_needs_job     = "This shop can only go to someone with the job: %s.",
    transfer_name_mismatch = "Type the shop's name exactly to confirm.",
    transfer_pending       = "There is already an offer out for this shop. Wait for an answer.",
    transfer_ask_title     = "Take over a shop?",
    transfer_ask_text      = "%s wants to give you %s. It has %s in its ledger, %s items in stock and %s staff. It becomes yours, rent included.",
    transfer_sent          = "Offer sent to %s. They have a minute to accept.",
    transfer_declined_you  = "You turned the shop down.",
    transfer_declined      = "%s turned the shop down.",
    transfer_expired       = "The shop offer ran out of time.",
    transfer_failed        = "The handover could not be completed.",
    transfer_received      = "You now own %s.",
    transfer_done          = "%s now belongs to %s.",
    hub_already_repo    = "That shop is already repossessed.",
    hub_not_repo        = "That shop is not repossessed.",
    hub_repossessed     = "%s has been repossessed.",
    hub_restored        = "%s has been restored.",
    hub_bad_amount      = "Enter an amount that is not zero.",
    hub_need_reason     = "Give a reason; it goes in the log.",
    hub_ledger_negative = "The ledger holds only %s; it cannot go below zero.",
    hub_ledger_done     = "Done. The ledger now holds %s.",
    hub_not_staff       = "That character is not on this shop's staff any more.",
    hub_only_price      = "Only the price can be changed here.",
    hub_bad_price       = "Enter a price of zero or more.",
    hub_no_item         = "That item is not there any more. Refresh the panel.",
    hub_price_done      = "%s now costs %s.",
    hub_price_clamped   = "%s is kept within the floor and ceiling in config/pricing.lua: it now costs %s.",
    hub_no_base         = "This item has no base price, so its price cannot be set.",
    hub_pricing_off     = "Dynamic pricing is off (Config.Modules.dynamicPricing), so there are no live prices.",
    hub_pricing_empty   = "No items are tracked. Check the markets in config/pricing.lua.",
    hub_history_note    = "Price points for %s over the last 7 days, newest first.",
    hub_exchange_off    = "The commodities exchange is off (Config.Modules.exchange, which also needs dynamic pricing).",
    hub_exchange_negative = "Negative balance: a short position lost more than its collateral.",
    hub_balance_done    = "Done. %s's exchange balance is now %s.",
    hub_positions_note  = "Open positions of %s. Closing one settles it at the live price, as the player would.",
    hub_no_position     = "That position is not open any more. Refresh the panel.",
    hub_no_mark         = "That item has no live price right now, so the position cannot be settled.",
    hub_position_closed = "Closed %sx %s, profit/loss %s.",

    -- Staff tab: the shop's job, locked (only server staff change it)
    ui_shopjob_locked  = "Shop job: %s",
    ui_shopjob_set_by  = "Set by staff",
    ui_shopjob_tooltip = "Only server staff can change this, in /poggy (Shop jobs) or with %s.",
    ui_shopjob_none    = "No shop job — ask server staff to set one.",
    ui_shopjob_grade   = "grade %s",

    -- ── Tax ────────────────────────────────────────────────────────────────
    tax_paid         = "%s paid %s in tax.",
    sales_tax_label  = "Sales tax",
    materials_label  = "Materials: %s",
    tax_repossessed  = "%s could not pay its tax and has been repossessed.",

    -- ── Abandoned shops (Config.Abandoned) ─────────────────────────────────
    taken_empty      = "%s stood empty for too long and has been repossessed.",
    taken_away       = "You were away for too long and %s has been repossessed.",
    taken_character  = "You had not played this character for too long and %s has been repossessed.",
    taken_soon       = "%s has nothing for sale. Stock its shelves within %s day(s) or it will be repossessed.",

    admin_leave_days     = "Enter a whole number of days, from 1 to 365.",
    admin_leave_no_owner = "That shop has no owner to give leave to.",
    admin_leave_repo     = "Restore the shop first, then give its owner leave.",
    admin_leave_none     = "The owner is not on leave.",
    admin_leave_set      = "%s is safe until %s.",
    admin_leave_ended    = "The leave for %s has ended.",

    -- ── Permissions ────────────────────────────────────────────────────────
    no_permission    = "You do not have permission to do that.",

    -- ── Admin ──────────────────────────────────────────────────────────────
    admin_only       = "That command is for administrators.",
    admin_usage      = "Usage: %s",
    admin_no_shop    = "No shop with that ID.",
    admin_done       = "Done.",

    -- /pmmarket: booms, crashes and resets
    market_off       = "Dynamic pricing is off, so there are no market prices to move.",
    market_unknown   = "No market or item called %s. Markets: %s.",
    market_bad_pct   = "Percentages must be above 0, with the second at least the first.",
    market_moved     = "%s %s: %d item(s) moved %s%s to %s%s.",
    market_reset     = "%s: %d item(s) back to their normal price.",
    market_capped    = "%d item(s) stopped at the %s.",
}

