# How to install LogLens and use it

This is a guide to installing LogLens. It is expected to run identically on all of Windows, MacOS, and Linux. 

## Requirements

* Python 3.10 or newer
* A file containing logs from your computer or a work system.

## Downloading LogLens

Navigaate to the front page of the GitHub repository for LogLens. Clicking on the green button labelled `Code` on the right side should open up a dropdown. Select the option titled `Download ZIP` and wait for the download to finish. 

Extract the newly downloaded file and navigate to it in your terminal. Your path should end with `LogLens`. This is the root of the program, and should be where you run all further commands from.

It should resemble

```
\path\to\LogLens>
```

## Running a check

There should be a CSV file titled `sample_log.csv` in the data folder of the project directory (`path\to\LogLens\data`). Notice, it has columns titled `timestamp`, `level`, and `message`. Any CSV you wish to run must also have the same headers to work correctly. 

Run this on the sample file as a check:

```
python loglens.py --file data/sample_logs.csv
```

The output should be:
```
Records matching ALL: 6
```

Input a log level if you wish to as an argument. You may use any one of INFO, WARN, and ERROR in the following way:
  
```
python loglens.py --file data/sample_logs.csv --level ERROR
```

The output should be:
```
Records matching ERROR: 2
```

Depending on your setup, you might need use a variation of `python` such as `py` or `python3` to make these commands work. 

In case of further help with the program itself, try running:

```
python loglend.py --help
```

or equivalent 

## Problems

If you see a `file not found` error, make sure the file path you provide is correct relative to the root of the project directory you are running the program from. If the software complains about the CSV, verify the CSV you are attempting to process has the expected column headers and level types. If none of this works, open a private GitHub issue describing your CSV's fields and value types and the team can help you. 
