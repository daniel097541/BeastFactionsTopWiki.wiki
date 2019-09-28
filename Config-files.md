# Main config
```yaml
debug: false ##debug mode, dont touch this
my-sql-mode: false  ## mysql mode
Instant-Top-DESCRIPTION: Instant top will make every change appear instantly in the top, this means that the top will be always updated!
Instant-Top-WARNING: Instant top is a feature that will increase seriously the cpu ussage of the plugin! Dont use it if you dont have a good CPU!
use-instant-top: false ## instant mode, the top will instantly show changes WARNING could cause lag
Command:
  Messages:
    no-permission-message: '&cYou dont have permission to perform this action!'
  Reload:
    format: '&eReload the top: &7/ftop reload'
    success-message: '&eThe top was correctly reloaded!'
  Deep-Calculate:
    format: '&eCalculate the top from scratch: &7/ftop deepcalculate'
    chunks-per-second: 3
    calculation-in-progress: '&eThere is a calculation of the top already running!'
    success-message: '&eThe deep calculation of the top started!'
    broadcast-calculation-end: true
    broadcast-calculation-end-message: '&dThe top was recalculated from scratch!'
  Version:
    message: '&eThis server is running beast factions top &b{version}'
Messages:
  header-message: '&7<<<<<<<<<< &dBeast &bFactions &dTop &ePage: &8{page} &7>>>>>>>>>>'
  top-slot: '     &7{position} &8- &b{faction_name} &a$ &7{total_value}'
  previous-page-button: <<<
  next-page-button: '>>>'
  previous-page-popup: '&ePrevious page'
  next-page-popup: '&eNext page'
  footer-message: '&d{previous_page_button}                  &d{next_page_button}'
  top-info-of-faction: "&7<<<<<<<<<<<<< &eTop details of: &b{faction_name} &7>>>>>>>>>>>>>\n\
    \n  &7- &bTotal balance of players: &a$ &e{total_balance} \n\n           &7 -\
    \ &eRichest player: &7{richest_player}\n\n  &7- &bTotal koth wins: &a$ &e{total_koth_wins}\
    \ \n\n           &7 - &eKoth wins: &7{koth_wins}\n\n  &7- &bTotal spawners value:\
    \ &a$ &e{total_spawners} \n\n           &7 - &eZombie Spawners amount: &7{ZOMBIE_SPAWNERS}\n\
    \           &7 - &eSkeleton Spawners amount: &7{SKELETON_SPAWNERS}\n         \
    \  &7 - &eVillager Spawners amount: &7{VILLAGER_SPAWNERS}\n           &7 - &eIronGolem\
    \ Spawners amount: &7{IRON_GOLEM_SPAWNERS}\n           &7 - &eZombie Pigman Spawners\
    \ amount: &7{PIG_ZOMBIE_SPAWNERS}\n           &7 - &eBlaze Spawners amount: &7{BLAZE_SPAWNERS}\n\
    \           &7 - &eEnderman Spawners amount: &7{ENDERMAN_SPAWNERS}\n         \
    \  &7 - &eWitch Spawners amount: &7{WITCH_SPAWNERS}\n           &7 - &eCave Spider\
    \ Spawners amount: &7{CAVE_SPIDER_SPAWNERS}\n           &7 - &eSlime Spawners\
    \ amount: &7{SLIME_SPAWNERS}\n           &7 - &eCreeper Spawners amount: &7{CREEPER_SPAWNERS}\n\
    \n  &7- &bTotal Blocks value: &a$ &e{total_blocks} \n\n           &7 - &eChests\
    \ amount: &7{CHEST}\n           &7 - &eDispensers amount: &7{DISPENSER}\n    \
    \       &7 - &eDiamond Blocks amountt: &7{DIAMOND_BLOCK}\n\n"
my-sql-host: host
my-sql-port: 3306
my-sql-database: databasename
my-sql-user: user
my-sql-password: password

```


# Prices config

```yaml
Settings:
  count-players-money-in-top: true ## show players money in top
  count-koth-wins-in-top: true ## count koth wins
  price-per-koth-win: 10000 ## price assigned to every koth win
Prices:
  Spawners:
    ZOMBIE: 10000
    CREEPER: 10000
    VILLAGER: 10000
    IRON_GOLEM: 10000
    PIG_ZOMBIE: 10000
    SKELETON: 10000
    BLAZE: 10000
    ENDERMAN: 10000
    WITCH: 10000
    CAVE_SPIDER: 10000
    SLIME: 10000
  Block-States:
    CHEST: 100
    DISPENSER: 100
    HOPPER: 10000
  Blocks:
    dont-register-blocks-info: This feature allows you to not register blocks and do only register block states, blocks are harder to get from chunks and will cause the plugin to be slower while making calculations!
    dont-register-blocks: true
    DIAMOND_BLOCK: 10000

```