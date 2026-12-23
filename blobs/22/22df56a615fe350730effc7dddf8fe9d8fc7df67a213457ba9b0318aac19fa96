-- ============================================================================
--  Poggy Police & Witnesses: the witness engine.
--  How witnesses behave everywhere, the places they know, the NPC posse and
--  the built-in jail. Each crime event (who might see it, what the law is
--  told) is made in the designer, not here.
--  Names match Witnesses 1.x where the setting means the same thing.
-- ============================================================================

Config = Config or {}

Config.Witnesses = {
    -- The witness engine. Off: no witnesses, no alerts from crimes, no NPC
    -- posse. (It also stays off while Witnesses 1.x, poggy_witnesses, runs.)
    Enabled = true,

    -- The most witnesses one crime can have, whatever an event asks for (1 to 5).
    MaxActiveWitnesses = 3,

    -- Seconds the suspect's game has to say who saw the crime. No answer in
    -- time counts as "the witness got away" (see each event's "if the
    -- suspect leaves" setting).
    HostAnswerSeconds = 15,

    -- Seconds after which a witness who has neither reported nor been
    -- silenced is settled by the event's "if the suspect leaves" setting.
    WitnessTimeout = 180,

    -- How far (m) a point a player's game sends may be from where the server
    -- sees that player. Anything further is refused.
    ProposalDistance = 40.0,

    -- How close (m) a player must be to a witness to bribe them.
    BribeDistance = 5.0,

    -- How close (m) a player must be to a witness to scare them quiet.
    IntimidateDistance = 12.0,

    -- How far (m) a player may stand outside an event's zone and still count
    -- as inside (the server and the game see a moving player a little apart).
    ZoneTolerance = 5.0,

    -- A crime reported with a place but no suspect: the nearest player within
    -- this many metres runs its witnesses. Nobody that close: no witnesses.
    HostSearchRadius = 150.0,

    -- Reports of the same event this close together (m) and this soon after
    -- each other (seconds) become one call, whose area gets smaller.
    Merge = { Distance = 50.0, Seconds = 45 },

    -- How long a report takes to reach the law after a witness makes it, for
    -- events whose alert delay is "event". instant: at once. messenger and
    -- telegraph: a random wait between the two numbers (seconds).
    Reports = {
        Delay = "instant",
        Messenger = { 20, 45 },
        Telegraph = { 60, 120 },
    },

    -- Alerts sent "by telegram" wait at the nearest telegraph office below
    -- until a lawman comes within Radius (m) of it, or types the command
    -- there. They are thrown away after KeepMinutes.
    Telegrams = {
        Radius = 12.0,
        KeepMinutes = 30,
        Command = "telegrams",
    },

    -- Also alert players who hold a job but are not wearing it right now
    -- (multi-job servers). Off: only the job they wear counts.
    AlertHeldJobs = false,

    -- Stop the game's own witnesses and lawmen from reporting crimes, every
    -- frame, so they never fight this script's witnesses.
    SuppressNativeLaw = true,

    -- Players can be the victims of crimes witnesses notice (they are never
    -- witnesses themselves).
    AllowPlayersAsVictims = true,

    -- Crimes the game detects (shooting, fighting, ...) count only inside the
    -- Towns below.
    EnforceTownLimits = true,

    -- Crimes the game detects never count inside the Blacklisted areas below.
    EnforceBlacklistTowns = true,

    -- The towns: an event can be limited to some of them, alerts say "in" or
    -- "near" one, and the posse picks its lawmen by town.
    Towns = {
        { name = "Saint Denis",     coords = vector3(2610.13, -1196.84, 53.33),  detectionRadius = 450.0, enabled = true },
        { name = "Rhodes",          coords = vector3(1337.33, -1263.98, 77.64),  detectionRadius = 240.0, enabled = true },
        { name = "Annesburg",       coords = vector3(2883.7, 1352.5, 61.91),     detectionRadius = 170.0, enabled = true },
        { name = "Valentine",       coords = vector3(-302.08, 750.93, 118.0),    detectionRadius = 290.0, enabled = true },
        { name = "Emerald Ranch",   coords = vector3(1419.21, 329.99, 88.49),    detectionRadius = 190.0, enabled = true },
        { name = "Strawberry",      coords = vector3(-1793.61, -414.31, 152.76), detectionRadius = 180.0, enabled = true },
        { name = "Blackwater",      coords = vector3(-859.48, -1330.21, 43.41),  detectionRadius = 220.0, enabled = true },
        { name = "Tumbleweed",      coords = vector3(-5500.97, -2947.17, -1.54), detectionRadius = 180.0, enabled = true },
        { name = "Armadillo",       coords = vector3(-3663.32, -2595.45, -10.08), detectionRadius = 170.0, enabled = true },
        { name = "Colter",          coords = vector3(-1329.25, 2443.97, 300.57), detectionRadius = 150.0, enabled = true },
        { name = "Thieves Landing", coords = vector3(-1420.86, -2306.92, 43.06), detectionRadius = 80.0,  enabled = true },
    },

    -- Areas where crimes the game detects never count.
    BlacklistedTowns = {
        { name = "Sisika Penitentiary", coords = vector3(3232.98, -626.49, 43.45), detectionRadius = 350.0, enabled = true },
        { name = "Van Horn",            coords = vector3(2979.23, 499.11, 45.83),  detectionRadius = 140.0, enabled = true },
        { name = "Wapiti",              coords = vector3(453.97, 2229.16, 247.22), detectionRadius = 100.0, enabled = true },
    },

    -- Telegraph and law offices: where "telegraph" witnesses walk to report,
    -- and where telegram alerts wait. Check the spots in game on your map.
    TelegraphOffices = {
        { name = "Valentine",   coords = vector3(-278.42, 805.29, 119.38),   enabled = true },
        { name = "Rhodes",      coords = vector3(1361.02, -1302.47, 77.77),  enabled = true },
        { name = "Saint Denis", coords = vector3(2494.13, -1304.61, 48.95),  enabled = true },
        { name = "Blackwater",  coords = vector3(-757.05, -1269.35, 44.04),  enabled = true },
        { name = "Strawberry",  coords = vector3(-1807.93, -350.22, 164.66), enabled = true },
        { name = "Annesburg",   coords = vector3(2906.36, 1315.04, 44.94),   enabled = true },
        { name = "Tumbleweed",  coords = vector3(-5527.49, -2928.37, -1.36), enabled = true },
        { name = "Armadillo",   coords = vector3(-3622.93, -2600.53, -13.34), enabled = true },
    },

    -- Ped models that are never witnesses (lawmen, guards, bounty targets,
    -- your job NPCs).
    BlacklistNPCs = {
        "cs_captainmonroe", "a_m_m_armtownfolk_01", "MP_U_M_M_LBT_COACHDRIVER_01", "cs_pinkertongoon",
        "cs_sheriffowens", "MP_U_M_M_ARMSHERIFF_01", "cs_valsheriff", "cs_bwsheriff", "cs_rhodes_sheriff",
        "cs_strsheriff_01", "a_m_m_jamesonguard_01", "MP_S_M_M_CornwallGuard_01", "s_m_m_orpguard_01",
        "s_m_m_skpguard_01", "cs_mp_bountyhunter", "g_m_m_bountyhunters_01", "cs_dutch", "cs_micahbell",
        "cs_billwilliamson", "cs_charlessmith", "cs_johnmarston", "cs_hoseamatthews", "cs_kieran",
        "cs_javierescuella", "cs_josiahtrelawny", "cs_reverendswanson", "cs_colmodriscoll", "cs_edgarross",
        "cs_mp_travellingsaleswoman", "mp_fm_knownbounty_informants_females_01",
        "mp_fm_knownbounty_informants_males_01", "mp_u_f_m_legendarybounty_03", "mp_u_f_m_bountytarget_001",
        "mp_u_f_m_bountytarget_002", "mp_u_f_m_bountytarget_003", "mp_u_f_m_bountytarget_004",
        "mp_u_f_m_bountytarget_005", "mp_u_f_m_bountytarget_006", "mp_u_f_m_bountytarget_007",
        "mp_u_f_m_bountytarget_008", "mp_u_f_m_bountytarget_009", "mp_u_f_m_bountytarget_010",
        "mp_u_f_m_bountytarget_011", "mp_u_m_m_bountyinjuredman_01", "mp_fm_bounty_horde_law_01",
        "mp_u_m_m_legendarybounty_08", "mp_u_m_m_legendarybounty_09", "mp_u_f_m_legendarybounty_001",
        "mp_u_f_m_legendarybounty_002", "g_m_m_unibanditos_01", "re_street_fight_males_01",
        "S_M_M_AmbientSDPolice_01", "CS_MARSHALL_THURWELL", "CS_MP_MARSHALL_DAVIES", "S_M_M_AmbientBlWPolice_01",
        "U_M_O_BlWPoliceChief_01", "U_M_M_ValSheriff_01", "s_m_m_bankclerk_01", "mp_u_m_m_animalpoacher_01",
        "mp_u_m_m_animalpoacher_02", "mp_u_m_m_animalpoacher_03", "mp_u_m_m_animalpoacher_04",
        "mp_u_m_m_animalpoacher_05", "MP_G_M_M_ANIMALPOACHERS_01", "mp_fm_track_sd_lawman_01",
        "u_m_m_sdpolicechief_01", "cs_rhodeputy_01", "cs_rhodeputy_02", "u_m_m_rhdsheriff_01",
        "mp_u_m_m_lawcamp_lawman_02", "u_m_m_rhdbackupdeputy_02", "mp_u_m_m_lawcamp_lawman_01",
        "a_m_m_valdeputyresident_01", "cs_valdeputy_01", "s_m_m_valdeputy_01", "a_m_m_strdeputyresident_01",
        "cs_strdeputy_01", "cs_strdeputy_02", "cs_mp_sherifffreeman", "MP_S_M_M_PinLaw_01", "s_m_m_pinlaw_01",
        "a_m_m_armdeputyresident_01", "s_m_m_tumdeputies_01", "MP_RESCUE_COLTER_MALES_01",
        "MP_G_M_M_BOUNTYHUNTERS_01", "u_m_m_unibountyhunter_01", "u_m_m_unibountyhunter_02", "A_M_M_DELIVERYTRAVELERS_COOL_01",
        "A_F_M_BiVFancyTravellers_01", "CS_AberdeenPigFarmer", "MP_ASN_BRAITHWAITEMANOR_MALES_03",
        "U_M_M_HtlForeman_01", "U_M_O_BHT_DOCWORMWOOD", "A_M_M_RkrFancyTravellers_01", "CS_SDSALOONDRUNK_01",
        "A_M_M_RANCHER_01", "mp_chu_kid_armadillo_males_01", "A_M_M_BLWObeseMen_01", "A_M_M_BtcHillbilly_01",
        "mp_chu_kid_tumbleweed_males_01", "A_M_M_NbxDockWorkers_01", "S_M_Y_Army_01", "mp_u_m_m_lbt_accomplice_01",
        "A_M_M_RHDDEPUTYRESIDENT_01", "A_M_M_FARMTRAVELERS_WARM_01", "A_M_M_BTCObeseMen_01",
        "A_F_M_BTCObeseWomen_01", "RE_INJUREDRIDER_MALES_01", "CS_JAMIE", "G_M_M_UNILANGSTONBOYS_01",
        "MES_FINALE2_MALES_01", "CS_SUNWORSHIPPER", "S_F_M_BwmWorker_01", "G_F_M_UNIDUSTER_01",
        "MSP_BOUNTYHUNTER1_FEMALES_01", "A_F_M_VhtProstitute_01", "mp_re_kidnapped_females_01",
        "RE_KIDNAPPEDVICTIM_FEMALES_01", "A_F_O_WAPTOWNFOLK_01", "A_F_M_ValProstitute_01", "A_M_M_SkpPrisoner_01",
        "A_M_M_SkpPrisonLine_01", "CS_Mickey", "CS_Meredith", "CS_Magnifico", "CS_GermanSon",
        "A_M_M_HUNTERTRAVELERS_WARM_01", "mp_g_m_m_uniinbred_01", "mp_g_m_m_unibanditos_01", "A_M_M_WapWarriors_01",
        "G_M_M_UniInbred_01", "G_M_M_UniDuster_04", "A_M_M_huntertravelers_cool_01", "A_M_M_GriSurvivalist_01",
        "A_M_M_MOONSHINERS_01", "A_M_M_BynFancyDRIVERS_01", "A_M_M_BynRoughTravellers_01", "G_M_M_UniMountainMen_01",
        "mp_g_m_m_unimountainmen_01", "A_M_M_RhdTownfolk_02", "G_M_M_UNIDUSTER_05", "G_M_O_UniExConfeds_01",
        "G_M_M_UniCriminals_02", "G_M_M_UniCriminals_01", "G_M_Y_UniExConfeds_01", "G_M_Y_UNIEXCONFEDS_02",
        "A_M_M_UniCoachGuards_01", "S_M_M_ValBankGuards_01", "S_M_M_UniTrainGuards_01", "S_M_M_Army_01",
        "S_M_M_MARSHALLSRURAL_01", "S_M_M_FussarHenchman_01",
    },

    -- Weapons that do not count as threatening when aimed (tools, lanterns).
    NonThreateningAimItems = {
        "WEAPON_LASSO",
        "WEAPON_LASSO_REINFORCED",
        "WEAPON_KIT_CAMERA",
        "WEAPON_KIT_CAMERA_ADVANCED",
        "WEAPON_KIT_BINOCULARS",
        "WEAPON_KIT_BINOCULARS_IMPROVED",
        "WEAPON_MELEE_LANTERN",
        "WEAPON_MELEE_DAVY_LANTERN",
        "WEAPON_MELEE_LANTERN_ELECTRIC",
        "WEAPON_MELEE_LANTERN_HALLOWEEN",
        "WEAPON_MELEE_TORCH",
        "WEAPON_FISHINGROD",
        "WEAPON_KIT_METAL_DETECTOR",
    },

    -- Animals (model names) whose killing counts as poaching, for poaching
    -- events that do not list their own.
    PoachingAnimals = {
        "a_c_buffalo_01",
        "a_c_buffalo_tatanka_01",
        "a_c_eagle_01",
        "a_c_moose_01",
        "a_c_panther_01",
    },

    -- The command that opens the event designer (ACE poggy_police.designer).
    DesignerCommand = "witnessdesigner",

    -- The NPC posse: lawmen who ride out when a witness reports a crime whose
    -- event says so, and no player lawman is on duty. Off by default.
    LawResponse = {
        -- Master switch for the posse.
        Enabled = false,
        -- Print the posse's decisions to the server console.
        Debug = false,
        -- Milliseconds between the report and the posse setting out.
        ResponseTime = 8000,
        -- Milliseconds the posse hunts before it gives up.
        Duration = 300000,
        -- How far away (m) the posse appears.
        SpawnDistance = 80.0,
        -- How far (m) the wanted player must get from every lawman to escape.
        DespawnDistance = 100.0,
        -- Show the lawmen on the wanted player's map.
        EnableBlips = true,
        -- The lawmen's blip.
        BlipSprite = "blip_ambient_law",
        -- The size of that blip.
        BlipScale = 1.2,
        -- The posse rides only when no player lawman is on duty.
        PlayerLEOPriority = true,
        -- The wanted player can put their hands up and be arrested.
        AllowSurrender = true,
        -- How close (m) a lawman must be to a surrendered player to arrest them.
        ArrestDistance = 3.5,
        -- Seconds a surrendered player may stand with a lawman at arm's length
        -- before the server arrests them itself (their game usually asks first).
        ArrestWaitSeconds = 8,
        -- Seconds the lawmen take to let a player go with a warning when no jail
        -- can take them.
        ReleaseSeconds = 30,
        -- Seconds the lawmen get to ride off out of sight before whatever is
        -- left of the posse is removed.
        DespawnTimeout = 30,
        -- How far (m) a surrendered player may move before it counts as running.
        SurrenderMovementTolerance = 2.0,
        -- Minutes in jail after an arrest, by the event's severity.
        JailTime = { LOW = 10, MEDIUM = 20, HIGH = 30 },
        -- Optional: a line of Lua that jails the player, for a jail script with
        -- a server export. These names can be used in it as they are: src,
        -- charId, timeInSeconds, minutes, reason. Leave "" to use the built-in
        -- jail below (when it is on) or to let the arrest stand on its own.
        -- Example: "exports.my_jail:JailPlayer(src, timeInSeconds, reason)"
        JailExportCall = "",
        -- Horses the mounted lawmen ride.
        HorseModels = {
            "A_C_HORSE_TENNESSEEWALKER_BLACKRABICANO",
            "a_c_horse_americanstandardbred_black",
            "a_c_horse_missourifoxtrotter_blueroan",
            "a_c_horse_mustang_grullodun",
        },
        -- Weapons the lawmen carry.
        Weapons = {
            "WEAPON_SHOTGUN_PUMP",
            "WEAPON_SNIPERRIFLE_CARCANO",
            "WEAPON_SHOTGUN_DOUBLEBARREL",
            "WEAPON_PISTOL_M1899",
        },
        -- A headshot does not kill a lawman outright: it counts as an ordinary hit.
        NoHeadshotKills = true,
        -- The lawmen's health, times a townsman's (2.0: twice the hits to put one down).
        OfficerHealth = 2.0,
        -- The lawmen's shots hurt this many times as much (1.4: 40% more).
        OfficerDamage = 1.4,
        -- Lawmen used when a town's model does not load (both sides read this).
        FallbackModels = {
            "s_m_m_dispatchlawrural_01",
            "s_m_m_ambientlawrural_01",
            "s_m_m_ambientsdpolice_01",
        },
        -- The posse by the event's severity: its size, how hard it fights,
        -- how many ride, and the chance (%) it rides at all.
        ResponseTypes = {
            LOW    = { MinOfficers = 2, MaxOfficers = 3, Aggressiveness = 1, MountedPercent = 25, Probability = 100 },
            MEDIUM = { MinOfficers = 3, MaxOfficers = 5, Aggressiveness = 3, MountedPercent = 50, Probability = 100 },
            HIGH   = { MinOfficers = 5, MaxOfficers = 6, Aggressiveness = 5, MountedPercent = 75, Probability = 100 },
        },
        -- The built-in jail at Sisika Penitentiary, used after an NPC arrest
        -- when the jail call above is empty. Off, so it never fights a jail
        -- script you already run.
        BuiltinJail = {
            -- Use the built-in jail.
            Enabled = false,
            -- "online": time counts only while the prisoner plays.
            -- "always": time counts while they are offline too.
            TimeCounts = "online",
            -- The middle of the prison grounds.
            Center = vector3(3339.23, -670.12, 45.83),
            -- How far (m) the grounds reach from the middle.
            Radius = 70.0,
            -- Where a prisoner is put.
            Spawn = vector3(3339.07, -669.41, 45.83),
            -- The way they face there.
            SpawnHeading = 194.42,
            -- Where they are let out.
            Release = vector3(2948.23, -1234.47, 42.48),
            -- The way they face there.
            ReleaseHeading = 95.39,
            -- Put prisoners in the prison uniform (their own clothes come back on release).
            Outfit = true,
            -- The longest sentence, in minutes.
            MaxMinutes = 240,
            -- Getting far enough past the walls is an escape. Off: they are brought back.
            AllowEscape = false,
            -- How far (m) past the grounds counts as escaped.
            EscapeDistance = 30.0,
            -- Alert the law when someone escapes.
            EscapeAlert = true,
            -- A command run on the prisoner's game to put their own clothes back
            -- on release, only when poggy_core cannot reload them itself. Empty: none.
            RestoreCommand = "",
            -- How often (seconds) the server checks that prisoners are inside.
            CheckSeconds = 5,
            -- How far (m) past the grounds before the server brings a prisoner back itself.
            ReturnMargin = 15.0,
            -- The staff command that jails (no slash). Empty: /jail, or
            -- /witnessjail when another police script with its own /jail is
            -- on the server.
            JailCommand = "",
            -- The staff command that releases (no slash). Empty: /unjail, or
            -- /witnessunjail when another police script is on the server.
            UnjailCommand = "",
        },
    },

    -- The posse's lawmen by town. The key must match a name in Towns exactly.
    TownLawModels = {
        ["Saint Denis"] = { "mp_fm_track_sd_lawman_01", "s_m_m_ambientsdpolice_01", "u_m_m_sdpolicechief_01" },
        ["Rhodes"] = { "cs_rhodeputy_01", "cs_rhodeputy_02", "u_m_m_rhdsheriff_01", "mp_u_m_m_lawcamp_lawman_02", "u_m_m_rhdbackupdeputy_02" },
        ["Annesburg"] = { "mp_u_m_m_lawcamp_lawman_01", "mp_u_m_m_lawcamp_lawman_02", "a_m_m_valdeputyresident_01", "cs_valsheriff" },
        ["Valentine"] = { "cs_valdeputy_01", "cs_valsheriff", "s_m_m_valdeputy_01", "u_m_m_valsheriff_01" },
        ["Emerald Ranch"] = { "cs_rhodeputy_01", "cs_rhodeputy_02", "u_m_m_rhdsheriff_01", "cs_valdeputy_01", "s_m_m_valdeputy_01" },
        ["Strawberry"] = { "cs_strsheriff_01", "a_m_m_strdeputyresident_01", "cs_strdeputy_01", "cs_strdeputy_02" },
        ["Blackwater"] = { "cs_mp_sherifffreeman", "MP_S_M_M_PinLaw_01", "cs_pinkertongoon", "s_m_m_pinlaw_01" },
        ["Tumbleweed"] = { "a_m_m_armdeputyresident_01", "MP_U_M_M_ARMSHERIFF_01", "s_m_m_tumdeputies_01" },
        ["Armadillo"] = { "a_m_m_armdeputyresident_01", "MP_U_M_M_ARMSHERIFF_01", "s_m_m_tumdeputies_01" },
        ["Colter"] = { "MP_RESCUE_COLTER_MALES_01", "g_m_m_bountyhunters_01", "u_m_m_unibountyhunter_01", "u_m_m_unibountyhunter_02" },
        ["Thieves Landing"] = { "cs_mp_sherifffreeman", "MP_S_M_M_PinLaw_01", "cs_pinkertongoon", "s_m_m_pinlaw_01" },
    },

    -- The posse's lawmen outside the towns.
    DefaultLawModels = {
        "MP_RESCUE_COLTER_MALES_01",
        "g_m_m_bountyhunters_01",
        "MP_G_M_M_BOUNTYHUNTERS_01",
        "u_m_m_unibountyhunter_01",
        "u_m_m_unibountyhunter_02",
        "mp_fm_bounty_horde_law_01",
    },

    -- Settings only the players' games read (how witnesses move and look).
    Client = {
        -- Print the witness engine's decisions to the F8 console.
        Debug = false,
        -- Witnesses shout and plead out loud.
        Speech = true,
        -- Show a blip on each witness, coloured by how close they are to the law.
        WitnessBlips = true,
        -- The witness blip.
        WitnessBlipSprite = "blip_ambient_eyewitness",
        -- The size of the witness blip.
        WitnessBlipScale = 0.9,
        -- Milliseconds a witness turns toward the crime before running.
        ReactionDelay = 1200,
        -- How far (m) a witness must get from the suspect before reporting.
        RequiredDistance = 20.0,
        -- Seconds a witness must stay away before the report counts.
        ReportGracePeriod = 8,
        -- A witness this many times Required distance away reports at once.
        ForcedReportMultiplier = 2.0,
        -- Seconds before a witness who cannot get away gives up.
        MaxEscapeTime = 120,
        -- Seconds a "telegraph" witness may take to reach the office.
        TelegraphMaxTime = 300,
        -- Tell the suspect "Someone saw what you did!".
        SuspectNotices = true,
        -- Townsfolk other scripts placed (shopkeepers, job NPCs) are never witnesses.
        IgnoreScriptPeds = true,
        -- How witnesses react after the first turn, in parts: they run, they
        -- cower (and report once the suspect has gone), or they put their hands
        -- up (only when the suspect is armed).
        Temperament = { flee = 60, cower = 25, handsup = 15 },
        -- Seconds before a player's game proposes the same event again (a zone
        -- or a detected crime). The server has its own limits as well.
        ProposeGap = 5,
        -- The most proposals a player's game sends in a minute (the server
        -- refuses more than 10).
        ProposalsPerMinute = 10,
        -- Seconds a player must keep a gun on a witness who can see them before
        -- the server rolls the event's intimidation chance.
        IntimidateSeconds = 3,
        -- How close (m) a player stands to a witness for the bribe prompt. Keep
        -- it below Bribe distance above, which the server checks.
        BribeDistance = 3.5,
        -- How close (m) a player aims at a witness to scare them. Keep it below
        -- Intimidate distance above, which the server checks.
        IntimidateDistance = 8.0,
        -- The key for "Pay to forget" (a control name).
        BribeControl = "INPUT_INTERACT_OPTION1",
        -- Alerts that ask for a route draw one on the lawman's map.
        AlertRoutes = true,
        -- Alert blips that wait until the lawman arrives stay until then.
        PersistentBlips = true,
        -- How close (m) a lawman must come to clear a blip that waits for him.
        PersistentClearDistance = 25.0,
        -- The size of the blip in the middle of an alert's area.
        AlertBlipScale = 0.8,
        -- How loud the cards' sounds play, a lawman's alert and a caller's
        -- "Word sent" (0 silent, 1 full).
        AlertVolume = 0.4,
        -- The game's own chime with an alert, as { "sound name", "sound set" },
        -- on top of the page's sound. false: the page's sound only.
        AlertFrontendSound = false,
        -- Milliseconds between witness checks while any witness is running.
        CheckInterval = 250,
        -- The most townsfolk looked at for one crime (nearest first).
        MaxCandidates = 24,
        -- Milliseconds between checks of the player's weapon and aim for the
        -- shooting and threatening detectors. Shots are watched for all the
        -- time a weapon is in hand, whatever this is.
        ArmedTick = 250,
        -- Milliseconds between zone checks.
        ZoneTick = 500,
        -- Zones further away than this (m) are not checked at all.
        ZonePrefilter = 150.0,
    },
}
