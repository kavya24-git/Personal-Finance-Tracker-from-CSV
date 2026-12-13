# Personal-Finance-Tracker-from-CSV
A Python tool that reads a bank statement CSV file, categorizes spending, and generates a comprehensive financial report with top expenses and category breakdown.

## 📌 Features
- Calculates Total Income, Total Expenses, and Net Savings.
- Categorizes expenses using custom JSON rules (`rules.json`).
- Highlights the top 5 biggest expenses.
- Generates a terminal output report and saves it automatically to `report.txt`.
- Error handling for missing files, invalid values, or wrong CSV format.

## 📁 Files Included
- `finance_tracker.py` - Main program logic
- `transactions.csv` - Sample CSV file containing transaction data
- `rules.json` - Category rule definitions
- `report.txt` - Generated spending summary report

## 🚀 How to Run

```bash
# Clone the repository
git clone [link removed]<Your-Task2-Repo-Name>.git
cd <Your-Task2-Repo-Name>

# Set up Virtual Environment
python -m venv venv
.\venv\Scripts\activate   # Windows

# Run the script
python finance_tracker.py transactions.csv
💡 What I Learned
Processing and reading CSV datasets using standard Python modules.
Implementing dynamic keyword matching for transaction categorization.
Writing text-based persistent summary reports.

---

### 2. GitHub కి Push చేయండి
VS Code Terminal లో ఈ కమాండ్స్ రన్ చేయండి:

```bash
git add .
git commit -m "Completed Task 2: Personal Finance Tracker"
git push origin main
