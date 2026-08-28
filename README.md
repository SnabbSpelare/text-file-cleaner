# Text File Cleaner

A small Python script for cleaning and normalizing text-based files.

## Features

* Normalizes different quotation marks to `"`.
* Replaces `\` with `/`.
* Replaces tabs and repeated whitespace with a single space.
* Removes leading and trailing whitespace.
* Removes empty lines.
* Processes multiple files in one run.
* Never overwrites the original files.
* Creates a new cleaned file with a randomized number in its name.

## Requirements

Python 3.

No external packages are required.

## Usage

Run the script:

```text
python3 text_file_cleaner.py
```

On Windows:

```text
py text_file_cleaner.py
```

Press **Enter** when asked for a directory to use the folder containing the script.

The script will display up to 10 supported text files. Select files using their numbers, for example:

```text
1
```

or:

```text
1,3,5
```

You can also enter an exact filename.

Press **Enter** on an empty selection when you are finished choosing files.

The cleaned files are created in the same directory.

## Supported File Types

The file preview recognizes:

```text
.txt
.cfg
.ini
.log
.csv
.tsv
.json
.xml
.yaml
.yml
.md
.rst
.toml
```

Other files can still be selected by entering their exact filename.

## Output

Original files are left unchanged.

For example:

```text
example.txt
```

may become:

```text
example_cleaned_123456.txt
```

## License

See the repository license for usage and distribution terms.
