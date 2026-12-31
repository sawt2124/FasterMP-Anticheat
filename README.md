# FasterMP Anticheat (Beta, not final.)

A server-authoritative AC resource for FasterMP (build 215+)
- Current Detections:
- Teleporting
- Speed (On-foot and Vehicle)
-Fly/Noclip
- godmode (checks for health decrease rather than the original FasterMP detection which is easily bypassable)
- one shot kills
- Weapon Spoofing
- Infinite Ammo
- + More (check line 34)

Built and tested against Kerosene and VISE (modified to run on FasterMP), 
this ac catches multiple exploits on the server-side and punishes them with a modifiable 
framework you can customise.

!! Everything below is Documentation created with Artificial Intelligence. !!

```
resources/anticheat/
  resource.toml
  server.luau    -- all detection, all authority
  client.luau    -- ammo/vehicle hints + revert/freeze execution
  data/          -- created at runtime: mode.txt, settings.json,
                    exemptions.json, offenses.json
```

Install by dropping the folder into the server's `resources/` directory and
starting the server (or `refresh` + `start anticheat` in the console).

---

## Detections

| Cheat | Signal (all server-side) | Response |
| --- | --- | --- |
| Teleport (waypoint/gun/locations) | one position sample covering more ground than possible (130 m + lag headroom) | rubber-band to the last good position + **freeze 3 s** + strike |
| Foot superspeed / noclip | sustained >15 m/s (~54 km/h) for 1 s | rubber-band to where the overspeed began + **hold 2 s** + strike |
| Flying / hover / super-jump spam | 3 s of rising air time per 20 s, or 25 m/s straight up for 0.6 s (on foot) | rubber-band to the takeoff point + hold + strike |
| Vehicle speed multipliers (25x engine…) | **impossible acceleration**: >25 m/s² sustained 0.5 s, or +35 m/s of speed gained within any 2 s (stock hypercar ≈13 m/s², ≈28 m/s per 2 s) | rubber-band (velocity dropped), no freeze |
| Vehicle speed ceiling | >130 m/s (~470 km/h) sustained 3 s — fast *legit* cars stay under | rubber-band + strike |
| God mode | **5+ hits received in 20 s while claimed health never drops, twice in a row** — the server sees every hit another player lands (`impact`) and the health the game reports | strike (weight 2) |
| Health over max | claimed health > claimed max + slack | strike |
| One-hit kills / boosted rounds | hits dealing > 5× the victim's max health (3 in 60 s) | strike on the **shooter** |
| Weapon spoofing | shots fired from a weapon the player's state does not claim to hold (5 in 30 s) | strike |
| Infinite ammo (frozen count) | 25 shots with the ammo count never dropping once — a pistol magazine is ~10 rounds, and a reload makes the count *drop* | strike, at the 25th shot |
| Infinite ammo (refill style) | ammo count *increasing* while firing (a reload only moves rounds between magazine and reserve; the total never rises) | strike |
| Ammo above the game's cap | ammo count exceeding the carry cap the **game itself** reports by 4+ | strike |
| Irregular movement (jitter) | on foot: path covered ≫ straight-line displacement (8×, >80 m per 2.5 s) | strike |

### Fail-safes (why legit players are safe)

- **Fast travel / `/tp`**: the game's own overhead teleports are recognized —
  the client reports an "overhead" context (a move under way, the game's map
  hiding the HUD, or a camera far from the character). Teleports during
  overhead are logged but never punished, and speed/flying checks are
  suppressed while it lasts. `teleport.busy()` never silences speed checks,
  because world streaming at high speed trips it.
- **Falling** (vz < −12) never counts as speed/flying; a full second of
  *sustained* impossible acceleration is required, so crashes don't trip the
  vehicle check; vehicle↔foot transitions reset the acceleration baseline.
- **Join grace 3 s**, respawn grace 4 s, dead players and spectating are
  skipped, and every rubber-band is marked so it can't be punished as a
  teleport itself.
- The vehicle classification uses the client's own `ped.vehicle()` read, so
  the game's own (unshared) cars get vehicle rules, not foot rules. A claim
  without a live `car.speed()` reading falls back to foot rules — a foot cheat
  pretending to drive can't hide behind it.

## Commands (admins and the server console)

| Command | What it does |
| --- | --- |
| `/ac` | status: mode, thresholds, and every player's strike total |
| `/acexempt #id [on\|off]` | exempt a player (stored by key, survives relogs) |
| `/acmode log\|kick\|ban` | what happens on conviction (`log` = observe only; `ban` needs the moderation resource). Persisted. |
| `/acset <key> <value>` | tune a threshold live and **persist it** (`foot_speed`, `car_speed`, `foot_window`, `car_window`, `tp_jump`, `fly_air_ms`, `fly_vz`, `kick_at`, `car_accel`, `car_gain`, `ban_kicks`, `strike_cooldown`, `announce`, `god_admin_exempt`) |

Admins are exempt from the god-mode check only (`god_admin_exempt`, so the
bundled `/god` works); movement checks still apply to them.

## Data files (in the resource's `data/` folder)

| File | Contents |
| --- | --- |
| `mode.txt` | the `/acmode` setting |
| `settings.json` | every `/acset` threshold |
| `exemptions.json` | exempted players, by key |
| `offenses.json` | removal history, by key (drives the auto-ban) |

Delete a file to reset that part of the state.

## Tuning defaults

| Key | Default | Meaning |
| --- | --- | --- |
| `foot_speed` / `foot_window` | 15 m/s / 1.0 s | on-foot overspeed |
| `car_speed` / `car_window` | 130 m/s / 3.0 s | vehicle overspeed ceiling |
| `car_accel` / `car_accel_window` | 25 m/s² / 0.5 s | impossible acceleration |
| `car_gain` / `car_gain_window` | 35 m/s / 2.0 s | impossible speed gain |
| `tp_jump` / `tp_scale` | 130 m / +200 m per s | teleport jump limit |
| `fly_air_ms` / `fly_vz` | 3000 ms / 25 m/s | flying triggers |
| `strike_cooldown` | 10 s | counted-strike pacing |
| `strike_decay` | 90 s | how long a strike lingers |
| `kick_at` / `ban_kicks` | 3 / 3 | strikes to kick / kicks to ban |
| `rubber_immune` | 2.0 s | quiet window + hold after a rubber-band |

## Requirements & notes

- FasterMP build 215+; kicks work everywhere, **bans need the bundled
  `moderation` resource running** (otherwise they fall back to kicks).
- Leave FasterMP's own `anticheat = "log"` in `server.toml` — it observes and
  logs; this resource does the kicking.
- Lock the F9 console to admins (`[console]` families = `"admin"`) — console
  tools (`tp`, `eval`) are a cheat vector no resource can police.
- Read `ac-console.log` (or the server window) for `[AC]` lines: every
  detection, its measured numbers, kick/ban decisions and overhead reports.
- **Soft-launch advice:** run `/acmode log` for the first days with real
  players, read the log for false-positive shapes (fast cars, odd camera
  situations), tune, then switch to `kick`.
