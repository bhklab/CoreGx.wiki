## TreatmentResponseExperiment

### Object Design

TODO::

### Object Dimensions

A `TreatmentResponseExperiment` (`TRE`) has list-like and table-like behaviors. For table-like behaviors, rows are defined by one or more key columns which uniquely identify each row of the `data.table` in the `rowData` slot. These columns are referred to as the `rowIDs` and are concatenated together with the ':' character to make pseudo-`rownames`. The same is true for the `colData` table, with associated `colIDs` and pseudo-`colnames`.

Use of such pseudo-`dimnames` allows a `TRE` to be subset analogously to a base `data.frame` by specifying the dimension names of the "rows" or "columns" of the object. As a result the `[` method exploits the table-like behaviours of the object. In addition to `data.frame` like subsets, two additional mechanism for subsetting have been implemented. Firstly, pseudo-`dimnames` can be specified using `glob` or `regex` patterns, which are matched against the pseudo-`dimnames` before returning the subset. Secondly, the `[` method allows use of `data.table` style subsets using expressions, with the caveat that any expression subset queries need to be wrapped in `.(<expr>)` to protect calls from early evaluation during S4-method dispatch.

The `assays` slot of a `TRE` contains the measurements of interest in the object and posses list-like behaviors. You can access and assign an assay via the `$` and `[[` methods. However, table-like subsets on the object via `[` or `subset` do the necessary internal work to subset each item in the `assays` list as well.

### Assay Index

The assay index table was introduced to allow aggregation operations over `rowKey` and `colKey` values to be stored inside a `TreatmentResponseExperiment`. Previously assays were keyed directly by the values of `rowKey` and `colKey` and thus no assay could store a summary over the `rowID` or `colID` columns. This effectively made it impossible to store interesting summaries, for example summaries over dose or replicates, inside a `TreatmentResponseExperiment` object.

To resolve this issue, two additional pieces of structural metadata have been added to the `.intern` slot. The `assayIndex` is a table which maps from `rowKey` and `colKey` combinations to an integer key for each assay table. 