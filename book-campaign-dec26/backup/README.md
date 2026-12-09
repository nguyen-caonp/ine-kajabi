# Backup: book sales page before the Dec 2026 banner

Page theme 2157842897 (landing page 2150385651, /bok/mentaltrening), saved 9 Dec 2026 before adding section `jul26_banner`.

- `content_for_index` before: `["1792100000001"]` (only the main custom-code section; the Black Week banner `bw26_banner` is already gone).
- The main section 1792100000001 and the global css were **not** changed by the banner step, so nothing else needs restoring.
- Rollback: call `update_theme_content` with `content_for_index: ["1792100000001"]` (or delete the section in the Kajabi page editor). Leaving `jul26_banner` in `sections` but out of `content_for_index` hides it.
- Global css at the time of backup (unchanged): the `#section-1792100000001 …` flush-overrides only; no banner css.

## Step 2 (9 Dec): order-card lines in section 1792100000001
Only two spots in the main code block were changed. Original text, for a manual revert:

1. In `<ul class="dera-includes">` (order card), after the third item `Tilgang til ekstra øvelser på nett`, two `<li class="dera-xmas">` items were added (digital arbeidsbok verdi 199 kr; plass på workshopen 14. januar kl. 19, both «til og med 15. desember»). Revert = delete those two `<li class="dera-xmas">…</li>` lines.
2. At the start of the final `<script>` IIFE (`(function () {` before `var form = document.getElementById('bestill-skjema');`) a line was added that hides `.dera-xmas` after 15 Dec 23:59 (+01:00). Revert = delete the `var cutoff…` and `if (Date.now() > cutoff) {…}` lines.

Nothing else in the block (hero, texts, price, gift note, edpay embed) was changed.
