# Inventory Stock Monitor — Project #82

A menu-driven Python 3.10+ application for small-business inventory tracking.

## Features
- Add, view, update and delete product records
- Search products by product name or category
- Automatic IN STOCK, LOW STOCK and OUT OF STOCK status
- Input validation for blank, non-numeric and negative values
- Local JSON persistence, with a CSV copy updated automatically
- Summary metrics: product count, total units, stock value and average quantity
- Low-stock and out-of-stock alerts
- Export Markdown, plain-text audit and CSV reports
- Bulk CSV import with row-by-row error reporting
- Includes 40 sample products

## Requirements
- Python 3.10 or newer
- Console app (`main.py`): no external packages
- Web app (`gui.py`): `pip install -r requirements.txt` (NiceGUI)

## Run the project
1. Extract the ZIP file.
2. Open the extracted `Inventory_Stock_Monitor` folder in VS Code.
3. Open Terminal in that folder.
4. Run:

   `python main.py`

   On some Windows systems use `py main.py`.

## Run the web interface (NiceGUI)
```
pip install -r requirements.txt
python gui.py
```
Then open http://localhost:8080. The web app reuses `main.py` for all data handling,
so it shares `inventory.json` / `inventory.csv` with the console version.

Tabs: **Dashboard** (metrics, alerts, units by category), **Products** (search, filter,
add/edit/delete) and **Import / Export** (CSV import, MD/TXT/CSV report downloads).

## Menu options (console version)
1. View all products
2. Add a product
3. Update a product
4. Delete a product
5. Search by name/category
6. View summary and low-stock alerts
7. Export reports
8. Import a CSV file
9. Save and exit

## Data files
- `inventory.json`: main persistent data store
- `inventory.csv`: automatically refreshed CSV copy
- `reports/`: generated Markdown, TXT and CSV reports

The application creates a fresh empty JSON file if the data file is missing.
If the JSON file is malformed, it warns the user and starts with an empty in-memory list;
check/restore the file before saving if you need to preserve damaged data.

## CSV import format
The CSV file must include these columns:
`name,category,quantity,price,low_stock`

Example:
`Notebook,Stationery,25,50,5`

## Suggested demo
1. Run `python main.py`.
2. Choose 1 to show the sample inventory.
3. Choose 6 to demonstrate summary and low-stock alerts.
4. Choose 2 and enter an invalid quantity such as `abc`, then enter a valid number.
5. Choose 7 to generate reports.
6. Exit and run the program again to demonstrate saved data.

## Project structure
```
Inventory_Stock_Monitor/
├── main.py                  # console app + backend logic
├── gui.py                   # NiceGUI web frontend
├── requirements.txt
├── inventory.json
├── inventory.csv
├── README.md
└── reports/                 # created when reports are exported
```
