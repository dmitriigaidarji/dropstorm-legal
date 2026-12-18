# dropstorm-legal

The Privacy Policy, Terms of Service and Support page for **Dropstorm** (App Store name
"Dropstorm: Ball Drop Roguelike"), the iPhone and iPad game published by GAICOMTEL SRL, served as
static pages on GitHub Pages. These are the URLs App Store Connect points at.

- Privacy Policy — https://dmitriigaidarji.github.io/dropstorm-legal/privacy.html
- Terms of Service — https://dmitriigaidarji.github.io/dropstorm-legal/terms.html
- Support URL — https://dmitriigaidarji.github.io/dropstorm-legal/support.html

## What's here

Four hand-written HTML pages and one stylesheet. No build step, no Jekyll, no
dependencies. Edit the file, push to `main`, and Pages redeploys in about a minute.

    index.html     landing page linking to the three documents
    privacy.html   the Privacy Policy
    terms.html     the Terms of Service
    support.html   the Support page App Store Connect points at
    style.css      shared styling, light and dark

`.nojekyll` is present so GitHub serves the files exactly as written. The stylesheet is
shared unchanged with the other GAICOMTEL legal sites, so they look identical.

## Keeping the pages true

The documents describe what the game actually does, so they have to change when the
game does. They currently state:

- **No ads, no analytics, no crash reporting, no third-party SDKs, no accounts, no
  servers of ours.** The only network use is Apple's: Game Center, iCloud key-value
  storage, and StoreKit. The App Store privacy label reads "Data Not Collected", and
  `App/PrivacyInfo.xcprivacy` declares no collected data, no tracking, and UserDefaults
  with reason `CA92.1`.
- **One optional in-app purchase.** "Full Game", `com.gaicomtel.pegfall.full_game`,
  non-consumable, US$2.99, Family Sharing on. It unlocks Acts 2 and 3 (rounds 9–24),
  Endless, and the Swarm and Heavy kits. Free: Act 1 (rounds 1–8) with the Standard kit,
  and the daily run. All board themes are free. No subscriptions, no consumables, no
  randomised paid items; coins cannot be bought. A refund (revoked transaction) locks
  the Full Game again. Restore is the **Restore purchases** button in Settings →
  Purchases and on the Full Game screen (`AppStore.sync()`); entitlements are also
  re-read at every launch.
- **Local storage** is one JSON file, `Application Support/Dropstorm/save.json` (meta
  progress, settings, run in progress). UserDefaults holds only the
  `reviewRequested-<version>` flag. There is **no tilt calibration** stored.
- **iCloud** is the key-value store (`NSUbiquitousKeyValueStore`), one key, `meta.v1`:
  Act 1 cleared, completed challenges, discovered items, tutorial done, last kit,
  statistics (runs, wins, best round, total rounds cleared, best landing, best daily
  score per date) and a copy of the settings, which are never applied from another
  device. The run in progress is not synced. Merge is union of unlocks, max of stats.
  There is **no in-game iCloud switch** — the privacy page says so. If one is added,
  update both privacy.html ("Your choices") and support.html.
- **Game Center**: three leaderboards — Best Round (`pegfall.best_round`), Best
  Landing (`pegfall.best_landing`, before the stakes multiplier), Daily Run
  (`pegfall.daily_score`, a recurring board that resets daily) — posted when a run ends (lost, won or abandoned), and fifteen
  achievements, one per challenge, reported at completion and re-sent on every
  Game Center sign-in, so ones earned while signed out catch up.
- **Tilt** reads Core Motion gravity only on the board with the setting on, is never
  stored or sent, has a small dead zone and no calibration, and can be turned off in
  Settings → Controls. The Stillness boss locks it.
- **The daily run rolls over at midnight UTC** (`AppModel.dailyKey`), because it reads
  like a bug otherwise.
- **Settings rows named on the support page**: Feedback (Sound effects, Music,
  Haptics), Look (Board theme), Controls (Tilt the phone to tip the board),
  Accessibility (Reduce motion (no shake, squash or drift), Colorblind slot palette,
  Ball trails), Purchases (Restore purchases, "Full game unlocked"). The system Reduce
  Motion switch is honoured too. Audio session is `.ambient` with `.mixWithOthers`
  (follows the silent switch, mixes with other apps).
- **Runs save** at round start, after each draft pick and shop action, and at round
  end; a killed app resumes at the start of the current round.

If any of those stop being true — a second purchase, an SDK, a server, an iCloud
toggle, multiplayer — update the affected page and bump the effective date at the top
before shipping the build that changes it. The App Store privacy questionnaire has to
match `privacy.html`, and so does `App/PrivacyInfo.xcprivacy` in the app repo.

The app source lives in a separate private repo.
