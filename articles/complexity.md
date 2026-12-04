# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [scc](https://github.com/boyter/scc), then checks
which functions are named in `tests/`.

``` r

report <- glockr::glockr_report(rprojroot::find_package_root_file())
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value                   | Flag when        |
|:-------------------------|:------------------------|:-----------------|
| Source files             | 27                      |                  |
| Source lines of code     | 2452                    |                  |
| Comment %                | 41                      | \< 15            |
| Test:Code                | 0.2                     | \< 0.5           |
| Untested functions       | 22/42                   | \> 30%           |
| Complexity per 100 SLOC  | 10                      |                  |
| Top 20% complexity share | 66%                     |                  |
| Most complex file        | `compare_values.R` (42) | complexity \> 60 |
| Files over 300 SLOC      | 3                       | \> 0             |
| DRYness                  | 0.67                    | \< 0.6           |

Flags: thin tests; untested functions; split large files.

## Most complex files

The table below lists the ten source files with the highest cyclomatic
complexity (the number of independent paths through the code). A short
file near the top is dense; a long one is a candidate to split.

| File                       | Code | Comments | Complexity | DRYness |
|:---------------------------|-----:|---------:|-----------:|--------:|
| compare_values.R           |  146 |       66 |         42 |    0.77 |
| mod_upload.R               |  372 |       56 |         28 |    0.55 |
| create_new_data.R          |   64 |       33 |         24 |    0.77 |
| create_deleted_data.R      |   66 |       32 |         23 |    0.81 |
| create_changed_data.R      |   51 |       40 |         23 |    0.85 |
| create_modified_data.R     |   48 |       37 |         22 |    0.80 |
| mod_compare.R              |  462 |       86 |         20 |    0.61 |
| mod_select.R               |  449 |       86 |         15 |    0.59 |
| react_themes.R             |  155 |       31 |         12 |    0.40 |
| create_comparison_report.R |  151 |       43 |         10 |    0.64 |

## Untested functions

Any function or R6 class whose name never appears in a file under
`tests/` is listed below.

- `create_deleted_data`
- `base_react_theme`
- `comp_react_theme`
- `new_react_theme`
- `deleted_react_theme`
- `changed_react_theme`
- `info_react_theme`
- `mod_compare_ui`
- `create_modified_data`
- `create_empty_tbl`
- `dfdiffs_fresh_theme`
- `rename_join_col`
- `create_new_column`
- `create_new_data`
- `mod_upload_ui`
- `cross_tabyl`
- `load_flat_file`
- `upload_data`
- `mod_select_ui`
- `create_changed_data`
- `app_ui`
- `app_server`

This list comes from a name match, not line coverage. A function called
only through another function is listed, and so is a Shiny module tested
with [`testServer()`](https://rdrr.io/pkg/shiny/man/testServer.html)
under a different name. Use `covr::package_coverage()` to measure line
coverage.

The [Tests](https://mjfrigaard.github.io/dfdiffs/articles/tests.md)
article describes what the test suite covers.

## Reproducing the report

To run the report yourself, install glockr from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

glockr needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
