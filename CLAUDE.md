# Trening — kontekst za Claude Code

Mobile-first beležnik vadb za moč (PWA-stil, temna tema, UI v slovenščini).
Cela aplikacija je **ena datoteka: `index.html`** (~3200 vrstic) — vanilla JS, brez frameworkov, brez odvisnosti, brez build sistema. To je zavestna odločitev, ne pomanjkljivost.
Poleg nje so v korenu samo datoteke, ki jih PWA nujno rabi kot ločene: `sw.js` (service worker), `manifest.json` (privzeti program) + `manifest-<ključ>.json` za vsak drug program (njegov `start_url` nosi `?p=<ključ>`, da ikona program ponovno uveljavi ob vsakem zagonu) in `icons/` (PNG ikone, generirane iz favicon SVG-ja).

## Arhitektura

`index.html` vsebuje CSS + HTML + JS. JS je organiziran v "module" prek vzorca `__M["pot/datoteka.js"]` — vsak modul je svoj blok `{ ... }`, označen s komentarjem `/* pot/datoteka.js */`. Meje modulov spoštuj.

| Modul | Odgovornost |
|---|---|
| `state/normalize.js` | kanonična imena vaj (lowercase, brez šumnikov), Levenshtein fuzzy match |
| `state/schema.js` | schema v5 (v4/v5 = enkratni združitvi starih imen vaj prek `LEGACY_NAME_MAP` in `LEGACY_NAME_MAP_V5`), migracije, `uid()`, kardio helperji (`isCardio`, `setHasData`, `cardioKm`), `ALTERNATIVES` + `alternativesFor()` (zamenjave za gumb ⇄ v treningu), vgrajeni programi `BUILTIN_PROGRAMS` (`alen` = zgornji/spodnji 4 dni + predloga Hoja z `rest: true`, `ppl` = stari 6-dnevni PPL, `mirela` = celo telo 3+1); aktivni program določi namestitvena povezava `index.html?p=<ključ>` (glej `main.js`) |
| `state/store.js` | `Store` — edini vir resnice; autosave v localStorage (300 ms debounce); sync scheduling (2 s); `mergeStates` (last-write-wins po seji); varovalke: pred vsakim zapisom združi novejše stanje druge odprte kopije (`_absorbNewer`), ob vrnitvi v ospredje `refreshFromStorage()`, varnostna kopija `KEYS.BACKUP` (`_backup` se nikoli ne skrči, `restoreBackup`), `connectGist(id)` |
| `sync/gist.js` | backup v zaseben GitHub Gist (PAT s scope `gist`, datoteka `trening.json`) |
| `lib/dom.js` | `esc`, `toast`, `confirm2`, `debounce`, datumi sl-SI |
| `lib/onerm.js` | e1RM (Epley/Brzycki/Lombardi — mediana) |
| `lib/chart.js` | inline SVG line/bar grafi (500×200) |
| `lib/exercises.js` | knjižnica ~90 vaj (`EXERCISE_LIBRARY`: ime EN, skupina, oprema, opis SL, kind) — opisni sloj; predlogi iščejo tudi po skupini/opisu |
| `lib/autocomplete.js`, `lib/pr.js`, `lib/timer.js` | predlogi imen vaj (zgodovina + program + knjižnica, opis pod imenom), PR detekcija, rest timer |
| `views/*` | home (kartica Naslednji trening = naslednja predloga v rotaciji po zadnjem tipu; Hoja ta teden = kardio minute po dnevih pon–ned), new, active (editor seje: zložena meta kartica, "Prej" prepiše vrednosti, ±2,5 kg, gumb ⇄ → `openSwapSheet`, ročaj ⋮⋮ → vlek s Pointer Events ali `openMoveSheet`), history (čipi: tipi programa + zadnjih 30 dni, ostalo pod "Drugo ▾"; `rpeClass` barva RPE), detail, progress (izbirnik po skupinah iz knjižnice; vaje z lastno težo → zavihek Ponovitve, PR po pon. v seriji), report, settings, pr_flash |
| `main.js` | router (in-memory, brez URL), draft banner, sync badge, `init()`, registracija SW, `?p=` → KEYS.PROGRAM + izbira `manifest-<ključ>.json` |
| `sw.js` (ločena datoteka) | offline: aplikacija cache-first + osvežitev v ozadju, GitHub API samo mreža, Google Fonts cache-first; cache `trening-vN` — `VERSION` dvigni, ko spremeniš `APP_SHELL` |

## Podatkovni model (v5)

- localStorage: `trening_data_v2` (stanje; ime ključa ostaja, polje `version` je 5), `trening_gist_token` (PAT — se NIKOLI ne sinhronizira), `trening_program` (ključ vgrajenega programa za to napravo — se NIKOLI ne sinhronizira, preživi "Pobriši vse"), `trening_data_backup` (zadnje dobro stanje; osveži se ob zagonu in pred uvozom/brisanjem, nikoli z manj sejami, razen pred uvozom/brisanjem).
- `state = { version, sessions[], templates{}, bodyweight[], draft, settings, updatedAt }`
- `session = { id, date, type, durationMin, rpe, bodyweight, exercises[], comment, startedAt, createdAt, updatedAt }`
- `exercise = { id, name, canonical, kind, note, targetReps, sets[] }`; `kind` je `'strength'` (privzeto, manjkajoč = strength) ali `'cardio'`
- moč: `set = { id, reps, weight, done, restSec }`; kardio: `set = { id, durationMin, speed, incline, distanceKm, done }` (km je lahko prazen → izračun hitrost × čas)

## Železna pravila

1. **Brez frameworkov, brez npm odvisnosti, brez zunanjih skript.** Edina izjema: Google Fonts, ki že obstaja. Vsak predlog nove odvisnosti najprej utemelji in počakaj na potrditev.
2. **Vsa mutacija stanja gre skozi `store.update(fn)`** — nikoli ne piši direktno v `store.state` mimo tega in nikoli direktno v localStorage (razen KEYS.TOKEN v settings view in KEYS.PROGRAM v `main.js`).
3. **Vsak uporabniški niz v `innerHTML` gre skozi `esc()`.** Brez izjem.
4. **Sprememba sheme podatkov = bump `SCHEMA_VERSION` + idempotentna migracija v `migrate()`.** Obstoječi podatki uporabnikov ne smejo nikoli propasti.
5. **Ves UI v slovenščini.** Imena vaj so lahko angleška (uporabnik jih tako vnaša).
6. **Mobile-first.** Vsako spremembo UI preveri miselno na ~390 px širine; ciljna naprava je telefon v telovadnici.
7. **`prototype.html` je zamrznjen artefakt** — ne beri ga, ne spreminjaj ga, ne vključuj ga v refactoringe.
8. **Ne uvajaj build sistema, dokler ni izrecno dogovorjen.** Če se dogovoriva za razrez v `src/`, mora `build` proizvesti `index.html` z identičnim obnašanjem in razrez se naredi 1:1 po obstoječih `__M` mejah.

## Delovni tok

- Majhni koraki: ena funkcionalnost = en commit s smiselnim sporočilom (slog: `Področje: kaj in zakaj`, glej repo Nalogs).
- Pred vsako netrivialno spremembo (schema, sync, router) najprej kratek načrt v 5–10 vrsticah in počakaj na "gremo".
- Po vsaki spremembi napiši, **kako naj jo ročno preverim** (koraki klika na telefonu/desktopu).
- Test lokalno: `python3 -m http.server 8000` v korenu repa → `http://localhost:8000`. Sync testiraš z lastnim PAT (scope `gist`).
- Service worker ob razvoju: v DevTools → Application → Service Workers vklopi "Update on reload", sicer vidiš staro verzijo `index.html` do naslednjega odprtja.

## Znani dolgovi (prioriteta pada)

1. **Router ne pozna URL-jev:** back gumb na Androidu vrže iz aplikacije; ni deep-linkov. Rešitev: hash router (`#/history`, `#/detail/:id`).
2. **Sync nima tombstonov:** lokalno izbrisana seja se ob `pull` vrne iz gista (mergeStates unija po id). Potrebni so zapisi o izbrisu.
3. **Ni testov:** logika v `state/*` in `lib/*` (merge, migracije, e1RM, PR, canonical) je čisto testabilna.
4. Vsak sync push pošlje celotno stanje — z leti podatkov postane potratno (nizka prioriteta).

