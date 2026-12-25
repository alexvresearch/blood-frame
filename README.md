this was split from blood-data

df is a pandas style table library

depends on blood-array and csv

mit license is in license

Tables keep a row index: the default `RangeIndex`, a labelled `Index`, or a `MultiIndex`. Column names may have more than one level. Columns include timezone-aware timestamps, categories, nested lists, and nested records.

`to_parquet` writes uncompressed PLAIN Parquet. `read_parquet` reads uncompressed PLAIN files with boolean, int32, int64, double, and byte-array columns. `to_excel` writes a one-sheet `.xlsx` workbook. `read_excel` reads the first sheet of a workbook whose ZIP parts are stored or deflated.

Inner, left, and right merges use a hash join. `drop_duplicates` on one `int64` column uses a hash set. `filter` gathers kept rows in one pass.

Named time zones cover UTC, fixed offsets, and a set of civil zones with daylight-saving rules. The full IANA database is not included. Parquet dictionary pages, compressed codecs, and nested Parquet schemas are not read. Excel styles, extra sheets, and date serials are not interpreted.
