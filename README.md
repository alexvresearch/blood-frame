this was split from blood-data

df is a pandas style table library

depends on blood-array and csv

mit license is in license

Tables keep a row index: the default `RangeIndex`, a labelled `Index`, or a `MultiIndex`. Column names may have more than one level. Columns include timezone-aware timestamps, categories, nested lists, and nested records.

`to_parquet` writes uncompressed PLAIN Parquet. `to_parquet_codec` can write Snappy, gzip, LZO with matches, LZ4, zstd, or LZ4_RAW. `read_parquet` reads those codecs, dictionary pages, and nested LIST and MAP columns. `to_excel` writes a one-sheet `.xlsx` workbook with Excel date serials. `to_excel_sheets` writes several sheets, and `to_excel_opts` can omit the header or write the index. `read_excel` and `read_excel_opts` read stored or deflated workbooks, extra sheets, date-formatted cells, skipped rows, selected columns, a row cap, and missing-value markers.

Inner, left, and right merges use a hash join. `drop_duplicates` on one `int64` column uses a hash set. `filter` gathers kept rows in one pass.

Time zones use the IANA names, POSIX rules, and TZif transition history from the installed time zone database, plus UTC and fixed offsets. `read_json` and `read_json_nested` keep nested lists and objects as typed values, including numbers and booleans. `json_normalize` flattens struct columns. Excel styles beyond date formats and Brotli Parquet are still missing. `count`, `isna`, `notna`, `ffill`, `bfill`, `rank`, and numeric `replace_num` work on whole tables. This is not a complete pandas API.
