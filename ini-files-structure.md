Riot files are split into a few types, the ones that are interesting for hudEdit are:

#### List files
List files contain information about which [[elements containing files|ini-files-elements]] to load into currently selected schema. Each of the line responds to a file located under `.../hud/elements/*.ini`
##### List files are located under
    <RiotArchive>/data/menu/hud/
##### Example files
    .../hud/elementlistnormal.ini
Is a file that's responsible for elements to be loaded in most game cases, when hud is not flipped. It contains:

    CenterHUD_Buffs.ini
    CenterHUD_PositioningDummies.ini
    CenterHUD_HealthBar.ini
    CenterHUD_PARBar.ini
    CenterHUD_AbilitiesSpellPassive.ini
    CenterHUD_AbilitiesSpell0.ini
    CenterHUD_AbilitiesSpell1.ini
    CenterHUD_AbilitiesSpell2.ini
    CenterHUD_AbilitiesSpell3.ini
    CenterHUD_AbilitiesSpellSummoner0.ini
    CenterHUD_AbilitiesSpellSummoner1.ini
    CenterHUD_AbilitiesSpellRecall.ini
    CenterHUD_AbilitiesPipBars.ini
    CenterHUD_BG.ini
    CenterHUD_LevelUPBar.ini
    TargetBar_Frame_Portrait.ini
    TargetBar_HealthBar.ini
    TargetBar_PARBar.ini
    TargetBar_Stats.ini
    TargetBar_Items.ini
    TargetBar_Buffs.ini
    MinimapRight.ini
    ChampionLeft.ini
    ChampionLeft_Stats.ini
    TitanBar.ini
    TitanBarDominion.ini
    TeamFrames.ini
    EvolutionBar.ini
    MessageBox.ini
    LossOfControlUI.ini
    LossOfControlUI_AbilityOverlay.ini
    VisionSlot.ini
    SRTimers.ini