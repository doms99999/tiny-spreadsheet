# Tiny Spreadsheet — every cell exact, in a few kilobytes

[![make.fun](https://make.fun/badge/tiny-spreadsheet-01-run-20261201.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)
[![rank](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/doms99999/tiny-spreadsheet/rank.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)
[![reward](https://make.fun/badge/tiny-spreadsheet-01-run-20261201/doms99999/tiny-spreadsheet/reward.svg)](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201)

Entry for the [make.fun tiny spreadsheet bounty](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201): a Node 22 evaluator for make.fun's formula subset — references, ranges, arithmetic, comparisons, IF, SUM/AVERAGE/MIN/MAX/COUNT, VLOOKUP/INDEX/MATCH, CONCAT/LEFT/RIGHT/LEN, Excel date serials — with exact coercions, first-error propagation and circular-reference handling, packed to win the size tie-break at a perfect score.

Run: `node main.ts` reads `/input/<id>/workbook.txt`, writes `/output/<id>/values.txt`; two runs write identical bytes.
