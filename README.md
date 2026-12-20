# Bulk QR Code Generator

Make many QR codes in one batch from an Excel file. Each QR code holds two lines of data (for example, a doctor's name and SIP number) and can show your institution logo in the middle. You download all the QR codes in one ZIP file.

**Try it:** [doctor-bulk-qr-generator.streamlit.app](https://doctor-bulk-qr-generator.streamlit.app/)

## Why this tool

Most free QR code generators make only one QR code at a time. They also do not let you download many QR codes in one file. This tool solves that problem.

Hospitals often use QR codes in place of a digital signature on documents. Each QR code needs two important data fields and the institution logo. When a hospital has hundreds of doctors, it takes a long time to make each QR code by hand.

## Who can use it

- Hospital IT teams
- Hospital system implementers
- Any person who must make many QR codes with a logo, for example as a replacement for a digital signature

## Features

- Upload one Excel file (`.xlsx`) and make one QR code for each row.
- Put your institution logo in the middle of each QR code (PNG, JPG or JPEG). The logo is optional.
- High error correction (level H), so the QR code stays readable with the logo on it.
- Each file name comes from the data in the row (for example `dr. Ani_SIP-123.png`).
- Download all QR codes in one ZIP file.
- Maximum upload size is 5 MB for each file.

## How to use

1. Prepare an Excel file (`.xlsx`):
   - Row 1 is the header row (for example `Nama` and `SIP`). The app does not make a QR code for this row.
   - Column A is the first line of the QR code (for example, the doctor name).
   - Column B is the second line of the QR code (for example, the SIP number).
   - The app ignores all other columns.

   | Nama | SIP |
   |---|---|
   | dr. Ani Wijaya | SIP-001/2026 |
   | dr. Budi Santoso | SIP-002/2026 |

2. Open the app.
3. Upload the Excel file.
4. Upload your institution logo (optional).
5. Click **Generate QR Codes**.
6. Click **Download Semua QR (ZIP)**.

When a person scans a QR code, it shows the two lines of text:

```
dr. Ani Wijaya
SIP-001/2026
```

## Run on your own computer

Use this option if your institution does not permit you to upload data to an outside server.

**Requirements:** Python 3.9 or later.

```bash
git clone https://github.com/ReincZ/Bulk-QR-Code-Generator.git
cd Bulk-QR-Code-Generator
pip install -r requirements.txt
streamlit run app.py
```

The app opens in your browser at `http://localhost:8501`.

## Data privacy

- The online version runs on Streamlit Community Cloud. The files that you upload go to the Streamlit server while the app makes the QR codes.
- The app deletes the QR images and the ZIP file after it makes the download.
- If your data is confidential, run the app on your own computer (see above).

## Tech stack

- [Streamlit](https://streamlit.io/): web interface
- [qrcode](https://pypi.org/project/qrcode/): QR code generation
- [Pillow](https://pypi.org/project/pillow/): logo placement
- [pandas](https://pandas.pydata.org/) and [openpyxl](https://pypi.org/project/openpyxl/): Excel reading
- [pathvalidate](https://pypi.org/project/pathvalidate/): safe file names

## Project structure

```
Bulk-QR-Code-Generator/
├── app.py              # Streamlit app and QR code logic
├── requirements.txt    # Python packages
├── .streamlit/         # Streamlit settings
├── LICENSE
└── README.md
```

## Future development

- Make the tool easy for other people to use, for example as a hosted web app or a desktop app.
- Let the user select which columns go into the QR code.
- Let the user change the logo size and the QR code colors.

## License

This project uses the [MIT License](LICENSE). Anyone can use, change and share it.

## Author

**Faustine Anugerah**
[LinkedIn](https://www.linkedin.com/in/faustine-a-s/)
