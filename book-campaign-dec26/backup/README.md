# Backup: book sales page before the Dec 2026 banner

Page theme 2157842897 (landing page 2150385651, /bok/mentaltrening), saved 9 Dec 2026 before adding section `jul26_banner`.

- `content_for_index` before: `["1792100000001"]` (only the main custom-code section; the Black Week banner `bw26_banner` is already gone).
- The main section 1792100000001 and the global css were **not** changed by the banner step, so nothing else needs restoring.
- Rollback: call `update_theme_content` with `content_for_index: ["1792100000001"]` (or delete the section in the Kajabi page editor). Leaving `jul26_banner` in `sections` but out of `content_for_index` hides it.
- Global css at the time of backup (unchanged): the `#section-1792100000001 …` flush-overrides only; no banner css.
