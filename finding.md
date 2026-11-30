---
description: Categorize and group existing review findings for the Controller_hlr module
---

# Finding Categorization – Controller_hlr

## Task
More than 200 review findings already exist for the `Controller_hlr` module. Several people wrote them, so many of them describe the same or similar problems. Your job:
1. Assign each finding **one category**.
2. Put findings that describe the same problem into the same **group**.

Do not create new findings. Do not change, merge away or delete existing ones.

## Inputs
- `controller_finding.csv` has two columns:
  - HLR ID
  - finding description

  Detect the separator and encoding yourself.
- `Controller_hlr.htm` is the DOORS export of the module. Use it only when a finding is unclear and you need the requirement text to understand it.

## Categories
Use exactly one of these for each finding:

| Category | Use for |
|---|---|
| SSS Uyumu | Conflict with the SSS, a missing or wrong SSS trace, the SSS only partially covered |
| STANAG Uyumu | Value, format, timing or behavior that differs from the STANAG |
| Tutarsızlık | HLRs that contradict each other, or duplicate requirements |
| Eksik Gereksinim | Missing behavior, mode or error handling |
| Belirsizlik | Ambiguous or unverifiable wording, a missing value, unit or tolerance, TBD |
| Referans / Tablo | A referenced table, document or ID that is missing or wrong |
| Format | The requirement does not follow the format rules (for example, several "shall" statements in one requirement) |
| Yazım | Typos, grammar, punctuation |
| Diğer | Anything that fits none of the above |

If a finding fits more than one category, choose the one that matters most for behavior. The order above runs from most to least important.

## Grouping
- Put findings in the same group when they describe the **same problem**. The same HLR ID with different wording is the usual case.
- Findings about different HLRs can share a group only if they describe the same problem. One example is the same wrong value repeated in several HLRs.
- If a finding has no duplicate, it is a group of its own.
- Number the groups `G001`, `G002`, … in order of first appearance. Give each group a short title in Turkish (at most 10 words).

## Output
Write `controller_finding_categorized.csv` next to the input file. Use the same separator and encoding as the input. If the input has no BOM, add a UTF-8 BOM so that Turkish characters display correctly in Excel.

Columns:

| Column | Content |
|---|---|
| `HLR ID` | Unchanged from the input |
| `Bulgu` | Unchanged from the input |
| `Kategori` | One of the categories above |
| `Grup` | The group number |
| `Grup Başlığı` | The group's short title |

- Sort the rows by `Grup`, then by `HLR ID`.
- The output must have exactly as many rows as the input.

### HTML report
Also write `controller_finding_categorized.html` next to the input file. It shows the same table with the same columns, in Turkish.

**Filtering**
- A dropdown for `Grup`. Each option shows the group number, its title and its finding count. There is also an option for all groups.
- A dropdown for `Kategori`.
- A free-text search box that searches all columns.
- The filters work together.
- Show the number of visible rows, for example "45 / 212 bulgu".

**Sorting**
- Clicking any column header sorts by that column. Clicking it again reverses the order.
- Sort `Grup` numerically.

**Technical requirements**
- One self-contained file with inline CSS and JS and no external libraries. It must work offline.
- Use `<meta charset="utf-8">`. Escape all inserted text.
- The table header stays visible while scrolling.
- Generate the file with a script from the CSV output. Do not write it by hand.

## Rules
- Process every row. Do not sample.
- If you cannot categorize a finding confidently, use `Diğer`.
- Work in batches of about 50 rows if the file is large.

## Final message
Reply in Turkish in a few lines with:
- the paths of the two output files
- the number of findings
- the number of groups
- the number of findings per category
