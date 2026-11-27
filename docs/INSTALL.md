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

or equivalent.

## Troubleshooting
 
| Problem | What to check |
| --- | --- |
| The `python` command is not recognized | Try `python3` or `py` instead. Make sure Python 3.10 or newer is installed. |
| The terminal cannot find `loglens.py` | You are not in the repository root. Go to the folder that contains `loglens.py` (see [Step 2](#step-2-go-to-the-repository-root)). |
| LogLens cannot find your CSV file | Check that the path after `--file` is correct relative to the repository root and that the file name is spelled correctly (for example, `sample_logs.csv`). |
| LogLens reports a problem with the CSV | Check that the column headers are exactly `timestamp`, `level`, and `message`, and that every level is `INFO`, `WARN`, or `ERROR` in uppercase. |
 
### Reporting a problem
 
If none of these steps solve the problem, open a GitHub issue in this repository. GitHub issues are public, so **do not attach your real log files or paste private or sensitive data.** Instead, describe the command you ran, the error message you received, and your Python version, and include a small example CSV with made-up data that reproduces the problem.
