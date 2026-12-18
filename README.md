# csv-generator

A command-line tool in C++ and Qt that generates CSV files filled with random
data. Use it to get test data for parsers, importers and load tests: from a few
rows up to a million.

## Usage

```sh
./csv-generator [-col <column_count>] [-row <row_count>] [-len <max_length>] [-enc <encoding>] -out <output_file>
```

| Option | Meaning | Default |
| --- | --- | --- |
| `-col` | Number of columns, up to 1000 | 5 |
| `-row` | Number of rows, up to 1,000,000 | 10 |
| `-len` | Maximum length of a value | 10 |
| `-enc` | Output encoding | UTF-8 |
| `-out` | Output file name | required |

Example: 10,000 rows with 8 columns

```sh
./csv-generator -col 8 -row 10000 -out data.csv
```

Pairs well with [csv-search](https://github.com/perevozchiko/csv-search), which
searches such files by column.

## Build

Needs Qt 5 and qmake.

```sh
qmake csv-generator.pro
make
```

Unit tests (Google Test) are in `tests/unitTests`.

## License

[MIT](LICENSE). The bundled Google Test in `tests/` keeps its own BSD license.
