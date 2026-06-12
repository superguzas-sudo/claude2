# Procurement Batching — Supplier Splitter

A **single-file local web app** ([`procurement-batching.html`](procurement-batching.html)) that splits a planned-order Excel export from the ERP into per-supplier purchase batches.

## How to use

1. Download `procurement-batching.html` and double-click it (any modern browser). No installation, no server — data never leaves your computer. The two Excel libraries (SheetJS for reading, ExcelJS for styled writing) load from cdnjs the first time the page is opened.
2. Drop your `Suplanuotas užsakymas` `.xlsx` file onto the upload zone (or click to browse).
3. Review the on-screen result: summary stats, a color-coded batch summary, and the full grouped table.
4. Click **Download batched workbook** → `Purchase_Batches_<original filename>.xlsx`.

## What it does

- **Pass 1 — code prefix:** the manufacturer is read from the `Prekės Nr.` prefix (`20-FEST-` → FESTO, `20-RITT-` → Rittal, plus all material/consumable/tool prefixes). Longest prefix wins, so `D40KIT-SABL-SCHN` → Schneeberger beats `D40KIT-` → Workshop Consumables. `20-SCHN-` is disambiguated by gear-rack words in the name (Schneeberger vs Schneider Electric).
- **Pass 2 — name keyword:** if no prefix matched, brand keywords in `Produkto pavadinimas` are matched case-insensitively (incl. part-number stems like `LC1D`, `6ES7`, `EL1904`). Letter-only keywords match whole words so `GARANT` doesn't fire on “GARANTIJA”.
- **Pass 3 — special rules:** Axelent `U…` catalog numbers, custom PE1000 parts, Norelem-style part numbers, `GN`-catalog items, 8-digit Maedler numbers.
- Unmatched rows land in **Generic / To Identify** (the KPI counter on screen tracks these).
- Rows with `NENAUDOTI`, fuel/vehicle codes (`R10-`) and internal/custom items (`D40TVI-`) are **flagged** — either excluded from the export or kept at the bottom in red (checkbox).
- Optional **merge of duplicate product codes**: quantities summed, earliest delivery date kept, project IDs combined, merge count shown in the Notes column.

## Output

`Purchase_Batches_<original filename>.xlsx` with two sheets:

| Sheet | Content |
|---|---|
| **Supplier Batches** | All rows sorted by batch (named brands → consumable categories → Generic / To Identify → flagged in red). Each batch has its own pastel background, frozen dark header row, autofilter. |
| **Batch Summary** | One row per batch: Batch #, Supplier/Brand, Lines, Unique Codes, Total Qty — same color coding. |

## Editing detection rules

Open the **Detection rules** panel in the app: the full rule set (prefix map, keyword map, conditional prefixes, special rules, flags, category ordering) is an editable JSON textarea with **Apply / Export / Import / Reset** buttons. Defaults are embedded in the HTML file; applied changes are also cached in the browser, and Export/Import lets you keep a `rules.json` alongside the app or share it with colleagues. A keyword ending in `*` matches as a part-number stem (e.g. `ZCD*` hits `ZCD21`).

## Robustness

Handles header rows that aren't on line 1, missing columns (warns but continues), empty rows, quantities stored as text (`"2,5"`), and delivery dates stored as Excel serial numbers or `dd.mm.yyyy` strings.
