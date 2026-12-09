# Automation 442007 – prepared update (NOT applied)

Automation 442007 («When offer is granted, send an email:», published, version 11 on 9 Dec 2026) sends the buyer
email «Gratulerer!🎉» to every book buyer. `update_automation` is live on save for a published automation, so
nothing here has been sent to Kajabi. Apply only after approval from the AweSM team or Ine.

## Files
| File | Use |
|---|---|
| `payload-1-apply-now.json` | Campaign version: branded body + workbook/workshop block + gift line |
| `payload-2-after-16-dec.json` | After the campaign: branded body + gift line only (no workbook promise) |
| `payload-3-revert-to-original.json` | Back to the plain body as it was on 9 Dec |
| `new-body-*.html`, `original-body.html` | The buyer-email bodies on their own |

Each payload is the complete `steps` list (tag `8. TAG.bokkjøp` 2149841173 → internal notification mail to the
order inbox, unchanged → buyer mail). Only the buyer mail's body differs. Trigger and tag are unchanged.

## Before applying
1. Re-read the automation with `get_automation` and check it is still version 11 and the bodies match
   `original-body.html` (the payload re-sends the internal notification mail too, copied from the 9 Dec read).
2. Republish automation 1764796, otherwise the workbook line is not true.
3. Confirm with Ine: gift flow (replies to this email), the handwritten greeting, the 14 Jan date, workbook name.
4. Check where replies to this email go (reply-to).
5. Check that `{{ unsubscribe_url }}` in the footer is accepted in an automation email; the tool validates Liquid.
6. Send a test to yourself (Gmail and mobile).

## 16 Dec
Apply `payload-2-after-16-dec.json` (removes the campaign block, keeps the gift line without the workbook).
