# Mount & Blade Companion Optimizer

A small Node.js CLI for **Mount & Blade: Warband** (Floris Evolved companion data). It enumerates compatible companion parties and ranks transition plans for promoting companions to lords.

## Requirements

- Node.js with ES module support (tested on Node.js 22)
- No dependencies

## Usage

Run from the repository root:

```sh
mkdir -p result
node companion.js
```

`npm start` runs the same command. Outputs are written to `./result/` relative to the current directory.

**Create `./result` first.** The writer only logs a missing directory as an error, so running without it produces no output files. On the bundled dataset a run takes about 12 seconds.

## How it works

### Companion data

`heros.js` exports 22 companions from Floris Evolved. Each companion has:

- `DISLIKES_Conditions` — in-game conditions the companion dislikes
- `DISLIKES1`, `DISLIKES2` — two disliked companions
- `DISLIKES_AS_EMISSARY` — companion disliked when sending an emissary
- `LIKES` — liked companion
- `Noble` — `"Yes"` for noble companions, `""` otherwise
- `COSTS` — recruitment/upkeep cost
- `PARTY_SKILLS` — skills contributed to the party

Eight companions are marked as nobles: Rolf, Baheshtur, Firentis, Matheld, Alayen, Lezalit, Floris, and Ghazwan. The entry point treats every noble except Lezalit as a lord candidate (7 candidates); `Nobles` is derived from the `Noble` field in `heros.js`.

`floris_companion.csv` is the readable source table for the dataset. The scripts import `heros.js` directly, so editing the CSV alone does not change the results.

### 1. Safe parties

All subsets of the 22 companions of size 7 or more are enumerated. A subset is safe when, for every member, the number of their disliked companions present in the subset (`DISLIKES1` / `DISLIKES2`) does not exceed whether their liked companion (`LIKES`) is present. With one liked companion per hero, that means a hero can be in the party with one disliked companion only if their liked companion is also there, and never with both disliked companions.

### 2. Lord groups

Each group of at least 5 lord candidates is combined with the safe parties. For every lord group, the script records:

- `lords` — the group itself
- `withLord` — safe parties containing every lord in the group
- `noLord` — safe parties containing none of the lords in the group

### 3. Ranked transitions

For each lord group, every `withLord` party is paired with every `noLord` party:

- `persistent` — companions present in both parties
- `phase2` — members of the `noLord` party that are not in `persistent`
- `score` — `2 * lords.length + persistent.length + 2 * noLord.length`

Pairs with `score > 34` are kept and sorted by score, highest first. Each plan pairs a `withLord` party with a `noLord` party for the same lord group: `persistent` stays across both, while `phase2` joins the party without the lords.

## Outputs

| File | Contents |
|---|---|
| `result/floris_companion.txt` | Every safe party, one per line, largest first: `(13), Ghazwan, Sajjad, ... (Nobles: 8)`. 27,937 lines for the bundled data. |
| `result/safe_subs_lord_sub.txt` | Pretty-printed `lords` / `withLord` / `noLord` records for all 29 lord groups (74,445 lines). The format is a readable text dump, not strict JSON. |
| `result/final_result.txt` | Ranked transition plans with `lords`, `persistent`, `phase2`, and `score` (34,479 plans, scores 35–41 on the bundled data). |

## Project layout

| Path | Role |
|---|---|
| `companion.js` | Entry point; configures the run and writes the three reports |
| `heros.js` | 22-companion Floris Evolved dataset and derived `Nobles` list |
| `safe_subs.js` | Safe party enumeration (`GetCompanionSafeSub`) |
| `lord_subs.js` | Lord group classification (`GetCompanionSafeSubsLordSubs`) |
| `analyze_subs.js` | Pair scoring and ranking (`AnalyzeSortCompanionSafeSubsLordSubs`) |
| `util.js` | Subset generation, formatting, and file writer |
| `floris_companion.csv` | Readable source table for `heros.js` |
| `package.json` | Package metadata and the `start` script |

## Tuning

There are no CLI flags or configuration files; adjust the constants in source:

- minimum party size `7` — `companion.js` line 7
- excluded lord candidate `"Lezalit"` — `companion.js` line 8
- minimum lord group size `5` — `companion.js` line 13
- minimum score `> 34` — `analyze_subs.js` line 10

## Limitations

- Brute-force enumeration: all subsets are generated in memory, so runtime and memory grow exponentially with the number of companions. The bundled 22-companion dataset produces 27,937 safe parties.
- `DISLIKES_Conditions` and `DISLIKES_AS_EMISSARY` are stored in the data but are not used by the current scripts.
- No automated tests are included; `npm test` is the default placeholder on `main`.
- Write failures (such as a missing `./result` directory) are logged and the process still exits with code 0.
- The dataset targets Floris Evolved for Mount & Blade: Warband, not Mount & Blade II: Bannerlord.

## Branches

`main` contains the zero-dependency JavaScript version described above. The `dev` branch contains a TypeScript port (`src/`, strict `tsconfig.json`): run `npm install`, `npm run build`, then `node ./dist/index.js`; its writer also creates `./result` automatically.

## License

No license file is included in this repository.
