# HoloMines 1.1.1

Install one copy of the JAR in plugins and restart. Back up the existing data directory before upgrading. Keep WorldGuard and its dependencies for linked regions. New installs without WorldGuard use local protection. On Folia keep each mine within one execution region and use built-in selection. Boss bars are disabled there.

## Create and run

With holomines.admin select two corners using /hm pos1 and /hm pos2, then /hm create Aurora. Review the mix and protections in /hm edit Aurora. Stand outside and run /hm exit Aurora to set a safe exit. Check /hm diagnose Aurora.

    /hm set Aurora seconds 60
    /hm set Aurora threshold 20
    /hm auto Aurora
    /hm confirm Aurora

The first fill starts the timer. The threshold only triggers a warning when chat is enabled. A depleted mine waits for the timer. Unloaded chunks, unsafe exits and server load may delay refills.

## Edit the display

Click a row in /hm line Aurora list to edit it. Hidden conditional rows also count. A mine can have 20 lines of up to 96 characters each. Use & for colors.

    /hm line Aurora add &bWelcome to {name}
    /hm line Aurora insert 2 &7Level {level}
    /hm line Aurora set 2 &eProgress {mined}
    /hm line Aurora move 2 4
    /hm line Aurora remove 4
    /hm line Aurora reset

Reset restores the default layout. Available variables

    {title} {blocks} {bar} {status} {hours} {event} {next} {evolution}
    {reward} {name} {left} {total} {percent} {time} {mined} {resets} {level}

## Events and rewards

    /hm hours Aurora 8-22
    /hm hours Aurora off
    /hm schedule Aurora add 18:00 15 5 Diamond rush
    /hm schedule Aurora list
    /hm schedule Aurora remove 18:00
    /hm event Aurora 5 Gold rush
    /hm event Aurora 0
    /hm evolve Aurora on
    /hm reward Aurora 100 5
    /hm reward Aurora off

Times use the server time zone. The daily event above lasts 15 minutes and adds five percentage points to the target material during refills. Manual events take priority. Evolution adds one point per thousand blocks up to five. The example pays five XP per hundred eligible survival blocks per player in that mine. Each position counts once per fill. Editing the rule resets partial progress. Rewards are off by default.

Plugins may listen for com.joao.holomines.MineSignal. For mine signals, count tracks the whole mine. For reset signals, player is null and count tracks fills.

For backups, stop the server and copy the entire HoloMines directory. SQLite uses WAL and may create data.db-wal and data.db-shm. Allow a normal shutdown to finish pending writes.
