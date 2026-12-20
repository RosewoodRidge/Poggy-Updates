--[[===========================================================================
    poggy_crafting · translations.lua
    ---------------------------------------------------------------------------
    Every string a player can see. Translate this file and you have translated
    the script.

    %s markers are filled in the order the script passes them. Keep them all,
    and reorder them for your language with positional markers if you need to:
        crafted = "%2$s x%1$s hergestellt"
===========================================================================]]--

PoggyCrafting = PoggyCrafting or {}
PoggyCrafting.Locale = {

    -- ── Prompts and commands ────────────────────────────────────────────
    prompt_craft        = 'Craft',
    prompt_bench        = 'Crafting Bench',

    -- ── Progress ────────────────────────────────────────────────────────
    crafting            = 'Crafting',
    finished_crafting   = 'Finished crafting',
    placing_fire        = 'Building a campfire',
    putting_out_fire    = 'Putting out the fire',

    -- ── Refusals ────────────────────────────────────────────────────────
    not_job             = 'You do not know how to make that',
    not_here            = 'You cannot craft that here',
    not_here_at         = 'Craft that at: %s',
    no_permission       = 'Only staff can do that',
    not_enough          = 'You do not have everything you need',
    too_full            = 'You cannot carry any more of that',
    weapons_full        = 'You cannot carry any more weapons',
    invalid_amount      = 'That is not a sensible amount',
    no_money            = 'You need $%s for that',
    unknown_recipe      = 'That recipe no longer exists',
    no_skillcheck       = 'That recipe needs poggy_skillcheck, which is not installed',
    list_full           = 'Your shopping list is full',

    -- ── Results ─────────────────────────────────────────────────────────
    crafted             = 'Crafted %sx %s',
    received            = 'Received %sx %s',
    paid                = 'Paid $%s',
    earned              = 'Received $%s',

    -- ── Skillcheck outcomes ─────────────────────────────────────────────
    skillcheck_failed   = 'It came out wrong. Your materials are gone',
    skillcheck_exploded = 'It went off in your hands',
    skillcheck_fire     = 'It caught, and so did you',
    skillcheck_summary  = '%s of %s',
    skillcheck_greats   = '%s of %s (%s clean)',

    -- ── The browser ─────────────────────────────────────────────────────
    ui_title            = 'Crafting',
    ui_search           = 'Search recipes…',
    ui_filter_owned     = 'Materials only',
    ui_filter_access    = 'Only accessible',
    ui_categories       = 'Categories',
    ui_all              = 'All',
    ui_all_recipes      = 'All Recipes',
    ui_close            = 'Close',
    ui_locked_section   = 'Requires Access',
    ui_no_match         = 'No matching recipes',
    ui_back             = 'Back to recipes',
    ui_recipe_one       = 'recipe',
    ui_recipe_many      = 'recipes',
    ui_craft            = 'Craft',
    ui_craft_x          = 'Craft ×%s',
    ui_missing          = 'Missing materials',
    ui_chain            = 'chain',
    ui_in_stock         = 'In Stock',
    ui_max_hold         = 'Max Hold',
    ui_per_craft        = 'Per Craft',
    ui_recipe_chain     = 'Recipe Chain',
    ui_no_chain         = 'No chain data available',
    ui_used_in          = 'Used In',
    ui_can_craft        = 'Can Craft',
    ui_no_access        = 'No Access',
    ui_requires         = 'Requires: %s',
    ui_requires_category = 'Category requires: %s',
    ui_requires_place   = 'Requires location access',
    ui_craft_at         = 'Craft at: %s',
    ui_unavailable      = 'Unavailable',
    ui_source_unknown   = 'Unknown',
    ui_source_none      = 'Not documented -- ask an admin where this comes from',
    ui_in_inventory     = 'In inventory:',

    -- ── Quantity dialog ─────────────────────────────────────────────────
    ui_how_many         = 'How many to craft?',
    ui_max_craftable    = 'Max craftable:',
    ui_max              = 'Max',
    ui_cancel           = 'Cancel',

    -- ── Shopping list and tracker ───────────────────────────────────────
    ui_list_title       = 'Shopping List',
    ui_list_add         = 'Add to List',
    ui_list_empty       = 'No items yet',
    ui_list_empty_hint  = 'Open a recipe and tap<br/>+ Add to List',
    ui_list_clear       = 'Clear',
    ui_list_need        = 'Need items',
    ui_list_locked      = 'Locked',
    ui_track            = 'Track',
    ui_tracking         = 'Tracking',
    ui_tracker_title    = 'Gathering Tracker',
    ui_tracker_move     = 'move',
    ui_tracker_hide     = 'hide/show',

    -- ── The still ───────────────────────────────────────────────────────
    -- (2.2.0) Every word the still's screen shows: the server sends the
    -- still_ lines to the screen when it opens. The first two are for the
    -- crafting bench: a spirit is made at a still, not at a bench.
    made_at_still            = 'That is made at a still',
    ui_made_at_still         = 'Made at a still',

    still_title              = 'The Still',
    still_world_label        = 'Copper Still',
    still_prompt             = 'Work the still',
    still_made_at_still      = 'Made at a still',

    -- the four parts of the screen
    still_cellar             = 'The Cellar',
    still_cellar_hint        = 'Your own store at this still. Orders take their ingredients from here, and what you make lands here.',
    still_bags               = 'Your Bags',
    still_bags_hint          = 'What you carry that this still can use',
    still_recipe_book        = 'Recipe Book',
    still_orders             = 'Orders',
    still_room               = 'Room',
    still_room_of            = '%s of %s',
    still_empty_cellar       = 'The cellar is empty',
    still_empty_bags         = 'You carry nothing this still can use',
    still_no_recipes         = 'This still has no recipes',
    still_no_orders          = 'Nothing on the still. Pick a recipe and make it.',

    -- the recipe book
    still_needs              = 'Needs',
    still_makes              = 'Makes',
    still_per_batch          = 'per batch',
    still_in_cellar          = 'In the cellar: %s',
    still_run_time           = 'Runs %s',
    still_batches            = 'Batches',
    still_how_many           = 'How many batches?',
    still_why_job            = 'Only for: %s',
    still_stranger           = 'Not your trade',
    still_stranger_note      = 'This is not your trade. You may still run it, but the fire is harder to hold.',

    -- orders
    still_order_running      = 'On the still',
    still_order_queued       = 'Waiting its turn',
    still_order_full         = 'Ready, waiting for room in the cellar',
    still_ready_in           = 'Ready in %s',
    still_purity             = 'Purity',
    still_extra              = '+%s extra',
    still_extra_most         = 'Up to +%s for a clean run',
    still_extra_next         = 'Next extra at %s purity',

    -- the run: the three parts, in the player's words
    still_part_heads         = 'the first runnings',
    still_part_hearts        = 'the heart of the run',
    still_part_tails         = 'the last runnings',
    still_parts_help         = 'Every run gives the first runnings, then the heart of the run, then the last runnings. Keep only the heart: swing the spout to the jug when the drip runs clear and gold, and back to the pail when it turns slow and oily.',
    still_progress           = 'The run',
    still_thermometer        = 'Thermometer',

    -- the drip
    still_drip               = 'The drip',
    still_drip_none          = 'Nothing running',
    still_drip_thin          = 'Thin and quick, bluish, with a sharp sting',
    still_drip_clear         = 'Clear and steady, with a warm gold glint',
    still_drip_oily          = 'Slow, cloudy and oily',

    -- the fire
    still_fire               = 'The fire',
    still_fire_cold          = 'Too cold',
    still_fire_good          = 'Good',
    still_fire_over          = 'Scorching',
    still_fire_wait          = 'Waiting for the first stoke',
    still_fire_help          = 'Keep the fire in the green band and the run goes faster. Too hot and it scorches the spirit.',
    still_gust               = 'A gust of wind!',
    still_speed              = '%s× as fast',

    -- the spout
    still_spout              = 'The spout',
    still_spout_jug          = 'The jug (keep)',
    still_spout_pail         = 'The slop pail (throw away)',

    -- keys shown on screen
    still_key_stoke          = 'E / Space: stoke the fire',
    still_key_spout          = 'Q / Tab: swing the spout',
    still_key_close          = 'Esc / Backspace: close',

    -- buttons
    still_make               = 'Make',
    still_make_x             = 'Make ×%s',
    still_cancel             = 'Cancel',
    still_stock              = 'Stock the cellar',
    still_take               = 'Take',
    still_take_all           = 'Take all',
    still_put                = 'Put',
    still_put_all            = 'Put all',
    still_close              = 'Close',

    -- times
    still_time_s             = '%ss',
    still_time_ms            = '%sm %ss',
    still_time_hm            = '%sh %sm',

    -- messages
    still_disabled           = 'The stills are shut',
    still_not_near           = 'You are not at a still',
    still_too_far            = 'You walked away from the still',
    still_busy               = 'One thing at a time',
    still_failed             = 'That did not work. Try again.',
    still_not_your_job       = 'You do not know how to make that',
    still_unknown_recipe     = 'That recipe no longer exists',
    still_too_many           = 'The still already has %s orders',
    still_missing            = 'Missing from the cellar: %s',
    still_ingredient         = '%s %s',
    still_order_placed       = '%s %s on the still, ready in %s',
    still_order_ready        = '%s %s ready in your cellar at %s',
    still_order_ready_extra  = '%s %s ready in your cellar at %s (%s extra for a clean run)',
    still_cellar_full        = 'The cellar is full',
    still_ready_no_room      = 'An order is ready but your cellar is full. Make room and it goes in.',
    still_cancelled          = 'Cancelled. The ingredients are back in the cellar.',
    still_cancel_late        = 'That one is already on the still and cannot be stopped',
    still_bags_full          = 'You cannot carry that much',
    still_not_in_bags        = 'You are not carrying that',
    still_not_in_cellar      = 'That is not in the cellar',
    still_not_for_still      = 'The still has no use for that',
    still_stuck              = 'Could not move: %s',
    still_stored             = 'Put %s %s in the cellar',
    still_taken              = 'Took %s %s',
    still_stocked            = 'Stocked the cellar: %s items',
    still_stocked_full       = 'Stocked %s items. The cellar is full.',
    still_stocked_but        = 'Stocked %s items. Could not move: %s',
    still_nothing_to_stock   = 'You carry nothing for the still',
}
