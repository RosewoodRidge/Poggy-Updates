--[[===========================================================================
    poggy_markets · config/config.lua
    ---------------------------------------------------------------------------
    Main settings.  This is the only file most servers ever need to touch.

    Store locations live in  config/stores.lua
    Item lists live in       config/catalog_default.lua
    Optional modules live in config/pricing.lua, config/exchange.lua
    and config/ghostbuyer.lua

    Everything here has a working default.  You can start the resource without
    changing a single line.
===========================================================================]]--

Config = Config or {}

-- ===========================================================================
--  1.  MODULES
--  ---------------------------------------------------------------------------
--  Everything below the core store system is opt-in.  Leave them off for a
--  plain, fast store script; switch one on when you want the extra depth.
-- ===========================================================================

Config.Modules = {
    -- Supply-and-demand pricing.  Prices fall when players flood the market
    -- with an item and recover while it is scarce.  Tracked per item, shared
    -- server-wide.  See config/pricing.lua.
    dynamicPricing = true,

    -- Commodities exchange.  A trading floor NPC where players hold long and
    -- short positions on tracked commodities.  Requires dynamicPricing.
    -- See config/exchange.lua.
    exchange = true,

    -- Ghost buyers.  Simulated NPC customers occasionally buy from player
    -- shops so owners still see income on a quiet server.
    -- See config/ghostbuyer.lua.
    ghostBuyer = true,
}

-- ===========================================================================
--  2.  GENERAL
-- ===========================================================================

-- Print verbose logs to the server console.  Leave false on a live server.
Config.debug = false

-- How close a player must stand before the shop prompt appears (metres).
Config.interactionDistance = 1.5

-- Key that opens a shop.  See config/keys.lua for the full list of hashes.
Config.openKey = "G"

-- Key that buys a storefront, shown only at unowned purchasable stores.
-- It is deliberately not the same key as the one that opens a shop, and it
-- asks for a second press before taking any money.
Config.purchaseKey = "B"

-- Clerk used when a store's configured model does not exist on this server.
-- Must be a model you know loads; this one is used across RedM servers.
Config.fallbackClerkModel = "cs_mp_travellingsaleswoman"

-- How many days of history the dashboard revenue chart covers.  The chart's
-- heading is generated from this number, so the two cannot disagree.
-- Top sellers and top earners are always all-time.
Config.analyticsChartDays = 14

-- Currency symbol used throughout the UI.
Config.currency = "$"

-- Items that can never be stocked, bought, or sold at any shop, no matter
-- what a config or a player tries.  Use this for quest items, licences,
-- admin tools -- anything that would break your server if it became tradeable.
Config.blacklistedItems = {
    -- "some_quest_item",
}

-- Items that give a job.  Buying one from a store sets that job; selling it
-- back to that store sets `jobAfter` (default "unemployed") if the character
-- is still doing that job.  `store` limits it to one store by name, and
-- `grade` is the job grade given (default 0).  Player shops never do this.
--     ["miners_license"] = { job = "miner", label = "Miner", store = "Licensing" },
Config.ItemJobs = {
}

-- ===========================================================================
--  3.  PLAYER-OWNED SHOPS
-- ===========================================================================

Config.PlayerShops = {
    -- Master switch.  Off = NPC stores only, no player ownership at all.
    enabled = true,

    -- Item a player consumes to found a new shop where they stand.
    -- Set to false to disable player-founded shops entirely (players can then
    -- only own the storefronts you marked purchasable in config/stores.lua).
    creationItem = "shoptoken",

    -- How many shops one character may own.
    maxPerPlayer = 2,

    -- Admins ignore maxPerPlayer.
    adminBypassMax = true,

    -- Storage slots a brand-new shop starts with.
    startingSlots = 1000,

    -- Cost per additional storage slot when upgrading.
    slotUpgradeCost = 0.75,

    -- Minimum distance between two player shops (metres).
    minSpacing = 10.0,

    -- Cost for an owner to relocate their shop.
    relocateCost = 750,

    -- Blip shown for player-owned shops.
    blipSprite = -242384756,

    -- The least any storefront sells for.  A storefront priced below this
    -- (its `price` in config/stores.lua, or its shop row's own price) sells
    -- for this instead, and one with no price at all sells for this.  0 = no
    -- floor.  A shop a bank bought back keeps the bank's price.
    basePrice = 0,

    -- Mark every shop that is for sale on the map, named "For Sale: <shop>
    -- (<price>)".  The marker stands where the purchase prompt is and goes
    -- the moment somebody buys the shop.
    saleBlips = true,

    -- Icon of those markers: a blip sprite hash, or a name from
    -- Config.BlipSprites.  false = the shop's own icon.
    saleBlipSprite = false,

    -- When a repossessed or unowned storefront is bought: true = the buyer also
    -- gets the money left in its till.  false = that money is gone, so an old
    -- shop with a full till is not worth more than it costs.  An owner who buys
    -- their own shop back keeps it either way.  Stock and staff always stay.
    tillGoesWithShop = true,

    -- Let owners set their own Discord webhook for shop logs.
    allowOwnerWebhooks = true,
}

-- ---------------------------------------------------------------------------
--  Taxes and repossession
--  A shop that cannot pay its tax on collection day is flagged as repossessed:
--  the owner and staff lose access until an admin restores it.  Nothing is
--  deleted.  A storefront marked `purchasable` goes back up for sale instead of
--  just closing, and whoever buys it gets the stock, ledger and staff in it.
-- ---------------------------------------------------------------------------
Config.Tax = {
    -- Set false to switch taxes and repossession off completely.
    enabled = true,

    -- Amount taken from each shop ledger on collection day.
    amount = 75,

    -- "monthly" or "weekly".
    schedule = "monthly",

    -- Monthly: collect on this day of the month, at this time.
    monthly = { day = 1, hour = 12, minute = 0 },

    -- Weekly: collect on these days of the month, at this time.
    weekly  = { days = { 3, 10, 17, 24 }, hour = 6, minute = 10 },
}

-- ---------------------------------------------------------------------------
--  Abandoned shops
--  ---------------------------------------------------------------------------
--  OFF by default.  When on, a shop nobody looks after is repossessed by
--  itself, the same way as one that cannot pay its tax: nothing is deleted,
--  staff can restore it, and a storefront marked `purchasable` goes back up
--  for sale.  Checked once an hour.  A shop put up against a bank loan is
--  left to the bank.  /pmabandoned lists how every owned shop stands; run it
--  before switching this on to see which ones would go.
-- ---------------------------------------------------------------------------
Config.Abandoned = {
    enabled = false,

    -- Taken when its owner has not logged in at all, with any character, for
    -- this many days, stocked or not.  0 = never for this reason.
    ownerAwayDays = 21,

    -- Taken when its owner has played, but not on the character that owns the
    -- shop, for this many days.  0 = never for this reason.
    characterAwayDays = 30,

    -- Taken when nothing has been on its shelves for this many days, even if
    -- the owner plays every day.  Counting starts when it is first seen empty.
    -- 0 = never for this reason.
    emptyDays = 14,

    -- From this many days before an empty shop is taken, its owner is told
    -- each time they log in.  0 = no warning.
    warnDays = 7,

    -- Shop IDs that are never taken by these rules, e.g. { 12, 40 }.
    neverTake = {},
}

-- ---------------------------------------------------------------------------
--  Sales tax: a share of what a player shop takes
--  ---------------------------------------------------------------------------
--  OFF by default.  When on, this share of every sale at a player's shop is
--  kept back and the rest reaches its ledger.  Customers pay the price on the
--  shelf; the owner sees one "Sales tax" line a day in the transactions.  A
--  busy shop pays more than a quiet one, and no shop is ever repossessed for
--  it.  It is on top of the flat tax above: set Config.Tax.amount lower, or
--  0, to lean on this one instead.
-- ---------------------------------------------------------------------------
Config.SalesTax = {
    enabled = false,

    -- Per cent of each sale.
    percent = 5,

    -- true = sales to ghost buyers (config/ghostbuyer.lua) are taxed too.
    ghostSales = true,
}

-- ===========================================================================
--  4.  STAFF AND PERMISSIONS
--  ---------------------------------------------------------------------------
--  A shop owner can hire other characters directly from the shop UI.  Each
--  hire gets a role, and the role decides what they can do.
--
--  This is self-contained: poggy_markets does not need a jobs script, and it
--  will not change anyone's job unless you turn on Config.ShopJobs below.
--  With Config.ShopJobs on, a shop's job grade per role is set there too.
-- ===========================================================================

Config.Roles = {
    owner = {
        viewDashboard = true, viewInventory = true, depositItems   = true,
        setPrices     = true, removeStock   = true, manageBuyList  = true,
        viewLedger    = true, depositLedger = true, withdrawLedger = true,
        viewAnalytics = true, viewSoldItems = true, manageStaff    = true,
        changeSettings = true,   -- rename, blip, upgrade, relocate, webhook
    },
    manager = {
        viewDashboard = true, viewInventory = true, depositItems   = true,
        setPrices     = true, removeStock   = true, manageBuyList  = true,
        viewLedger    = true, depositLedger = true, withdrawLedger = true,
        viewAnalytics = true, viewSoldItems = true, manageStaff    = false,
        changeSettings = false,
    },
    employee = {
        viewDashboard = true, viewInventory = true, depositItems   = true,
        setPrices     = false, removeStock  = false, manageBuyList = false,
        viewLedger    = true, depositLedger = true, withdrawLedger = false,
        viewAnalytics = true, viewSoldItems = true, manageStaff    = false,
        changeSettings = false,
    },
    -- Only with Config.Wages on.  A clerk has no back office: at the shop they
    -- get a small card to clock in and out.  Switch anything on here and they
    -- get the manager instead, with those parts.
    clerk = {
        viewDashboard = false, viewInventory = false, depositItems   = false,
        setPrices     = false, removeStock   = false, manageBuyList  = false,
        viewLedger    = false, depositLedger = false, withdrawLedger = false,
        viewAnalytics = false, viewSoldItems = false, manageStaff    = false,
        changeSettings = false,
    },
}

-- ---------------------------------------------------------------------------
--  Optional: shop jobs
--  ---------------------------------------------------------------------------
--  OFF by default, and deliberately so.  When enabled, a shop that has a job
--  gives that job to its owner and to everyone the owner hires, at the grade
--  for their role (below), and takes it away again when they are let go or
--  the shop is sold, repossessed or deleted.  Job-locked content elsewhere
--  (crafting recipes, doors, boss menus) then works for shop staff.
--
--  A shop's job is set by server staff only: in /poggy -> Poggy Markets (or
--  Poggy Multijob) -> Shop jobs, with the admin command
--  /pmshopjob <shopId> <job|none|reset>, or else the store's `job` field in
--  config/stores.lua.  No player (owner or staff) can change it; the staff
--  tab shows it locked.
--
--  With poggy_multijob running, the job is ADDED to the character's job list
--  and their current job is left alone; they switch to it with /multijob.
--  Without it, the job is set directly (it replaces their current job).
--
--  Every start, and whenever a character loads in, the shop jobs are checked
--  against the staff lists and put right.  poggy_markets only ever takes away
--  a job it gave.
--
--  With this off, poggy_markets never touches a player's job, and shop access
--  is decided purely by ownership and the staff list above.
-- ---------------------------------------------------------------------------
Config.ShopJobs = {
    enabled = false,

    -- Job grade for each role at a shop that has a job: the owner gets
    -- `owner`, a hired manager `manager`, a hired employee `employee`.
    -- The same numbers decide access by job (grantAccessByJob below).
    grades = { employee = 1, manager = 2, owner = 3 },

    -- Older setting, still honoured: a number here is the grade given to the
    -- owner instead of grades.owner.  false = use grades.owner.
    ownerGrade = false,

    -- Without poggy_multijob: the job a character is moved to when a shop
    -- job is taken away from them (let go, or the shop sold, repossessed or
    -- deleted) and they are wearing it.  false = leave their job alone.
    -- With poggy_multijob, its own Config.DefaultJob is used instead.
    fallbackJob = "unemployed",

    -- Additionally grant job-based access: a character whose job matches a
    -- shop's job gets in without being on the staff list, by grade: at least
    -- grades.owner = owner, grades.manager = manager, grades.employee =
    -- employee, lower = no access.  Give two shops the same job and its
    -- holders get into both.
    grantAccessByJob = true,
}

-- ===========================================================================
--  5.  ADMIN
-- ===========================================================================

Config.Admin = {
    -- Framework groups treated as admin.
    groups = { "admin", "superadmin", "god", "owner" },

    -- An ACE that also opens the shop admin panel (/pmadmin), for staff whose
    -- framework group is not in the list above:
    --     add_ace group.moderator poggy_markets.admin allow
    -- false = groups only.
    ace = "poggy_markets.admin",

    -- Command names.  Set any to false to unregister that command.
    commands = {
        giveShop   = "pmgiveshop",   -- /pmgiveshop <serverId>       create a shop at their feet
        deleteShop = "pmdelshop",    -- /pmdelshop <shopId>          delete permanently
        moveShop   = "pmmoveshop",   -- /pmmoveshop <shopId> <x> <y> <z>
        repoShop   = "pmreposhop",   -- /pmreposhop <shopId>         hide from players
        unrepoShop = "pmunreposhop", -- /pmunreposhop <shopId>       restore
        abandoned  = "pmabandoned",  -- /pmabandoned                 days every owned shop has been
                                     --   empty and its owner away (Config.Abandoned)
        storeHere  = "pmhere",       -- /pmhere <type> <name...>     print a ready-to-paste
                                     --   store block for wherever you are standing.
                                     --   This is how you add stores; you never have to
                                     --   hand-write coordinates.
        shopJob    = "pmshopjob",    -- /pmshopjob <shopId> [job|none|reset]  show or set a
                                     --   shop's job (Config.ShopJobs); /poggy's Shop jobs
                                     --   panel does the same.  none = no job,
                                     --   reset = back to config/stores.lua.
        shopAdmin  = "pmadmin",      -- /pmadmin  the shop admin panel: every shop in a
                                     --   searchable table; route to it, open its manager,
                                     --   transfer, repossess / restore, adjust the ledger,
                                     --   remove staff, set its job.
        market     = "pmmarket",     -- /pmmarket <market|all|rand|item> <bull|bear|reset> [min%] [max%]
                                     --   move tracked prices at once: bull = a boom,
                                     --   bear = a crash, reset = back to normal. Each
                                     --   item moves a random amount between min% and
                                     --   max% of its normal price, then fades back.
                                     --   Needs dynamic pricing.
    },

    -- Discord webhook for admin-level shop events. Paste your webhook URL here;
    -- an empty value ("") or this placeholder disables it.
    webhook = "YOUR DISCORD WEBHOOK HERE",
    webhookAvatar = "",
}

-- ---------------------------------------------------------------------------
--  Owners handing a shop over
--  ---------------------------------------------------------------------------
--  An owner can give their shop to a player standing near them, from the
--  manager's Settings tab: they type the shop's name to confirm, and the other
--  player has to accept.  Stock, ledger and staff go with the shop.  A
--  storefront reserved for a job (purchaseJobs in config/stores.lua) can only
--  go to someone holding that job, and nobody can end up with more than
--  Config.PlayerShops.maxPerPlayer shops.  Admins can transfer any shop to
--  anyone with /pmadmin.
-- ---------------------------------------------------------------------------
Config.Transfers = {
    -- false = only admins can move a shop to a new owner.
    enabled = true,

    -- How close (metres) the other player must be.
    distance = 10.0,

    -- Seconds the other player has to accept.
    offerSeconds = 60,
}

-- ---------------------------------------------------------------------------
--  Inspections by the law
-- ---------------------------------------------------------------------------
Config.Inspection = {
    -- OFF by default.  On, the law can look into any player shop's books: a
    -- character with one of these jobs sees an "Inspect the books" button on
    -- the shop's storefront.  It opens the shop's back office to look at, not
    -- to run: the stock, the sold items, the ledger balance and every
    -- transaction.  Nothing can be added, priced, paid in or out, hired or
    -- changed.  Admins see the button too.
    enabled = false,

    -- The jobs that may inspect, and the lowest grade.
    jobs     = { "sheriff", "marshal", "police" },
    minGrade = 0,

    -- true = an inspector can also take stock off the shelves (it goes into
    -- their own inventory, as evidence).  They can never add any.  Each
    -- removal is written to the shop's transactions as "seized", with the
    -- inspector's name, so the owner can see what was taken and by whom.
    removeStock = true,
}

-- ---------------------------------------------------------------------------
--  Price help
--  ---------------------------------------------------------------------------
--  Shows shop owners what the NPC stores ask and pay for the same goods, right
--  where they type a price, and starts the price box off with a figure worked
--  out from it.  It is only ever a suggestion: owners charge what they like,
--  and a price that is already set is never changed.
--
--  The figures are the stores' normal prices from your catalog, without the
--  ups and downs of dynamic pricing.  Storefronts a player owns and stores
--  only some jobs may use are left out.
-- ---------------------------------------------------------------------------
Config.PriceHelp = {
    -- false = no store prices and no suggestions in the shop manager.
    enabled = true,

    -- true  = a price box with no price yet starts filled in.
    -- false = the store prices are shown, and the owner types the price.
    fillIn = true,

    -- The suggested shelf price, as a percentage of the cheapest NPC store.
    -- 100 = the same price, 90 = a little cheaper than the stores.
    shelfPercent = 100,

    -- For goods the NPC stores only buy, never sell: how many percent above
    -- what they pay the suggested shelf price is.
    abovePayout = 25,

    -- The suggested price to pay customers, as a percentage of what the best
    -- NPC store pays.
    buyPercent = 100,

    -- For goods the NPC stores only sell, never buy: the suggested price to
    -- pay customers, as a percentage of what the stores charge.
    buyShare = 50,
}

-- ---------------------------------------------------------------------------
--  Shop wages
--  ---------------------------------------------------------------------------
--  OFF by default.  When on, hired staff clock in at the shop and are paid from
--  that shop's ledger.  No money is created.  Each shop owner sets each hired
--  person's hourly wage and, if they want one, a most-per-day limit, in the
--  manager's Employees tab.  It also adds the Clerk role (Config.Roles.clerk):
--  staff with no back office, who clock in from a small card at the shop.
--
--  Owners are not paid, and neither is anyone who reaches a shop only through
--  their job: they have not been hired, so the owner cannot set their wage.
-- ---------------------------------------------------------------------------
Config.Wages = {
    enabled = false,

    -- How often, in minutes, someone on duty is paid.  They are also paid
    -- when they clock out.
    payEveryMinutes = 10,

    -- How close to the shop (metres) staff must be to clock in and stay on duty.
    stayWithin = 40.0,

    -- Minutes someone can be too far away before they are clocked out.  Time
    -- away is only paid if they come back within this.
    awayGraceMinutes = 5,

    -- Minutes without moving before someone is clocked out.  Time in the
    -- shop's manager counts as working.  0 = never.
    idleMinutes = 15,

    -- true = wages stop, and staff are clocked out, rather than take the ledger
    -- below one tax payment (Config.Tax.amount), so that paying staff cannot
    -- get a shop repossessed.
    keepTaxInLedger = true,
}

-- ===========================================================================
--  6.  SELLING TO SHOPS
-- ===========================================================================

Config.Selling = {
    -- Honour item durability/decay when players sell to a shop.
    -- Items below `minCondition` are refused.  Requires an inventory that
    -- exposes a condition value in item metadata; ignored otherwise.
    useCondition = false,
    minCondition = 70,

    -- Preserve item metadata when items move between player and shop.
    keepMetadata = true,
}

-- ---------------------------------------------------------------------------
--  NPC store stock and limits
--  ---------------------------------------------------------------------------
--  A catalog entry with `stock = N` (config/catalog_default.lua, or Catalogs in
--  /poggy) is limited at the NPC stores:
--    in a SELL list  the store has N to sell; when they are gone it is sold out
--    in a BUY list   the store takes N from players, then it is full and buys
--                    no more of that item
--  Either way the store refills over time, as below.  An entry without `stock`
--  stays unlimited, as before.  An entry may set its own `restock = n` (units
--  back each refill) instead of the percentage below.
--  Stock is kept while the server runs: a restart starts every store full.
-- ---------------------------------------------------------------------------
Config.NpcStock = {
    -- How often stores refill, in minutes.
    refillMinutes = 30,

    -- How much comes back each refill, as a percentage of the entry's stock
    -- (at least 1 unit).  10 = a store sold out is full again in 5 hours.
    refillPercent = 10,

    -- true  = each store keeps its own count, so Valentine being full does
    --         not stop Rhodes buying.
    -- false = every store using the same catalog shares one count.
    perStore = true,
}

--  Selling limits: how much one player can sell to the NPC stores
--  ---------------------------------------------------------------------------
--  OFF by default.  Each group below is an amount of money the NPC stores will
--  pay one player for those goods at the full price.  Past it they go on buying,
--  for less (afterPercent), so nobody is ever turned away.  Selling uses the
--  amount up; it comes back a little every refillMinutes.  It is counted per player account and shared by
--  every store that buys from the group's catalogs, so neither the next town
--  nor a second character gets round it, and one player never uses up another's.  What is left is
--  saved through a restart.  Player shops are not limited.
--
--  Set `full` well above what most players sell in one visit and nobody but
--  the heaviest sellers will ever meet it.  Different from `stock` above,
--  which limits one item at one store for everybody.
Config.SellLimits = {
    enabled = false,

    -- How often some of it comes back, in minutes.
    refillMinutes = 30,

    -- What the stores pay once a player's amount is used up, as a percentage
    -- of the full price.  50 = half.  0 = they stop buying until some of it
    -- has come back.
    afterPercent = 50,

    -- lists  = catalog list names (config/catalog_default.lua) counted together
    -- full   = what the stores pay one player at the full price, in dollars.
    --          0 = these goods are not limited.
    -- refill = how much of it comes back each time, in dollars
    groups = {
        mining  = { lists = { "Blacksmith" }, full = 500, refill = 50 },
        hunting = { lists = { "Butcher" },    full = 300, refill = 30 },
        fishing = { lists = { "Fish" },       full = 300, refill = 30 },
    },
}

-- ===========================================================================
--  7.  INTERFACE
-- ===========================================================================

Config.UI = {
    -- The look of the shop, store manager and exchange panels.
    --   "default"  the built-in dark theme
    --   "leather"  stitched leather and parchment, in the style of the
    --              game's own satchel (ui/css/skin-leather.css)
    -- Any other name loads ui/css/skin-<name>.css, so a skin of your own is
    -- a copy of skin-leather.css under a new name, plus its images.
    skin = "leather",
}
