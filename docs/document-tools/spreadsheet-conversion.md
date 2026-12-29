# Convert Spreadsheets Offline (XLSX, CSV, TSV, ODS, PDF)

Convert financial tables and datasets across 21 verified spreadsheet pairs (`XLSX`, `XLS`, `ODS`, `CSV`, `TSV`, and `PDF`) locally.

## Quick Facts

| Property | Details |
| :--- | :--- |
| **Supported Platforms** | macOS 13+, Windows 10/11 (x64), CLI |
| **Required Input** | `.csv`, `.ods`, `.tsv`, `.xls`, or `.xlsx` |
| **Expected Output** | `.csv`, `.ods`, `.pdf`, `.tsv`, or `.xlsx` |
| **Optional Dependencies** | Built-in for CSV/TSV/XLSX tabular conversions; `soffice` (LibreOffice) for legacy `.xls`, `.ods`, and printable `.pdf` sheets |

## Step-by-Step Instructions

1. Drop your spreadsheet files into **Convert** (or open **Tools → Excel to PDF**).
2. Select your desired target (`CSV`, `XLSX`, `ODS`, `TSV`, or `PDF`).
3. Click **Convert**.

## CLI Command

```bash
fluxora Q4_budget.xlsx --to csv
fluxora ledger.xlsx --to pdf
```

## Troubleshooting

- **Multi-sheet workbook exported to CSV:** CSV stores a single flat table; export to `XLSX`, `ODS`, or `PDF` to retain multiple worksheets.
- **Excel-to-PDF needs LibreOffice:** Check `soffice` status under **Settings → Engines**.
---

**Get Fluxora:** [Download Desktop & Android](https://github.com/SahilMore06/Fluxora#download) · [Open Web App (`fluxora.live/app`)](https://fluxora.live/app) · [All 266 Supported Formats](../supported-formats/README.md)
