# LogLens - understand your logs better

LogLens is a simple program to help count your log records across different levels of problems. It is useful for developers, IT staff, customers, and anyone with a computer. Without requiring extensive knowledge about logs, it helps identify the counts for various level of problems, which can help further your understanding of the issues in your software. Since it doesn't upload or edit any data, your files remain completely secure. 

## Requirements

The program should run on any device running Windows, MacOS, or Linux with Python 3.10 or higher installed.

## Getting started

Download the files from this repository as a ZIP file and extract its contents. Navigate to the project directory that was extracted using your terminal, which will be the root of the directory. Refer to the [Installation Guide](docs/INSTALL.md) for more detailed instructions on the same.

## Input format

The program takes in CSV files as inputs. Each CSV must have the following: 
- Columns titled  `timestamp`, `level`, and `message` exactly
- The column `level` containing values that are one of [`INFO1`, `WARN`, `ERROR`]. These are the only levels supported to get specific information for. Without it, the functionality will be limited

## Using LogLens

Once you are at the root of the project directory, move your CSV file to the `data` folder of the project directory, where the `sample_log.csv` currently is. 

Then use the following to see cumulative record counts:

```
python loglens --file data/YourLog.csv
```

and this to see a specific level

```
python loglens --file data/YourLog.csv --level <TARGET_LEVEL>
```

The software scans your log, counts all records or those of the level you specify, and prints the output to the terminal. Since it doesn't edit or upload the files, it is safe to run on sensitive files such as production logs as well. 

## Questions

In case of problems running this program, contact the developers or create a GitHub issue with a description of the problem encountered.
