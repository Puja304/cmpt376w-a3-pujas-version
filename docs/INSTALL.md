# LogLens Install and Setup

This guide walks you through downloading LogLens, finding the repository root, and running a test on the included sample file. For an overview of what LogLens does and how to use it with your own files, see the [README](../README.md).

## Requirements

* Python 3.10 or newer
* A terminal

Since LogLens only uses the Python standard library, no other dependencies are needed.

You do not need a log file of your own to complete this guide, because a sample file is included. 

## Downloading LogLens

1. Go to the main page of the LogLens GitHub repository.
2. Click the green **Code** button to open a dropdown menu.
3. Select **Download ZIP** and wait for the download to finish.
4. Extract the downloaded ZIP file.

## Finding Repository Root

In your terminal, navigate to the extracted folder that contains `loglens.py` and a `data` folder. For example:
 
```bash
cd path/to/extracted-folder
```
 
Replace `path/to/extracted-folder` with the location of the folder on your computer. This folder is the **repository root**. Run all further commands from here.

## Python Command Check

The commands in this guide use `python`. On some computers, the Python command is `python3` or `py` instead. Use whichever command starts Python 3.10 or newer on your computer.

## Running a Check

The `data` folder contains a sample file named `sample_logs.csv`. It has the column headers `timestamp`, `level`, and `message`. Any CSV you use with LogLens must have these same headers.
 
### Count all records
 
```bash
python loglens.py --file data/sample_logs.csv
```
 
Expected output:
 
```text
Records matching ALL: 6
```
 
### Count records at one level
 
Add the optional `--level` argument with one of `INFO`, `WARN`, or `ERROR` (uppercase):
 
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
 
Expected output:
 
```text
Records matching ERROR: 2
```
 
If your output matches, LogLens is ready to use. To see all available options, run:
 
```bash
python loglens.py --help
```
 
To run LogLens on your own files, see [Using LogLens](../README.md#using-loglens) in the README.

## Troubleshooting
 
| Problem | What to check |
| --- | --- |
| The `python` command is not recognized | Try `python3` or `py` instead. Make sure Python 3.10 or newer is installed. |
| The terminal cannot find `loglens.py` | You are not in the repository root. Go to the folder that contains `loglens.py` (see [Finding Repository Root](#finding-repository-root)). |
| LogLens cannot find your CSV file | Check that the path after `--file` is correct relative to the repository root and that the file name is spelled correctly (for example, `sample_logs.csv`). |
| LogLens reports a problem with the CSV | Check that the column headers are exactly `timestamp`, `level`, and `message`, and that every level is `INFO`, `WARN`, or `ERROR` in uppercase. |

If none of these steps solve the problem, see [Getting help](../README.md#getting-help) in the README.
