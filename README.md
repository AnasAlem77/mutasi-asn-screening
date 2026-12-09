# ASN Mutasi & Training Screening Web Tool (`mutasi-asn-screening`)

A browser-based screening and monitoring web tool built to evaluate civil servant (`ASN`) transfer eligibility (`Mutasi`) by tenure duration (`Masa Kerja`) and track training history alongside development needs (`Pelatihan`). Designed to process large Excel spreadsheets locally in the browser without requiring a backend server or uploading sensitive employee records.

## Key Features

- **Flexible Tenure Screening (`Mutasi`):** Filter employees using a customizable minimum tenure threshold starting from **1 year** (`1+ tahun`) with optional additional months (`0–11`) and quick presets (`1 Thn`, `2 Thn`, `3 Thn`, `5 Thn`, `8 Thn`, `10 Thn`), computing total service in months and remaining time for non-eligible records.
- **Training & Development Tracking (`Pelatihan`):** Categorizes staff into training history records (`Sudah Pelatihan`, including direct links when available) and training needs (`Butuh / Mengajukan Pelatihan`) based on missing/dash records or development requests in `HARAPAN`.
- **Resilient Spreadsheet Parsing:** Dynamically detects header rows (`NAMA`, `NIP`, `MASA KERJA`, etc.), supports multi-sheet workbooks and large datasets (`1,000+` rows), and skips header banners or footer instructions (`Petunjuk Pengisian`).
- **Search, Filtering & `.xlsx` Export:** Real-time search across name, `NIP`, rank/grade (`Golongan`), position (`Jabatan`), and work unit (`Tempat Tugas`), with one-click export of the active view to Excel (`.xlsx`).
- **Offline / Client-Side Execution:** Runs directly inside the browser so employee data stays local to the user's machine.

## Project Files

- `MutasiASN.html` — Main source file containing the UI, parsing logic, screening rules, and export workflow.
- `MutasiASN_offline.html` — Self-contained offline bundle with `SheetJS` embedded for zero-dependency local use and easy sharing.
- `xlsx.full.min.js` — Local `SheetJS` library file used when generating or running offline builds (ignored in `.gitignore`).

## Usage

1. Open `MutasiASN_offline.html` (or `MutasiASN.html`) in any modern browser (`Chrome`, `Edge`, `Safari`, `Firefox`).
2. Upload or drag-and-drop an `.xlsx` / `.xls` / `.csv` ASN master file.
3. Adjust the minimum tenure threshold (in years/months) or switch to the **Monitoring Pelatihan** tab.
4. Search/filter results and click **Download Hasil (`.xlsx`)** to export the filtered report.

## Rebuilding the Offline Bundle

If you update `MutasiASN.html` and want to regenerate `MutasiASN_offline.html` with `xlsx.full.min.js` embedded:

```bash
python3 - <<'EOF'
html = open('MutasiASN.html', encoding='utf-8').read()
lib = open('xlsx.full.min.js', encoding='utf-8').read()
tag = '<script src="[https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js](https://cdn.sheetjs.com/xlsx-0.20.3/package/dist/xlsx.full.min.js)"></script>'
assert tag in html, "Script tag not found in MutasiASN.html"
open('MutasiASN_offline.html', 'w', encoding='utf-8').write(
    html.replace(tag, '<script>\n' + lib + '\n</script>')
)
print("Generated MutasiASN_offline.html")
EDF