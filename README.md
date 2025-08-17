# AI-PDF-SCANNER

A desktop application that matches account numbers from Excel files with earnings data 
from PDF files and updates the Excel with results.

At my previous internship, I was tasked with verifying whether a list of royalty account 
numbers were found in a collection of large pdf files containing numerous royalty payment
records. In this particular assignment, there were 4 pdf files, each with around 
300 records (each record was one page in length). Each account number correlated to a 
specific 6 month period that would determine which pdf file to look in to find a relevant
instance of the account number (each pdf file held records for a 6 month period). 

Challenge #1: Data size, many account numbers and many royalty records
Challenge #2: There were repeat instances of an account number correlated to a different 6 month period
Challenge #3: The royalty account numbers in the pdf's were in a specific section of each payment record (bottom 20% of the page)
Challenge #4: There were sometimes multiple account numbers in the payment record sections
Challenge #5: Payment amounts associated with each account were not positionally consistent

## Features

- ��️ **Desktop GUI** - Easy-to-use interface built with PyQt5
- 📊 **Excel Integration** - Reads and updates Excel files with openpyxl
- 📄 **PDF Parsing** - Extracts account numbers and earnings from PDFs using PyMuPDF
- �� **Batch Processing** - Process multiple PDFs with automatic date range mapping
- �� **Cross-Platform** - Available for Windows (.exe) and macOS (.app)

## Quick Start

### Prerequisites
- Python 3.8+
- Required packages (see requirements.txt)

### Installation
```bash
git clone https://github.com/yourusername/account-pdf-matcher.git
cd account-pdf-matcher
pip install -r requirements.txt
```

### Usage
```bash
python src/account_pdf_matcher_gui.py
```

## How It Works

1. **Select Files** - Choose your Excel file and PDF files
2. **Configure Settings** - Specify account number columns, starting row, and output columns
3. **Auto-Map Dates** - The app automatically maps PDFs to date ranges based on filenames
4. **Process** - Click "Run Matching" to extract and match data
5. **Download Results** - Get your updated Excel file with matched earnings

## File Requirements

### Excel File
- First column must contain dates
- Account number columns (user-specified range, e.g., B-D)
- Starting row for data (user-specified)

### PDF Files
- Must contain "Royalty Accounts Information" sections
- Account numbers in format: `12345` or `0000012345`
- Earnings in format: `$1,234.56`
- Filename format: `*6-YYYY.pdf` or `*12-YYYY.pdf` for auto date mapping

## Output

- **Flag Column** - "x" for matches, "M" for missing
- **Earnings Column** - Total earnings for matched accounts

## Download

- **Windows**: Download the latest `.exe` from [Releases](link-to-releases)
- **macOS**: Download the latest `.app` from [Releases](link-to-releases)

## Development

### Building from Source
```bash
# Install dependencies
pip install -r requirements.txt

# Run the app
python src/account_pdf_matcher_gui.py

# Build executable (requires PyInstaller)
pyinstaller --onefile --windowed src/account_pdf_matcher_gui.py
