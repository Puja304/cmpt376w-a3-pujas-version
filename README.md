# LogLens - Understand Your Logs Better

LogLens is a simple python script to help count your log records in a CSV file, at every level and specific log levels. 

This program should be helpful for those new to Computing and IT as it helps distill logs to easy-to-understand statistics and can be therefore be useful in identifying problems. 

LogLens runs entirely on your computer. It reads your CSV file but does not change, upload, or store it anywhere else.

## Requirements

- Python 3.10 or newer
- A terminal

## Getting started

1. Download the files from this repository as a ZIP file and extract its contents.
2. In your terminal, navigate to the extracted folder that contains `loglens.py`. This folder is the **repository root**. Run all LogLens commands from here.


For step-by-step setup instructions and a test run using the included sample data, see the [Installation Guide](docs/INSTALL.md). 

## Input format

The program takes in CSV files as inputs. Each CSV must have the following: 
- Columns titled  `timestamp`, `level`, and `message` exactly
- The column `level` containing values that are one of [`INFO1`, `WARN`, `ERROR`] in uppercase. These are the only levels supported to get targeted information for. Without it, the functionality will be limited

## Using LogLens

Once you are at the root of the project directory, move your CSV file to the `data` folder of the project directory, where the `sample_log.csv` currently is (You can also keep the file elsewhere and give its path relative to the repository root). 

> **Note:** The examples use `python`. On some computers, the Python command is `python3` or `py` instead.

Then use the following to see cumulative record counts:

```
python loglens.py --file data/YourLog.csv
```

with `YourLog.csv` being replace by the actual name of your file

Run this to see counts for a specific level

```
python loglens.py --file data/YourLog.csv --level <TARGET_LEVEL>
```

with <TARGET_LEVEL> being replaced by one of INFO, WARN, and, ERROR. 

The software scans your log, counts all records or those of the level you specify, and prints the output to the terminal. Since it doesn't edit or upload the files, it is safe to run on sensitive files such as production logs as well. 

## Getting help
 
If LogLens does not run as expected, first check the [troubleshooting section](docs/INSTALL.md#troubleshooting) of the Installation Guide.
 
If you still need help, open a GitHub issue in this repository. GitHub issues are public, so **do not attach your real log files or paste private or sensitive data.** Instead, include:
 
- The command you ran
- The error message or output you received
- Your Python version
- A small example CSV with made-up data that reproduces the problem
