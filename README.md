# Togal Takeoff Converter
### Convert any Togal export into a formatted takeoff spreadsheet — no command line needed.

---

## Quick Start

### Windows
1. Double-click **`START (Windows).bat`**
2. Your browser opens automatically to the app
3. Drag your Togal `.xlsx` file onto the page and click **Convert**

### Mac / Linux
1. Right-click **`START (Mac-Linux).sh`** → Open With → Terminal
   *(First time only: run `chmod +x "START (Mac-Linux).sh"` in Terminal)*
2. Your browser opens automatically to the app
3. Drag your Togal `.xlsx` file onto the page and click **Convert**

---

## Requirements
- **Python 3.8+** — download free from https://www.python.org/downloads/
  - Windows: check ✅ "Add Python to PATH" during install
- The launcher scripts install `flask` and `openpyxl` automatically on first run

---

## How It Works

1. **Drop** your Togal `.xlsx` export onto the app
2. **Name** your project (auto-filled from filename)
3. **Click Convert** — downloads your formatted takeoff instantly

### Output file has 3 tabs:

| Tab | Purpose |
|-----|---------|
| **Takeoff** | Formatted line-item sheet matching the WEIS-TRINITY layout |
| **Price List** | Enter Part # and Domestic Unit Price per item (UOM pre-filled from Togal) |
| **Dom vs Import** | Side-by-side domestic vs import pricing with total job savings summary |

### After converting:
- Open the output file
- Go to **Price List** tab → fill in Part Number + Unit Price for each item
- Go to **Dom vs Import** tab → fill in Import Unit $ (column F)
- All totals on every tab recalculate automatically

---

## Togal Export Format
The app expects the standard Togal `.xlsx` export with columns:
- **Column A** — Classification / Item name
- **Column B** — Quantity
- **Column C** — Unit of Measure (EA, FT, SF, etc.)

Category header rows have only Column A filled; item rows have all three.

---

## Output Files
Converted files are saved in the **`outputs/`** folder inside this app folder.
You can also download them directly from the browser after converting.

---

## Running Multiple Projects
You can convert as many Togal files as you want — each gets its own output file
named after the project. Recent conversions appear in the app's history list.

---

## Stopping the App
- **Windows**: Close the black terminal window
- **Mac/Linux**: Press `Ctrl+C` in the terminal
