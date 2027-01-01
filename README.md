# YokeLedger · Check a sweater before you split for sleeves

**[Try the checker online](https://yokeledger.comet-mink-8698.chatgpt.site/?src=github)** · [Download the offline ZIP](https://github.com/fengmang06-boop/yokeledger/releases/download/v1.0.1/YokeLedger-1.0.1.zip) · [Example CSV](example.csv) · [Expected report](audit.csv)

## Why are my raglan sleeves two stitches short after picking up?

Try this free tech-editing exercise. A draft tells you to hold 30 stitches per sleeve, pick up 10 at the underarm, then decrease away two temporary gap stitches. The size M table still says 40 stitches after those decreases. Does the body count need to change too?

**Copy this block** into **Grading rows** in the [online pattern checker](https://yokeledger.comet-mink-8698.chatgpt.site/pattern-check/?src=github). Use a new tab if you already have work open. Choose **Check sizes**.

```csv
size,front,left,back,right,castLeft,castRight,pickLeft,pickRight,statedBody,statedLeft,statedRight
S,46,26,46,26,6,6,6,6,104,32,32
M,52,30,52,30,8,8,8,8,120,40,40
```

**Expected result** — two discrepancies across six totals. S checks out. M has 120 body stitches (52 + 52 + 8 + 8). Each sleeve has 30 + 10 − 2 = **38**. Enter the **net** pickup of 8 in each pickup column. The audit reports −2 on each sleeve and 0 on the body.

Before editing a draft, check **when** the printed total applies. If it describes the count before the decreases, 40 is correct at that point. For this exercise, replace the last two values with 38 and check again. All six totals should agree. Download the audit CSV to see calculated and printed totals side by side.

The 12-column exercise works on the web. The offline app uses the [16-column on-needle example](example.csv). For a second exercise, try [four sizes with deliberately unequal sleeves](GRADING.md).

## Checking stitches on your needles

A total of **164 stitches** can still leave you with uneven sleeves. Compare the four sections separately while the stitches are on your needles. Designers can check the printed totals in up to 40 sizes at a time.

| What do you have in front of you? | Start here |
| --- | --- |
| Just the yoke total and held sleeves | [Free sleeve split calculator and printable worksheet](https://yokeledger.comet-mink-8698.chatgpt.site/sleeve-check/?src=github) |
| A sweater with the right total but uneven sleeves | [Check the markers in example M](https://yokeledger.comet-mink-8698.chatgpt.site/?src=github#sleeves) |
| A pattern draft with several sizes | [Check the printed total in example L](https://yokeledger.comet-mink-8698.chatgpt.site/?src=github#design) |
| トップダウンの袖分けで目数が合わない | [身頃と左右の袖の目数を計算する](https://yokeledger.comet-mink-8698.chatgpt.site/ja/?src=github) |

All examples work without an account or pattern upload. The full checker supports English and Chinese. The quick calculator is available in English and Japanese.

## A worked example

| Section | Pattern | On needles | Difference |
| --- | ---: | ---: | ---: |
| Front | 52 | 52 | 0 |
| Left sleeve | 30 | 28 | −2 |
| Back | 52 | 52 | 0 |
| Right sleeve | 30 | 32 | +2 |
| Total | 164 | 164 | 0 |

Cast on eight at each underarm. The body will have 120 stitches either way. Pick up eight net stitches at each sleeve and you get **36 and 40** where you expected 38 and 38. Check the markers and the last shaping rounds before deciding to undo anything.

## Try it

1. Open the online tool or extract the ZIP and open YokeLedger-1.0.html in a current desktop Chrome or Edge browser. Switch between English and Chinese in the header. Calculations run locally.
2. Choose M for the example above. S shows a possible extra increase round. L shows a mismatch between the stated body count and the calculated total.
3. Use the wearer's left and right. Include each raglan line once in the section that keeps it. Enter any stitches you cast on for the body separately from the net stitches you pick up for the sleeve.
4. For design review, enter the intended sections, use **Copy targets**, then enter the independently written totals. Review calculated minus printed. Leave unknown totals blank.
5. **Save inputs** before closing. To resume, paste the saved CSV into **Paste sizes**, preview the size names, then confirm. Keep size labels as text in your spreadsheet. Audit CSV contains the calculations for each section. Use Print for a summary.

Use this for four-section top-down sweaters without extra shaping at the split. Both columns use the same underarm plan. This cannot assess gauge, fit or the true cause of a mismatch. No PDF import. No account. No need to upload a pattern.

## License and support

I make YokeLedger. Personal use and evaluation are free. Studio grants commercial use of the existing tools. The 12-column shortcut is available online only. For paid pattern design, teaching and client reports, [Studio is US$6.90 once](https://buy.stripe.com/5kQ7sL05N0fV7p6gyh8Zq0k) for one person using version 1.0. Payment is processed by Stripe for MENSSKULL. Download and test before purchasing. Keep your successful payment record as proof of license. No separate activation, extra files, subscription or delivery email. A refund ends the license. No redistribution of the software.

For support or refund requests, contact service@mensskull.com with the date and purchase email. Keep order and pattern data out of public issues. Do not send payment card details.

