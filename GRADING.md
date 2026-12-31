# A four-size raglan check before the test knit

**[Open the worked sheet](https://yokeledger.comet-mink-8698.chatgpt.site/pattern-check/?src=github)** · [Grading CSV](grading.csv) · [Expected audit](grading-report.csv)

I make YokeLedger. This exercise works with pencil and paper, too. All counts here are invented for the exercise.

## Start with the proof, not the spreadsheet formula

Read the finished body and sleeve counts from the draft that a knitter will actually see. Put those values in the last three columns. Reusing the grading formula for these cells would hide a typo made during layout.

| Size | Front | Left held | Back | Right held | Body cast-ons L / R | Net pickups L / R | Printed body | Printed sleeves L / R |
| --- | ---: | ---: | ---: | ---: | --- | --- | ---: | --- |
| S | 44 | 24 | 44 | 24 | 6 / 6 | 6 / 6 | 100 | 30 / 30 |
| M | 52 | 30 | 52 | 30 | 8 / 8 | 8 / 8 | 120 | 38 / 38 |
| L | 68 | 39 | 68 | 39 | 10 / 10 | 10 / 10 | 154 | 49 / 49 |
| XL | 72 | 41 | 72 | 43 | 10 / 12 | 9 / 11 | 166 | 50 / 54 |

1. Assign each raglan line once. Use the wearer's left and right. Use the number of pickups that remain after resolving any temporary gap stitches.
2. For **L**, add the front, back and two body cast-ons. The result is 68 + 68 + 10 + 10 = **156**, two above the printed 154. Both sleeves give 39 + 10 = 49. Check the draft for shaping before changing a figure.
3. For **XL**, the two held sleeves and pickups differ on purpose. The left gives 41 + 9 = **50** and the right gives 43 + 11 = **54**. Both agree with the draft. Making the sleeves match each other would introduce an error.
4. Recheck the sheet after editing. Leave unknown totals blank. A blank cannot establish agreement. The report gives calculated minus printed for each comparison.

A useful query for the designer might be “Size L gives 156 body stitches at separation. The draft says 154. Should the cast-ons change, is a decrease missing, or should the final count change?”

## Use your own rows

Paste up to 40 sizes in the template order. Use one number per cell, including separate left and right columns. The online shortcut accepts 12 columns. The offline checker uses its own [16-column example](example.csv) for comparing actual counts. Do not send private draft data to GitHub.

The calculation assumes four sections and no extra shaping at separation. It cannot verify fit, grading rules or the rest of a pattern. Personal use and evaluation are free. [Studio terms](https://yokeledger.comet-mink-8698.chatgpt.site/?src=github#license) cover paid design, classes and client reports for one user at US$6.90 once.

For feedback, use the choices under the online results or [open an issue](https://github.com/fengmang06-boop/yokeledger/issues/new) with made-up numbers and the result you expected. Keep purchase information out of public issues.
