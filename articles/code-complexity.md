# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [`scc`](https://github.com/boyter/scc), then
checks which functions are named in `tests/`.

``` r

report <- glockr::glockr_report("..")
report
#> <glockr_report> dfdiffs (R app-pkg)
#> Source:     27 files, 2452 SLOC, 41% comments
#> Tests:      test:code 0.2, 22/42 functions never named in tests
#> Complexity: 10 per 100 SLOC; top 20% of files hold 66%
#> Hotspot:    compare_values.R (42)
#> Large:      mod_upload.R (372), mod_compare.R (462), mod_select.R (449)
#> DRYness:    0.67
#> Untested:   create_deleted_data, mod_compare_ui, base_react_theme, comp_react_theme, new_react_theme, deleted_react_theme, changed_react_theme, info_react_theme, create_modified_data, create_empty_tbl, dfdiffs_fresh_theme, rename_join_col, create_new_column, mod_upload_ui, create_new_data, cross_tabyl, load_flat_file, upload_data, mod_select_ui, create_changed_data, app_ui, app_server
#> Flags:      thin tests; untested functions; split large files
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

The table below lists the source files from the highest cyclomatic
complexity (the number of independent paths through the code) to the
lowest. `compare_values.R` sits near the top because it holds the value
comparison logic, which branches on the type of each value (dates,
numbers, factors, and strings) and on the tolerance, case, and
whitespace options.

| File | Code | Comments | Complexity | Complexity per 100 lines | DRYness |
|:---|---:|---:|---:|---:|---:|
| compare_values.R | 146 | 66 | 42 | 28.8 | 0.77 |
| mod_upload.R | 372 | 56 | 28 | 7.5 | 0.55 |
| create_new_data.R | 64 | 33 | 24 | 37.5 | 0.77 |
| create_deleted_data.R | 66 | 32 | 23 | 34.8 | 0.81 |
| create_changed_data.R | 51 | 40 | 23 | 45.1 | 0.85 |
| create_modified_data.R | 48 | 37 | 22 | 45.8 | 0.80 |
| mod_compare.R | 462 | 86 | 20 | 4.3 | 0.61 |
| mod_select.R | 449 | 86 | 15 | 3.3 | 0.59 |
| react_themes.R | 155 | 31 | 12 | 7.7 | 0.40 |
| create_comparison_report.R | 151 | 43 | 10 | 6.6 | 0.64 |
| compare_summary.R | 56 | 31 | 5 | 8.9 | 0.88 |
| launch_app.R | 102 | 46 | 4 | 3.9 | 0.71 |
| launch_app_dev.R | 99 | 20 | 4 | 4.0 | 0.73 |
| compare_columns.R | 28 | 25 | 3 | 10.7 | 0.85 |
| upload_data.R | 27 | 26 | 3 | 11.1 | 0.78 |
| cross_tabyl.R | 17 | 13 | 2 | 11.8 | 0.93 |
| join_helpers.R | 20 | 36 | 1 | 5.0 | 0.72 |
| create_join_column.R | 9 | 20 | 1 | 11.1 | 0.93 |
| rename_join_col.R | 6 | 8 | 1 | 16.7 | 0.93 |
| helperfuns.R | 3 | 9 | 1 | 33.3 | 0.83 |
| launch_select_demo.R | 42 | 16 | 0 | 0.0 | 0.93 |
| compare_data.R | 20 | 22 | 0 | 0.0 | 0.85 |
| launch_upload_demo.R | 18 | 8 | 0 | 0.0 | 0.86 |
| dfdiffs_fresh_theme.R | 17 | 10 | 0 | 0.0 | 0.89 |
| data.R | 12 | 167 | 0 | 0.0 | 0.61 |
| create_empty_tbl.R | 7 | 13 | 0 | 0.0 | 0.90 |
| create_new_column.R | 5 | 19 | 0 | 0.0 | 0.83 |

## Untested functions

Any function whose name never appears in a file under `tests/` is listed
below.

- `create_deleted_data`
- `mod_compare_ui`
- `base_react_theme`
- `comp_react_theme`
- `new_react_theme`
- `deleted_react_theme`
- `changed_react_theme`
- `info_react_theme`
- `create_modified_data`
- `create_empty_tbl`
- `dfdiffs_fresh_theme`
- `rename_join_col`
- `create_new_column`
- `mod_upload_ui`
- `create_new_data`
- `cross_tabyl`
- `load_flat_file`
- `upload_data`
- `mod_select_ui`
- `create_changed_data`
- `app_ui`
- `app_server`

This list comes from a name match, not line coverage. See
[`vignette("code-health")`](https://mjfrigaard.github.io/dfdiffs/articles/code-health.md)
for line coverage with `covr`.

## Reproducing the report

To run the report yourself, install `glockr` from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

`glockr` needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
