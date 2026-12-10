# Code health

## Tests

The tests are in two layers:

- Unit tests (`testthat`): the comparison functions
  ([`compare_values()`](https://mjfrigaard.github.io/dfdiffs/reference/compare_values.md),
  [`compare_columns()`](https://mjfrigaard.github.io/dfdiffs/reference/compare_columns.md),
  [`compare_summary()`](https://mjfrigaard.github.io/dfdiffs/reference/compare_summary.md),
  [`compare_data()`](https://mjfrigaard.github.io/dfdiffs/reference/compare_data.md),
  [`create_comparison_report()`](https://mjfrigaard.github.io/dfdiffs/reference/create_comparison_report.md))
  and the join helpers, run on small fixture data frames with nothing
  mocked, plus checks that each launch function builds a `shiny.appobj`
- Module tests
  ([`shiny::testServer()`](https://rdrr.io/pkg/shiny/man/testServer.html)):
  the upload, select, and compare modules, which check the uploaded
  data, the joined base and compare data, and the report download

Run the tests, then measure line coverage with `covr`:

``` r

testthat::test_local("..", reporter = "summary", stop_on_failure = FALSE)
#> compare_columns: ..........
#> compare_data: ......
#> compare_summary: ................
#> compare_values: .................................
#> create_comparison_report: .....
#> join_helpers: ............
#> launch_app: ....
#> mod_compare:
#> Loading required package: shiny
#> ............
#> mod_select: ..........
#> mod_upload: ..........
#> 
#> ══ DONE ════════════════════════════════════════════════════════════════════════
```

``` r

cov <- covr::package_coverage("..")
cov
#> dfdiffs Coverage: 68.70%
#> R/create_empty_tbl.R: 0.00%
#> R/create_new_column.R: 0.00%
#> R/cross_tabyl.R: 0.00%
#> R/rename_join_col.R: 0.00%
#> R/create_modified_data.R: 16.28%
#> R/react_themes.R: 24.37%
#> R/create_new_data.R: 27.87%
#> R/create_deleted_data.R: 28.57%
#> R/create_changed_data.R: 28.89%
#> R/launch_app_dev.R: 48.57%
#> R/launch_app.R: 51.43%
#> R/mod_compare.R: 60.77%
#> R/launch_select_demo.R: 67.74%
#> R/upload_data.R: 68.42%
#> R/mod_upload.R: 86.17%
#> R/launch_upload_demo.R: 91.67%
#> R/compare_values.R: 92.52%
#> R/mod_select.R: 92.64%
#> R/create_comparison_report.R: 92.91%
#> R/compare_summary.R: 93.18%
#> R/compare_columns.R: 100.00%
#> R/compare_data.R: 100.00%
#> R/create_join_column.R: 100.00%
#> R/dfdiffs_fresh_theme.R: 100.00%
#> R/helperfuns.R: 100.00%
#> R/join_helpers.R: 100.00%
```

``` r

covr::zero_coverage(cov)
#>                          filename                functions line value
#> 76            R/compare_summary.R    print.dfdiffs_summary   86     0
#> 77            R/compare_summary.R    print.dfdiffs_summary   87     0
#> 78            R/compare_summary.R    print.dfdiffs_summary   88     0
#> 95             R/compare_values.R           compare_values   57     0
#> 123            R/compare_values.R              class_diffs  104     0
#> 124            R/compare_values.R              class_diffs  105     0
#> 147            R/compare_values.R       diff_values_by_key  168     0
#> 148            R/compare_values.R       diff_values_by_key  169     0
#> 149            R/compare_values.R       diff_values_by_key  170     0
#> 150            R/compare_values.R       diff_values_by_key  171     0
#> 181            R/compare_values.R       diff_values_by_key  219     0
#> 188       R/create_changed_data.R      create_changed_data   35     0
#> 191       R/create_changed_data.R      create_changed_data   41     0
#> 192       R/create_changed_data.R      create_changed_data   42     0
#> 197       R/create_changed_data.R      create_changed_data   50     0
#> 198       R/create_changed_data.R      create_changed_data   51     0
#> 199       R/create_changed_data.R      create_changed_data   52     0
#> 204       R/create_changed_data.R      create_changed_data   58     0
#> 205       R/create_changed_data.R      create_changed_data   60     0
#> 206       R/create_changed_data.R      create_changed_data   61     0
#> 207       R/create_changed_data.R      create_changed_data   62     0
#> 208       R/create_changed_data.R      create_changed_data   63     0
#> 209       R/create_changed_data.R      create_changed_data   64     0
#> 210       R/create_changed_data.R      create_changed_data   65     0
#> 211       R/create_changed_data.R      create_changed_data   67     0
#> 212       R/create_changed_data.R      create_changed_data   68     0
#> 213       R/create_changed_data.R      create_changed_data   69     0
#> 214       R/create_changed_data.R      create_changed_data   70     0
#> 215       R/create_changed_data.R      create_changed_data   72     0
#> 216       R/create_changed_data.R      create_changed_data   73     0
#> 217       R/create_changed_data.R      create_changed_data   74     0
#> 218       R/create_changed_data.R      create_changed_data   75     0
#> 219       R/create_changed_data.R      create_changed_data   77     0
#> 220       R/create_changed_data.R      create_changed_data   78     0
#> 221       R/create_changed_data.R      create_changed_data   79     0
#> 222       R/create_changed_data.R      create_changed_data   80     0
#> 223       R/create_changed_data.R      create_changed_data   81     0
#> 224       R/create_changed_data.R      create_changed_data   82     0
#> 225       R/create_changed_data.R      create_changed_data   84     0
#> 226       R/create_changed_data.R      create_changed_data   85     0
#> 227       R/create_changed_data.R      create_changed_data   86     0
#> 228       R/create_changed_data.R      create_changed_data   87     0
#> 229       R/create_changed_data.R      create_changed_data   88     0
#> 244  R/create_comparison_report.R create_comparison_report   42     0
#> 247  R/create_comparison_report.R create_comparison_report   48     0
#> 250  R/create_comparison_report.R create_comparison_report   54     0
#> 251  R/create_comparison_report.R create_comparison_report   55     0
#> 252  R/create_comparison_report.R create_comparison_report   56     0
#> 255  R/create_comparison_report.R create_comparison_report   62     0
#> 256  R/create_comparison_report.R create_comparison_report   63     0
#> 257  R/create_comparison_report.R create_comparison_report   64     0
#> 258  R/create_comparison_report.R create_comparison_report   65     0
#> 366       R/create_deleted_data.R      create_deleted_data   30     0
#> 367       R/create_deleted_data.R      create_deleted_data   31     0
#> 368       R/create_deleted_data.R      create_deleted_data   32     0
#> 369       R/create_deleted_data.R      create_deleted_data   33     0
#> 370       R/create_deleted_data.R      create_deleted_data   34     0
#> 375       R/create_deleted_data.R      create_deleted_data   41     0
#> 376       R/create_deleted_data.R      create_deleted_data   42     0
#> 377       R/create_deleted_data.R      create_deleted_data   43     0
#> 378       R/create_deleted_data.R      create_deleted_data   44     0
#> 385       R/create_deleted_data.R      create_deleted_data   53     0
#> 386       R/create_deleted_data.R      create_deleted_data   55     0
#> 387       R/create_deleted_data.R      create_deleted_data   56     0
#> 388       R/create_deleted_data.R      create_deleted_data   57     0
#> 389       R/create_deleted_data.R      create_deleted_data   58     0
#> 390       R/create_deleted_data.R      create_deleted_data   59     0
#> 391       R/create_deleted_data.R      create_deleted_data   60     0
#> 392       R/create_deleted_data.R      create_deleted_data   61     0
#> 393       R/create_deleted_data.R      create_deleted_data   62     0
#> 394       R/create_deleted_data.R      create_deleted_data   64     0
#> 395       R/create_deleted_data.R      create_deleted_data   65     0
#> 396       R/create_deleted_data.R      create_deleted_data   66     0
#> 397       R/create_deleted_data.R      create_deleted_data   67     0
#> 398       R/create_deleted_data.R      create_deleted_data   68     0
#> 399       R/create_deleted_data.R      create_deleted_data   69     0
#> 400       R/create_deleted_data.R      create_deleted_data   72     0
#> 401       R/create_deleted_data.R      create_deleted_data   73     0
#> 402       R/create_deleted_data.R      create_deleted_data   74     0
#> 403       R/create_deleted_data.R      create_deleted_data   75     0
#> 404       R/create_deleted_data.R      create_deleted_data   76     0
#> 405       R/create_deleted_data.R      create_deleted_data   77     0
#> 406       R/create_deleted_data.R      create_deleted_data   80     0
#> 407       R/create_deleted_data.R      create_deleted_data   81     0
#> 408       R/create_deleted_data.R      create_deleted_data   82     0
#> 409       R/create_deleted_data.R      create_deleted_data   83     0
#> 410       R/create_deleted_data.R      create_deleted_data   84     0
#> 411       R/create_deleted_data.R      create_deleted_data   85     0
#> 412       R/create_deleted_data.R      create_deleted_data   86     0
#> 413       R/create_deleted_data.R      create_deleted_data   87     0
#> 414       R/create_deleted_data.R      create_deleted_data   89     0
#> 415       R/create_deleted_data.R      create_deleted_data   90     0
#> 416       R/create_deleted_data.R      create_deleted_data   91     0
#> 417       R/create_deleted_data.R      create_deleted_data   92     0
#> 418       R/create_deleted_data.R      create_deleted_data   93     0
#> 419       R/create_deleted_data.R      create_deleted_data   94     0
#> 420       R/create_deleted_data.R      create_deleted_data   95     0
#> 422          R/create_empty_tbl.R         create_empty_tbl   15     0
#> 423          R/create_empty_tbl.R         create_empty_tbl   16     0
#> 424          R/create_empty_tbl.R         create_empty_tbl   17     0
#> 425          R/create_empty_tbl.R         create_empty_tbl   18     0
#> 426          R/create_empty_tbl.R         create_empty_tbl   19     0
#> 436      R/create_modified_data.R     create_modified_data   34     0
#> 437      R/create_modified_data.R     create_modified_data   35     0
#> 441      R/create_modified_data.R     create_modified_data   43     0
#> 442      R/create_modified_data.R     create_modified_data   45     0
#> 443      R/create_modified_data.R     create_modified_data   46     0
#> 444      R/create_modified_data.R     create_modified_data   47     0
#> 445      R/create_modified_data.R     create_modified_data   49     0
#> 446      R/create_modified_data.R     create_modified_data   51     0
#> 447      R/create_modified_data.R     create_modified_data   52     0
#> 448      R/create_modified_data.R     create_modified_data   53     0
#> 449      R/create_modified_data.R     create_modified_data   55     0
#> 450      R/create_modified_data.R     create_modified_data   57     0
#> 451      R/create_modified_data.R     create_modified_data   58     0
#> 452      R/create_modified_data.R     create_modified_data   59     0
#> 453      R/create_modified_data.R     create_modified_data   60     0
#> 454      R/create_modified_data.R     create_modified_data   61     0
#> 455      R/create_modified_data.R     create_modified_data   63     0
#> 456      R/create_modified_data.R     create_modified_data   65     0
#> 457      R/create_modified_data.R     create_modified_data   66     0
#> 458      R/create_modified_data.R     create_modified_data   67     0
#> 459      R/create_modified_data.R     create_modified_data   69     0
#> 460      R/create_modified_data.R     create_modified_data   71     0
#> 461      R/create_modified_data.R     create_modified_data   72     0
#> 462      R/create_modified_data.R     create_modified_data   73     0
#> 463      R/create_modified_data.R     create_modified_data   75     0
#> 464      R/create_modified_data.R     create_modified_data   77     0
#> 465      R/create_modified_data.R     create_modified_data   78     0
#> 466      R/create_modified_data.R     create_modified_data   79     0
#> 467      R/create_modified_data.R     create_modified_data   80     0
#> 468      R/create_modified_data.R     create_modified_data   81     0
#> 469      R/create_modified_data.R     create_modified_data   83     0
#> 470      R/create_modified_data.R     create_modified_data   85     0
#> 471      R/create_modified_data.R     create_modified_data   86     0
#> 472      R/create_modified_data.R     create_modified_data   87     0
#> 473      R/create_modified_data.R     create_modified_data   88     0
#> 474      R/create_modified_data.R     create_modified_data   89     0
#> 477         R/create_new_column.R        create_new_column   21     0
#> 478         R/create_new_column.R        create_new_column   22     0
#> 479         R/create_new_column.R        create_new_column   23     0
#> 487           R/create_new_data.R          create_new_data   32     0
#> 488           R/create_new_data.R          create_new_data   33     0
#> 489           R/create_new_data.R          create_new_data   34     0
#> 490           R/create_new_data.R          create_new_data   35     0
#> 491           R/create_new_data.R          create_new_data   36     0
#> 496           R/create_new_data.R          create_new_data   43     0
#> 497           R/create_new_data.R          create_new_data   44     0
#> 498           R/create_new_data.R          create_new_data   45     0
#> 499           R/create_new_data.R          create_new_data   46     0
#> 505           R/create_new_data.R          create_new_data   53     0
#> 506           R/create_new_data.R          create_new_data   55     0
#> 507           R/create_new_data.R          create_new_data   56     0
#> 508           R/create_new_data.R          create_new_data   57     0
#> 509           R/create_new_data.R          create_new_data   58     0
#> 510           R/create_new_data.R          create_new_data   59     0
#> 511           R/create_new_data.R          create_new_data   60     0
#> 512           R/create_new_data.R          create_new_data   61     0
#> 513           R/create_new_data.R          create_new_data   64     0
#> 514           R/create_new_data.R          create_new_data   65     0
#> 515           R/create_new_data.R          create_new_data   66     0
#> 516           R/create_new_data.R          create_new_data   67     0
#> 517           R/create_new_data.R          create_new_data   68     0
#> 518           R/create_new_data.R          create_new_data   69     0
#> 519           R/create_new_data.R          create_new_data   72     0
#> 520           R/create_new_data.R          create_new_data   73     0
#> 521           R/create_new_data.R          create_new_data   74     0
#> 522           R/create_new_data.R          create_new_data   75     0
#> 523           R/create_new_data.R          create_new_data   76     0
#> 524           R/create_new_data.R          create_new_data   77     0
#> 525           R/create_new_data.R          create_new_data   80     0
#> 526           R/create_new_data.R          create_new_data   81     0
#> 527           R/create_new_data.R          create_new_data   82     0
#> 528           R/create_new_data.R          create_new_data   83     0
#> 529           R/create_new_data.R          create_new_data   84     0
#> 530           R/create_new_data.R          create_new_data   85     0
#> 531           R/create_new_data.R          create_new_data   86     0
#> 532           R/create_new_data.R          create_new_data   87     0
#> 533           R/create_new_data.R          create_new_data   89     0
#> 534           R/create_new_data.R          create_new_data   90     0
#> 535           R/create_new_data.R          create_new_data   91     0
#> 536           R/create_new_data.R          create_new_data   92     0
#> 537           R/create_new_data.R          create_new_data   93     0
#> 538           R/create_new_data.R          create_new_data   94     0
#> 539           R/create_new_data.R          create_new_data   95     0
#> 541               R/cross_tabyl.R              cross_tabyl   15     0
#> 542               R/cross_tabyl.R              cross_tabyl   16     0
#> 543               R/cross_tabyl.R              cross_tabyl   17     0
#> 544               R/cross_tabyl.R              cross_tabyl   18     0
#> 545               R/cross_tabyl.R              cross_tabyl   19     0
#> 546               R/cross_tabyl.R              cross_tabyl   20     0
#> 547               R/cross_tabyl.R              cross_tabyl   21     0
#> 548               R/cross_tabyl.R              cross_tabyl   22     0
#> 549               R/cross_tabyl.R              cross_tabyl   23     0
#> 550               R/cross_tabyl.R              cross_tabyl   24     0
#> 551               R/cross_tabyl.R              cross_tabyl   26     0
#> 552               R/cross_tabyl.R              cross_tabyl   27     0
#> 553               R/cross_tabyl.R              cross_tabyl   29     0
#> 614            R/launch_app_dev.R           launch_app_dev   59     0
#> 615            R/launch_app_dev.R           launch_app_dev   60     0
#> 616            R/launch_app_dev.R           launch_app_dev   63     0
#> 617            R/launch_app_dev.R           launch_app_dev   65     0
#> 618            R/launch_app_dev.R           launch_app_dev   66     0
#> 619            R/launch_app_dev.R           launch_app_dev   67     0
#> 620            R/launch_app_dev.R           launch_app_dev   68     0
#> 621            R/launch_app_dev.R           launch_app_dev   69     0
#> 622            R/launch_app_dev.R           launch_app_dev   72     0
#> 623            R/launch_app_dev.R           launch_app_dev   73     0
#> 624            R/launch_app_dev.R           launch_app_dev   74     0
#> 625            R/launch_app_dev.R           launch_app_dev   75     0
#> 626            R/launch_app_dev.R           launch_app_dev   76     0
#> 627            R/launch_app_dev.R           launch_app_dev   79     0
#> 628            R/launch_app_dev.R           launch_app_dev   80     0
#> 629            R/launch_app_dev.R           launch_app_dev   81     0
#> 630            R/launch_app_dev.R           launch_app_dev   82     0
#> 631            R/launch_app_dev.R           launch_app_dev   84     0
#> 632            R/launch_app_dev.R           launch_app_dev   85     0
#> 633            R/launch_app_dev.R           launch_app_dev   86     0
#> 634            R/launch_app_dev.R           launch_app_dev   87     0
#> 635            R/launch_app_dev.R           launch_app_dev   88     0
#> 636            R/launch_app_dev.R           launch_app_dev   90     0
#> 637            R/launch_app_dev.R           launch_app_dev   91     0
#> 638            R/launch_app_dev.R           launch_app_dev   93     0
#> 639            R/launch_app_dev.R           launch_app_dev   96     0
#> 640            R/launch_app_dev.R           launch_app_dev   98     0
#> 641            R/launch_app_dev.R           launch_app_dev   99     0
#> 642            R/launch_app_dev.R           launch_app_dev  100     0
#> 643            R/launch_app_dev.R           launch_app_dev  102     0
#> 644            R/launch_app_dev.R           launch_app_dev  104     0
#> 645            R/launch_app_dev.R           launch_app_dev  107     0
#> 646            R/launch_app_dev.R           launch_app_dev  109     0
#> 647            R/launch_app_dev.R           launch_app_dev  110     0
#> 648            R/launch_app_dev.R           launch_app_dev  112     0
#> 649            R/launch_app_dev.R           launch_app_dev  114     0
#> 683                R/launch_app.R               app_server   68     0
#> 684                R/launch_app.R               app_server   69     0
#> 685                R/launch_app.R               app_server   72     0
#> 686                R/launch_app.R               app_server   74     0
#> 687                R/launch_app.R               app_server   75     0
#> 688                R/launch_app.R               app_server   76     0
#> 689                R/launch_app.R               app_server   77     0
#> 690                R/launch_app.R               app_server   80     0
#> 691                R/launch_app.R               app_server   81     0
#> 692                R/launch_app.R               app_server   82     0
#> 693                R/launch_app.R               app_server   83     0
#> 694                R/launch_app.R               app_server   87     0
#> 695                R/launch_app.R               app_server   88     0
#> 696                R/launch_app.R               app_server   89     0
#> 697                R/launch_app.R               app_server   90     0
#> 698                R/launch_app.R               app_server   92     0
#> 699                R/launch_app.R               app_server   93     0
#> 700                R/launch_app.R               app_server   94     0
#> 701                R/launch_app.R               app_server   95     0
#> 702                R/launch_app.R               app_server   96     0
#> 703                R/launch_app.R               app_server   98     0
#> 704                R/launch_app.R               app_server   99     0
#> 705                R/launch_app.R               app_server  101     0
#> 706                R/launch_app.R               app_server  106     0
#> 707                R/launch_app.R               app_server  108     0
#> 708                R/launch_app.R               app_server  109     0
#> 709                R/launch_app.R               app_server  110     0
#> 710                R/launch_app.R               app_server  112     0
#> 711                R/launch_app.R               app_server  114     0
#> 712                R/launch_app.R               app_server  118     0
#> 713                R/launch_app.R               app_server  120     0
#> 714                R/launch_app.R               app_server  121     0
#> 715                R/launch_app.R               app_server  123     0
#> 716                R/launch_app.R               app_server  125     0
#> 741        R/launch_select_demo.R       launch_select_demo   41     0
#> 742        R/launch_select_demo.R       launch_select_demo   43     0
#> 743        R/launch_select_demo.R       launch_select_demo   44     0
#> 744        R/launch_select_demo.R       launch_select_demo   46     0
#> 745        R/launch_select_demo.R       launch_select_demo   47     0
#> 746        R/launch_select_demo.R       launch_select_demo   48     0
#> 747        R/launch_select_demo.R       launch_select_demo   49     0
#> 748        R/launch_select_demo.R       launch_select_demo   50     0
#> 749        R/launch_select_demo.R       launch_select_demo   51     0
#> 750        R/launch_select_demo.R       launch_select_demo   52     0
#> 762        R/launch_upload_demo.R       launch_upload_demo   22     0
#> 893               R/mod_compare.R       mod_compare_server  233     0
#> 894               R/mod_compare.R       mod_compare_server  234     0
#> 895               R/mod_compare.R       mod_compare_server  235     0
#> 896               R/mod_compare.R       mod_compare_server  238     0
#> 897               R/mod_compare.R       mod_compare_server  239     0
#> 898               R/mod_compare.R       mod_compare_server  240     0
#> 936               R/mod_compare.R       mod_compare_server  303     0
#> 937               R/mod_compare.R       mod_compare_server  304     0
#> 938               R/mod_compare.R       mod_compare_server  305     0
#> 941               R/mod_compare.R       mod_compare_server  312     0
#> 942               R/mod_compare.R       mod_compare_server  313     0
#> 943               R/mod_compare.R       mod_compare_server  314     0
#> 944               R/mod_compare.R       mod_compare_server  315     0
#> 945               R/mod_compare.R       mod_compare_server  316     0
#> 946               R/mod_compare.R       mod_compare_server  317     0
#> 947               R/mod_compare.R       mod_compare_server  318     0
#> 948               R/mod_compare.R       mod_compare_server  319     0
#> 949               R/mod_compare.R       mod_compare_server  320     0
#> 950               R/mod_compare.R       mod_compare_server  321     0
#> 951               R/mod_compare.R       mod_compare_server  322     0
#> 952               R/mod_compare.R       mod_compare_server  323     0
#> 953               R/mod_compare.R       mod_compare_server  324     0
#> 960               R/mod_compare.R       mod_compare_server  341     0
#> 961               R/mod_compare.R       mod_compare_server  342     0
#> 962               R/mod_compare.R       mod_compare_server  343     0
#> 965               R/mod_compare.R       mod_compare_server  350     0
#> 966               R/mod_compare.R       mod_compare_server  351     0
#> 967               R/mod_compare.R       mod_compare_server  352     0
#> 968               R/mod_compare.R       mod_compare_server  353     0
#> 969               R/mod_compare.R       mod_compare_server  354     0
#> 970               R/mod_compare.R       mod_compare_server  355     0
#> 971               R/mod_compare.R       mod_compare_server  356     0
#> 972               R/mod_compare.R       mod_compare_server  357     0
#> 973               R/mod_compare.R       mod_compare_server  358     0
#> 974               R/mod_compare.R       mod_compare_server  359     0
#> 975               R/mod_compare.R       mod_compare_server  360     0
#> 976               R/mod_compare.R       mod_compare_server  361     0
#> 985               R/mod_compare.R       mod_compare_server  384     0
#> 986               R/mod_compare.R       mod_compare_server  385     0
#> 987               R/mod_compare.R       mod_compare_server  386     0
#> 988               R/mod_compare.R       mod_compare_server  387     0
#> 989               R/mod_compare.R       mod_compare_server  388     0
#> 992               R/mod_compare.R       mod_compare_server  395     0
#> 993               R/mod_compare.R       mod_compare_server  396     0
#> 994               R/mod_compare.R       mod_compare_server  397     0
#> 996               R/mod_compare.R       mod_compare_server  404     0
#> 997               R/mod_compare.R       mod_compare_server  405     0
#> 998               R/mod_compare.R       mod_compare_server  406     0
#> 999               R/mod_compare.R       mod_compare_server  407     0
#> 1000              R/mod_compare.R       mod_compare_server  408     0
#> 1001              R/mod_compare.R       mod_compare_server  409     0
#> 1002              R/mod_compare.R       mod_compare_server  410     0
#> 1003              R/mod_compare.R       mod_compare_server  411     0
#> 1004              R/mod_compare.R       mod_compare_server  412     0
#> 1005              R/mod_compare.R       mod_compare_server  413     0
#> 1006              R/mod_compare.R       mod_compare_server  414     0
#> 1007              R/mod_compare.R       mod_compare_server  415     0
#> 1008              R/mod_compare.R       mod_compare_server  416     0
#> 1009              R/mod_compare.R       mod_compare_server  420     0
#> 1010              R/mod_compare.R       mod_compare_server  421     0
#> 1011              R/mod_compare.R       mod_compare_server  422     0
#> 1012              R/mod_compare.R       mod_compare_server  424     0
#> 1013              R/mod_compare.R       mod_compare_server  425     0
#> 1014              R/mod_compare.R       mod_compare_server  426     0
#> 1015              R/mod_compare.R       mod_compare_server  427     0
#> 1016              R/mod_compare.R       mod_compare_server  429     0
#> 1017              R/mod_compare.R       mod_compare_server  430     0
#> 1018              R/mod_compare.R       mod_compare_server  431     0
#> 1019              R/mod_compare.R       mod_compare_server  432     0
#> 1020              R/mod_compare.R       mod_compare_server  433     0
#> 1021              R/mod_compare.R       mod_compare_server  434     0
#> 1022              R/mod_compare.R       mod_compare_server  435     0
#> 1023              R/mod_compare.R       mod_compare_server  436     0
#> 1024              R/mod_compare.R       mod_compare_server  437     0
#> 1026              R/mod_compare.R       mod_compare_server  445     0
#> 1027              R/mod_compare.R       mod_compare_server  446     0
#> 1028              R/mod_compare.R       mod_compare_server  448     0
#> 1029              R/mod_compare.R       mod_compare_server  449     0
#> 1030              R/mod_compare.R       mod_compare_server  451     0
#> 1031              R/mod_compare.R       mod_compare_server  452     0
#> 1032              R/mod_compare.R       mod_compare_server  453     0
#> 1033              R/mod_compare.R       mod_compare_server  454     0
#> 1034              R/mod_compare.R       mod_compare_server  455     0
#> 1035              R/mod_compare.R       mod_compare_server  458     0
#> 1036              R/mod_compare.R       mod_compare_server  459     0
#> 1037              R/mod_compare.R       mod_compare_server  460     0
#> 1038              R/mod_compare.R       mod_compare_server  461     0
#> 1039              R/mod_compare.R       mod_compare_server  462     0
#> 1040              R/mod_compare.R       mod_compare_server  463     0
#> 1041              R/mod_compare.R       mod_compare_server  464     0
#> 1042              R/mod_compare.R       mod_compare_server  466     0
#> 1044              R/mod_compare.R       mod_compare_server  474     0
#> 1045              R/mod_compare.R       mod_compare_server  476     0
#> 1046              R/mod_compare.R       mod_compare_server  477     0
#> 1047              R/mod_compare.R       mod_compare_server  478     0
#> 1048              R/mod_compare.R       mod_compare_server  479     0
#> 1049              R/mod_compare.R       mod_compare_server  482     0
#> 1050              R/mod_compare.R       mod_compare_server  483     0
#> 1051              R/mod_compare.R       mod_compare_server  484     0
#> 1052              R/mod_compare.R       mod_compare_server  486     0
#> 1053              R/mod_compare.R       mod_compare_server  487     0
#> 1054              R/mod_compare.R       mod_compare_server  488     0
#> 1055              R/mod_compare.R       mod_compare_server  489     0
#> 1057              R/mod_compare.R       mod_compare_server  496     0
#> 1058              R/mod_compare.R       mod_compare_server  497     0
#> 1059              R/mod_compare.R       mod_compare_server  498     0
#> 1060              R/mod_compare.R       mod_compare_server  499     0
#> 1061              R/mod_compare.R       mod_compare_server  500     0
#> 1062              R/mod_compare.R       mod_compare_server  501     0
#> 1063              R/mod_compare.R       mod_compare_server  502     0
#> 1064              R/mod_compare.R       mod_compare_server  503     0
#> 1065              R/mod_compare.R       mod_compare_server  504     0
#> 1066              R/mod_compare.R       mod_compare_server  505     0
#> 1067              R/mod_compare.R       mod_compare_server  506     0
#> 1068              R/mod_compare.R       mod_compare_server  507     0
#> 1069              R/mod_compare.R       mod_compare_server  508     0
#> 1070              R/mod_compare.R       mod_compare_server  512     0
#> 1071              R/mod_compare.R       mod_compare_server  513     0
#> 1072              R/mod_compare.R       mod_compare_server  514     0
#> 1073              R/mod_compare.R       mod_compare_server  515     0
#> 1074              R/mod_compare.R       mod_compare_server  516     0
#> 1075              R/mod_compare.R       mod_compare_server  517     0
#> 1076              R/mod_compare.R       mod_compare_server  519     0
#> 1077              R/mod_compare.R       mod_compare_server  520     0
#> 1078              R/mod_compare.R       mod_compare_server  521     0
#> 1079              R/mod_compare.R       mod_compare_server  522     0
#> 1080              R/mod_compare.R       mod_compare_server  523     0
#> 1081              R/mod_compare.R       mod_compare_server  524     0
#> 1082              R/mod_compare.R       mod_compare_server  525     0
#> 1083              R/mod_compare.R       mod_compare_server  526     0
#> 1084              R/mod_compare.R       mod_compare_server  527     0
#> 1085              R/mod_compare.R       mod_compare_server  528     0
#> 1086              R/mod_compare.R       mod_compare_server  529     0
#> 1251               R/mod_select.R        mod_select_server  254     0
#> 1252               R/mod_select.R        mod_select_server  255     0
#> 1253               R/mod_select.R        mod_select_server  256     0
#> 1254               R/mod_select.R        mod_select_server  259     0
#> 1255               R/mod_select.R        mod_select_server  260     0
#> 1256               R/mod_select.R        mod_select_server  261     0
#> 1257               R/mod_select.R        mod_select_server  264     0
#> 1258               R/mod_select.R        mod_select_server  265     0
#> 1259               R/mod_select.R        mod_select_server  266     0
#> 1290               R/mod_select.R        mod_select_server  317     0
#> 1291               R/mod_select.R        mod_select_server  318     0
#> 1292               R/mod_select.R        mod_select_server  319     0
#> 1293               R/mod_select.R        mod_select_server  322     0
#> 1294               R/mod_select.R        mod_select_server  323     0
#> 1295               R/mod_select.R        mod_select_server  324     0
#> 1296               R/mod_select.R        mod_select_server  327     0
#> 1297               R/mod_select.R        mod_select_server  328     0
#> 1298               R/mod_select.R        mod_select_server  329     0
#> 1385               R/mod_select.R        mod_select_server  465     0
#> 1424               R/mod_select.R        mod_select_server  535     0
#> 1425               R/mod_select.R        mod_select_server  537     0
#> 1426               R/mod_select.R        mod_select_server  539     0
#> 1427               R/mod_select.R        mod_select_server  540     0
#> 1428               R/mod_select.R        mod_select_server  541     0
#> 1596               R/mod_upload.R        mod_upload_server  290     0
#> 1597               R/mod_upload.R        mod_upload_server  291     0
#> 1598               R/mod_upload.R        mod_upload_server  292     0
#> 1599               R/mod_upload.R        mod_upload_server  295     0
#> 1600               R/mod_upload.R        mod_upload_server  296     0
#> 1601               R/mod_upload.R        mod_upload_server  297     0
#> 1602               R/mod_upload.R        mod_upload_server  300     0
#> 1603               R/mod_upload.R        mod_upload_server  301     0
#> 1604               R/mod_upload.R        mod_upload_server  302     0
#> 1605               R/mod_upload.R        mod_upload_server  305     0
#> 1606               R/mod_upload.R        mod_upload_server  306     0
#> 1607               R/mod_upload.R        mod_upload_server  307     0
#> 1610               R/mod_upload.R        mod_upload_server  316     0
#> 1624               R/mod_upload.R        mod_upload_server  340     0
#> 1625               R/mod_upload.R        mod_upload_server  341     0
#> 1626               R/mod_upload.R        mod_upload_server  342     0
#> 1643               R/mod_upload.R        mod_upload_server  370     0
#> 1644               R/mod_upload.R        mod_upload_server  371     0
#> 1645               R/mod_upload.R        mod_upload_server  372     0
#> 1646               R/mod_upload.R        mod_upload_server  375     0
#> 1647               R/mod_upload.R        mod_upload_server  376     0
#> 1648               R/mod_upload.R        mod_upload_server  377     0
#> 1649               R/mod_upload.R        mod_upload_server  380     0
#> 1650               R/mod_upload.R        mod_upload_server  381     0
#> 1651               R/mod_upload.R        mod_upload_server  382     0
#> 1652               R/mod_upload.R        mod_upload_server  385     0
#> 1653               R/mod_upload.R        mod_upload_server  386     0
#> 1654               R/mod_upload.R        mod_upload_server  387     0
#> 1669               R/mod_upload.R        mod_upload_server  416     0
#> 1675               R/mod_upload.R        mod_upload_server  426     0
#> 1676               R/mod_upload.R        mod_upload_server  427     0
#> 1677               R/mod_upload.R        mod_upload_server  428     0
#> 1680               R/mod_upload.R        mod_upload_server  436     0
#> 1681               R/mod_upload.R        mod_upload_server  437     0
#> 1682               R/mod_upload.R        mod_upload_server  439     0
#> 1684             R/react_themes.R         base_react_theme    8     0
#> 1685             R/react_themes.R         base_react_theme    9     0
#> 1686             R/react_themes.R         base_react_theme   10     0
#> 1687             R/react_themes.R         base_react_theme   11     0
#> 1688             R/react_themes.R         base_react_theme   12     0
#> 1689             R/react_themes.R         base_react_theme   13     0
#> 1690             R/react_themes.R         base_react_theme   14     0
#> 1691             R/react_themes.R         base_react_theme   15     0
#> 1692             R/react_themes.R         base_react_theme   16     0
#> 1693             R/react_themes.R         base_react_theme   17     0
#> 1705             R/react_themes.R         comp_react_theme   40     0
#> 1706             R/react_themes.R         comp_react_theme   41     0
#> 1707             R/react_themes.R         comp_react_theme   42     0
#> 1708             R/react_themes.R         comp_react_theme   43     0
#> 1709             R/react_themes.R         comp_react_theme   44     0
#> 1710             R/react_themes.R         comp_react_theme   45     0
#> 1711             R/react_themes.R         comp_react_theme   46     0
#> 1712             R/react_themes.R         comp_react_theme   47     0
#> 1713             R/react_themes.R         comp_react_theme   48     0
#> 1714             R/react_themes.R         comp_react_theme   49     0
#> 1725             R/react_themes.R          new_react_theme   71     0
#> 1726             R/react_themes.R          new_react_theme   72     0
#> 1727             R/react_themes.R          new_react_theme   73     0
#> 1728             R/react_themes.R          new_react_theme   74     0
#> 1729             R/react_themes.R          new_react_theme   75     0
#> 1730             R/react_themes.R          new_react_theme   76     0
#> 1731             R/react_themes.R          new_react_theme   77     0
#> 1732             R/react_themes.R          new_react_theme   78     0
#> 1733             R/react_themes.R          new_react_theme   79     0
#> 1734             R/react_themes.R          new_react_theme   80     0
#> 1735             R/react_themes.R          new_react_theme   81     0
#> 1736             R/react_themes.R          new_react_theme   84     0
#> 1737             R/react_themes.R          new_react_theme   85     0
#> 1738             R/react_themes.R          new_react_theme   86     0
#> 1739             R/react_themes.R          new_react_theme   87     0
#> 1740             R/react_themes.R          new_react_theme   88     0
#> 1741             R/react_themes.R          new_react_theme   89     0
#> 1742             R/react_themes.R          new_react_theme   90     0
#> 1743             R/react_themes.R          new_react_theme   91     0
#> 1744             R/react_themes.R          new_react_theme   92     0
#> 1745             R/react_themes.R          new_react_theme   93     0
#> 1746             R/react_themes.R      deleted_react_theme  103     0
#> 1747             R/react_themes.R      deleted_react_theme  104     0
#> 1748             R/react_themes.R      deleted_react_theme  105     0
#> 1749             R/react_themes.R      deleted_react_theme  106     0
#> 1750             R/react_themes.R      deleted_react_theme  107     0
#> 1751             R/react_themes.R      deleted_react_theme  108     0
#> 1752             R/react_themes.R      deleted_react_theme  109     0
#> 1753             R/react_themes.R      deleted_react_theme  110     0
#> 1754             R/react_themes.R      deleted_react_theme  111     0
#> 1755             R/react_themes.R      deleted_react_theme  112     0
#> 1756             R/react_themes.R      deleted_react_theme  113     0
#> 1757             R/react_themes.R      deleted_react_theme  116     0
#> 1758             R/react_themes.R      deleted_react_theme  117     0
#> 1759             R/react_themes.R      deleted_react_theme  118     0
#> 1760             R/react_themes.R      deleted_react_theme  119     0
#> 1761             R/react_themes.R      deleted_react_theme  120     0
#> 1762             R/react_themes.R      deleted_react_theme  121     0
#> 1763             R/react_themes.R      deleted_react_theme  122     0
#> 1764             R/react_themes.R      deleted_react_theme  123     0
#> 1765             R/react_themes.R      deleted_react_theme  124     0
#> 1766             R/react_themes.R      deleted_react_theme  125     0
#> 1767             R/react_themes.R      changed_react_theme  135     0
#> 1768             R/react_themes.R      changed_react_theme  136     0
#> 1769             R/react_themes.R      changed_react_theme  137     0
#> 1770             R/react_themes.R      changed_react_theme  138     0
#> 1771             R/react_themes.R      changed_react_theme  139     0
#> 1772             R/react_themes.R      changed_react_theme  140     0
#> 1773             R/react_themes.R      changed_react_theme  141     0
#> 1774             R/react_themes.R      changed_react_theme  142     0
#> 1775             R/react_themes.R      changed_react_theme  143     0
#> 1776             R/react_themes.R      changed_react_theme  144     0
#> 1777             R/react_themes.R      changed_react_theme  145     0
#> 1778             R/react_themes.R      changed_react_theme  148     0
#> 1779             R/react_themes.R      changed_react_theme  149     0
#> 1780             R/react_themes.R      changed_react_theme  150     0
#> 1781             R/react_themes.R      changed_react_theme  151     0
#> 1782             R/react_themes.R      changed_react_theme  152     0
#> 1783             R/react_themes.R      changed_react_theme  153     0
#> 1784             R/react_themes.R      changed_react_theme  154     0
#> 1785             R/react_themes.R      changed_react_theme  155     0
#> 1786             R/react_themes.R      changed_react_theme  156     0
#> 1787             R/react_themes.R      changed_react_theme  157     0
#> 1789             R/react_themes.R         info_react_theme  169     0
#> 1790             R/react_themes.R         info_react_theme  170     0
#> 1791             R/react_themes.R         info_react_theme  171     0
#> 1792             R/react_themes.R         info_react_theme  172     0
#> 1793             R/react_themes.R         info_react_theme  173     0
#> 1794             R/react_themes.R         info_react_theme  174     0
#> 1795             R/react_themes.R         info_react_theme  175     0
#> 1802          R/rename_join_col.R          rename_join_col   10     0
#> 1803          R/rename_join_col.R          rename_join_col   11     0
#> 1804          R/rename_join_col.R          rename_join_col   12     0
#> 1805          R/rename_join_col.R          rename_join_col   13     0
#> 1808              R/upload_data.R           load_flat_file   18     0
#> 1810              R/upload_data.R           load_flat_file   20     0
#> 1811              R/upload_data.R           load_flat_file   21     0
#> 1812              R/upload_data.R           load_flat_file   22     0
#> 1813              R/upload_data.R           load_flat_file   23     0
#> 1814              R/upload_data.R           load_flat_file   24     0
```

Write the coverage as a markdown table:

``` r

cat(covr::coverage_to_markdown(cov), sep = "\n")
```

| File                         | Coverage |
|:-----------------------------|---------:|
| Total                        |   68.70% |
| R/compare_columns.R          |  100.00% |
| R/compare_data.R             |  100.00% |
| R/compare_summary.R          |   93.18% |
| R/compare_values.R           |   92.52% |
| R/create_changed_data.R      |   28.89% |
| R/create_comparison_report.R |   92.91% |
| R/create_deleted_data.R      |   28.57% |
| R/create_empty_tbl.R         |    0.00% |
| R/create_join_column.R       |  100.00% |
| R/create_modified_data.R     |   16.28% |
| R/create_new_column.R        |    0.00% |
| R/create_new_data.R          |   27.87% |
| R/cross_tabyl.R              |    0.00% |
| R/dfdiffs_fresh_theme.R      |  100.00% |
| R/helperfuns.R               |  100.00% |
| R/join_helpers.R             |  100.00% |
| R/launch_app_dev.R           |   48.57% |
| R/launch_app.R               |   51.43% |
| R/launch_select_demo.R       |   67.74% |
| R/launch_upload_demo.R       |   91.67% |
| R/mod_compare.R              |   60.77% |
| R/mod_select.R               |   92.64% |
| R/mod_upload.R               |   86.17% |
| R/react_themes.R             |   24.37% |
| R/rename_join_col.R          |    0.00% |
| R/upload_data.R              |   68.42% |

Add branch coverage to see which branches of each `if` and
[`switch()`](https://rdrr.io/r/base/switch.html) the tests take:

``` r

options(covr.branch_coverage = TRUE)
cov <- covr::package_coverage("..")
```

``` r

knitr::kable(covr::tally_coverage(cov, by = "branch"), row.names = FALSE)
```

| filename | functions | line | column | branch | label | value |
|:---|:---|---:|---:|---:|:---|---:|
| R/compare_columns.R | print.dfdiffs_column_diff | 42 | 3 | 1 | TRUE | 3 |
| R/compare_columns.R | print.dfdiffs_column_diff | 42 | 3 | 2 | FALSE | 0 |
| R/compare_columns.R | print.dfdiffs_column_diff | 46 | 3 | 1 | TRUE | 3 |
| R/compare_columns.R | print.dfdiffs_column_diff | 46 | 3 | 2 | FALSE | 0 |
| R/compare_columns.R | print.dfdiffs_column_diff | 50 | 3 | 1 | TRUE | 3 |
| R/compare_columns.R | print.dfdiffs_column_diff | 50 | 3 | 2 | FALSE | 0 |
| R/compare_summary.R | print.dfdiffs_summary | 83 | 3 | 1 | TRUE | 2 |
| R/compare_summary.R | print.dfdiffs_summary | 83 | 3 | 2 | FALSE | 0 |
| R/compare_values.R | compare_values | 48 | 5 | 1 | TRUE | 6 |
| R/compare_values.R | compare_values | 48 | 5 | 2 | FALSE | 108 |
| R/compare_values.R | compare_values | 49 | 5 | 1 | TRUE | 6 |
| R/compare_values.R | compare_values | 49 | 5 | 2 | FALSE | 108 |
| R/compare_values.R | compare_values | 53 | 3 | 1 | TRUE | 21 |
| R/compare_values.R | compare_values | 53 | 3 | 2 | FALSE | 90 |
| R/compare_values.R | compare_values | 57 | 5 | 1 | TRUE | 0 |
| R/compare_values.R | compare_values | 57 | 5 | 2 | FALSE | 21 |
| R/compare_values.R | compare_values | 59 | 10 | 1 | TRUE | 31 |
| R/compare_values.R | compare_values | 59 | 10 | 2 | FALSE | 59 |
| R/compare_values.R | compare_values | 61 | 5 | 1 | TRUE | 1 |
| R/compare_values.R | compare_values | 61 | 5 | 2 | FALSE | 30 |
| R/compare_values.R | compare_values | 63 | 10 | 1 | TRUE | 1 |
| R/compare_values.R | compare_values | 63 | 10 | 2 | FALSE | 58 |
| R/compare_values.R | compare_values | 68 | 10 | 1 | TRUE | 2 |
| R/compare_values.R | compare_values | 68 | 10 | 2 | FALSE | 56 |
| R/compare_values.R | compare_values | 72 | 10 | 1 | TRUE | 55 |
| R/compare_values.R | compare_values | 72 | 10 | 2 | FALSE | 1 |
| R/compare_values.R | class_diffs | 102 | 5 | 1 | TRUE | 88 |
| R/compare_values.R | class_diffs | 102 | 5 | 2 | FALSE | 1 |
| R/compare_values.R | class_diffs | 104 | 5 | 1 | TRUE | 0 |
| R/compare_values.R | class_diffs | 104 | 5 | 2 | FALSE | 1 |
| R/compare_values.R | class_diffs | 105 | 5 | 1 | TRUE | 0 |
| R/compare_values.R | class_diffs | 105 | 5 | 2 | FALSE | 1 |
| R/compare_values.R | class_diffs | 110 | 3 | 1 | TRUE | 16 |
| R/compare_values.R | class_diffs | 110 | 3 | 2 | FALSE | 1 |
| R/compare_values.R | diff_values_by_key | 149 | 3 | 1 | TRUE | 2 |
| R/compare_values.R | diff_values_by_key | 149 | 3 | 2 | FALSE | 15 |
| R/compare_values.R | diff_values_by_key | 159 | 3 | 1 | TRUE | 1 |
| R/compare_values.R | diff_values_by_key | 159 | 3 | 2 | FALSE | 16 |
| R/compare_values.R | diff_values_by_key | 167 | 3 | 1 | TRUE | 0 |
| R/compare_values.R | diff_values_by_key | 167 | 3 | 2 | FALSE | 17 |
| R/compare_values.R | diff_values_by_key | 194 | 5 | 1 | TRUE | 23 |
| R/compare_values.R | diff_values_by_key | 194 | 5 | 2 | FALSE | 66 |
| R/compare_values.R | diff_values_by_key | 207 | 12 | 1 | TRUE | 9 |
| R/compare_values.R | diff_values_by_key | 207 | 12 | 2 | FALSE | 8 |
| R/compare_values.R | diff_values_by_key | 218 | 18 | 1 | TRUE | 0 |
| R/compare_values.R | diff_values_by_key | 218 | 18 | 2 | FALSE | 17 |
| R/create_changed_data.R | create_changed_data | 34 | 3 | 1 | TRUE | 0 |
| R/create_changed_data.R | create_changed_data | 34 | 3 | 2 | FALSE | 8 |
| R/create_changed_data.R | create_changed_data | 38 | 3 | 1 | TRUE | 1 |
| R/create_changed_data.R | create_changed_data | 38 | 3 | 2 | FALSE | 7 |
| R/create_changed_data.R | create_changed_data | 40 | 5 | 1 | TRUE | 0 |
| R/create_changed_data.R | create_changed_data | 40 | 5 | 2 | FALSE | 1 |
| R/create_changed_data.R | create_changed_data | 45 | 10 | 1 | TRUE | 6 |
| R/create_changed_data.R | create_changed_data | 45 | 10 | 2 | FALSE | 1 |
| R/create_changed_data.R | create_changed_data | 48 | 10 | 1 | TRUE | 0 |
| R/create_changed_data.R | create_changed_data | 48 | 10 | 2 | FALSE | 1 |
| R/create_changed_data.R | create_changed_data | 53 | 10 | 1 | TRUE | 1 |
| R/create_changed_data.R | create_changed_data | 53 | 10 | 2 | FALSE | 0 |
| R/create_changed_data.R | create_changed_data | 58 | 10 | 1 | TRUE | 0 |
| R/create_changed_data.R | create_changed_data | 58 | 10 | 2 | FALSE | 0 |
| R/create_changed_data.R | create_changed_data | 65 | 10 | 1 | TRUE | 0 |
| R/create_changed_data.R | create_changed_data | 65 | 10 | 2 | FALSE | 0 |
| R/create_changed_data.R | create_changed_data | 70 | 10 | 1 | TRUE | 0 |
| R/create_changed_data.R | create_changed_data | 70 | 10 | 2 | FALSE | 0 |
| R/create_changed_data.R | create_changed_data | 75 | 10 | 1 | TRUE | 0 |
| R/create_changed_data.R | create_changed_data | 75 | 10 | 2 | FALSE | 0 |
| R/create_changed_data.R | create_changed_data | 82 | 10 | 1 | TRUE | 0 |
| R/create_changed_data.R | create_changed_data | 82 | 10 | 2 | FALSE | 0 |
| R/create_comparison_report.R | create_comparison_report | 41 | 3 | 1 | TRUE | 0 |
| R/create_comparison_report.R | create_comparison_report | 41 | 3 | 2 | FALSE | 3 |
| R/create_comparison_report.R | create_comparison_report | 47 | 3 | 1 | TRUE | 0 |
| R/create_comparison_report.R | create_comparison_report | 47 | 3 | 2 | FALSE | 3 |
| R/create_comparison_report.R | create_comparison_report | 53 | 3 | 1 | TRUE | 0 |
| R/create_comparison_report.R | create_comparison_report | 53 | 3 | 2 | FALSE | 3 |
| R/create_comparison_report.R | create_comparison_report | 61 | 3 | 1 | TRUE | 0 |
| R/create_comparison_report.R | create_comparison_report | 61 | 3 | 2 | FALSE | 3 |
| R/create_deleted_data.R | create_deleted_data | 21 | 3 | 1 | TRUE | 2 |
| R/create_deleted_data.R | create_deleted_data | 21 | 3 | 2 | FALSE | 10 |
| R/create_deleted_data.R | create_deleted_data | 27 | 10 | 1 | TRUE | 0 |
| R/create_deleted_data.R | create_deleted_data | 27 | 10 | 2 | FALSE | 10 |
| R/create_deleted_data.R | create_deleted_data | 35 | 10 | 1 | TRUE | 9 |
| R/create_deleted_data.R | create_deleted_data | 35 | 10 | 2 | FALSE | 1 |
| R/create_deleted_data.R | create_deleted_data | 39 | 10 | 1 | TRUE | 0 |
| R/create_deleted_data.R | create_deleted_data | 39 | 10 | 2 | FALSE | 1 |
| R/create_deleted_data.R | create_deleted_data | 45 | 10 | 1 | TRUE | 1 |
| R/create_deleted_data.R | create_deleted_data | 45 | 10 | 2 | FALSE | 0 |
| R/create_deleted_data.R | create_deleted_data | 53 | 10 | 1 | TRUE | 0 |
| R/create_deleted_data.R | create_deleted_data | 53 | 10 | 2 | FALSE | 0 |
| R/create_deleted_data.R | create_deleted_data | 62 | 10 | 1 | TRUE | 0 |
| R/create_deleted_data.R | create_deleted_data | 62 | 10 | 2 | FALSE | 0 |
| R/create_deleted_data.R | create_deleted_data | 69 | 10 | 1 | TRUE | 0 |
| R/create_deleted_data.R | create_deleted_data | 69 | 10 | 2 | FALSE | 0 |
| R/create_deleted_data.R | create_deleted_data | 77 | 10 | 1 | TRUE | 0 |
| R/create_deleted_data.R | create_deleted_data | 77 | 10 | 2 | FALSE | 0 |
| R/create_deleted_data.R | create_deleted_data | 87 | 10 | 1 | TRUE | 0 |
| R/create_deleted_data.R | create_deleted_data | 87 | 10 | 2 | FALSE | 0 |
| R/create_modified_data.R | create_modified_data | 31 | 5 | 1 | TRUE | 1 |
| R/create_modified_data.R | create_modified_data | 31 | 5 | 2 | FALSE | 3 |
| R/create_modified_data.R | create_modified_data | 33 | 7 | 1 | TRUE | 0 |
| R/create_modified_data.R | create_modified_data | 33 | 7 | 2 | FALSE | 1 |
| R/create_modified_data.R | create_modified_data | 39 | 12 | 1 | TRUE | 3 |
| R/create_modified_data.R | create_modified_data | 39 | 12 | 2 | FALSE | 0 |
| R/create_modified_data.R | create_modified_data | 43 | 12 | 1 | TRUE | 0 |
| R/create_modified_data.R | create_modified_data | 43 | 12 | 2 | FALSE | 0 |
| R/create_modified_data.R | create_modified_data | 49 | 12 | 1 | TRUE | 0 |
| R/create_modified_data.R | create_modified_data | 49 | 12 | 2 | FALSE | 0 |
| R/create_modified_data.R | create_modified_data | 55 | 12 | 1 | TRUE | 0 |
| R/create_modified_data.R | create_modified_data | 55 | 12 | 2 | FALSE | 0 |
| R/create_modified_data.R | create_modified_data | 63 | 12 | 1 | TRUE | 0 |
| R/create_modified_data.R | create_modified_data | 63 | 12 | 2 | FALSE | 0 |
| R/create_modified_data.R | create_modified_data | 69 | 12 | 1 | TRUE | 0 |
| R/create_modified_data.R | create_modified_data | 69 | 12 | 2 | FALSE | 0 |
| R/create_modified_data.R | create_modified_data | 75 | 12 | 1 | TRUE | 0 |
| R/create_modified_data.R | create_modified_data | 75 | 12 | 2 | FALSE | 0 |
| R/create_modified_data.R | create_modified_data | 83 | 12 | 1 | TRUE | 0 |
| R/create_modified_data.R | create_modified_data | 83 | 12 | 2 | FALSE | 0 |
| R/create_new_data.R | create_new_data | 25 | 3 | 1 | TRUE | 2 |
| R/create_new_data.R | create_new_data | 25 | 3 | 2 | FALSE | 10 |
| R/create_new_data.R | create_new_data | 30 | 10 | 1 | TRUE | 0 |
| R/create_new_data.R | create_new_data | 30 | 10 | 2 | FALSE | 10 |
| R/create_new_data.R | create_new_data | 37 | 10 | 1 | TRUE | 9 |
| R/create_new_data.R | create_new_data | 37 | 10 | 2 | FALSE | 1 |
| R/create_new_data.R | create_new_data | 41 | 10 | 1 | TRUE | 0 |
| R/create_new_data.R | create_new_data | 41 | 10 | 2 | FALSE | 1 |
| R/create_new_data.R | create_new_data | 47 | 10 | 1 | TRUE | 1 |
| R/create_new_data.R | create_new_data | 47 | 10 | 2 | FALSE | 0 |
| R/create_new_data.R | create_new_data | 53 | 10 | 1 | TRUE | 0 |
| R/create_new_data.R | create_new_data | 53 | 10 | 2 | FALSE | 0 |
| R/create_new_data.R | create_new_data | 61 | 10 | 1 | TRUE | 0 |
| R/create_new_data.R | create_new_data | 61 | 10 | 2 | FALSE | 0 |
| R/create_new_data.R | create_new_data | 69 | 10 | 1 | TRUE | 0 |
| R/create_new_data.R | create_new_data | 69 | 10 | 2 | FALSE | 0 |
| R/create_new_data.R | create_new_data | 77 | 10 | 1 | TRUE | 0 |
| R/create_new_data.R | create_new_data | 77 | 10 | 2 | FALSE | 0 |
| R/create_new_data.R | create_new_data | 87 | 10 | 1 | TRUE | 0 |
| R/create_new_data.R | create_new_data | 87 | 10 | 2 | FALSE | 0 |
| R/cross_tabyl.R | cross_tabyl | 22 | 4 | 1 | TRUE | 0 |
| R/cross_tabyl.R | cross_tabyl | 22 | 4 | 2 | FALSE | 0 |
| R/join_helpers.R | select_cols | 15 | 3 | 1 | TRUE | 1 |
| R/join_helpers.R | select_cols | 15 | 3 | 2 | FALSE | 30 |
| R/launch_app_dev.R | launch_app_dev | 81 | 7 | 1 | TRUE | 0 |
| R/launch_app_dev.R | launch_app_dev | 81 | 7 | 2 | FALSE | 0 |
| R/launch_app_dev.R | launch_app_dev | 84 | 15 | 1 | 1\) Upload Data | 0 |
| R/launch_app_dev.R | launch_app_dev | 84 | 15 | 2 | 2\) Select Data | 0 |
| R/launch_app_dev.R | launch_app_dev | 84 | 15 | 3 | 3\) Compare Data | 0 |
| R/launch_app_dev.R | launch_app_dev | 84 | 15 | 4 |  | 0 |
| R/launch_app_dev.R | launch_app_dev | 90 | 7 | 1 | TRUE | 0 |
| R/launch_app_dev.R | launch_app_dev | 90 | 7 | 2 | FALSE | 0 |
| R/launch_app.R | app_server | 89 | 5 | 1 | TRUE | 0 |
| R/launch_app.R | app_server | 89 | 5 | 2 | FALSE | 0 |
| R/launch_app.R | app_server | 92 | 13 | 1 | 1\) Upload Data | 0 |
| R/launch_app.R | app_server | 92 | 13 | 2 | 2\) Select Data | 0 |
| R/launch_app.R | app_server | 92 | 13 | 3 | 3\) Compare Data | 0 |
| R/launch_app.R | app_server | 92 | 13 | 4 |  | 0 |
| R/launch_app.R | app_server | 98 | 5 | 1 | TRUE | 0 |
| R/launch_app.R | app_server | 98 | 5 | 2 | FALSE | 0 |
| R/mod_compare.R | mod_compare_ui | 158 | 5 | 1 | TRUE | 1 |
| R/mod_compare.R | mod_compare_ui | 158 | 5 | 2 | FALSE | 1 |
| R/mod_compare.R | mod_compare_server | 232 | 5 | 1 | TRUE | 0 |
| R/mod_compare.R | mod_compare_server | 232 | 5 | 2 | FALSE | 3 |
| R/mod_compare.R | mod_compare_server | 260 | 7 | 1 | TRUE | 1 |
| R/mod_compare.R | mod_compare_server | 260 | 7 | 2 | FALSE | 1 |
| R/mod_compare.R | mod_compare_server | 295 | 7 | 1 | TRUE | 1 |
| R/mod_compare.R | mod_compare_server | 295 | 7 | 2 | FALSE | 0 |
| R/mod_compare.R | mod_compare_server | 333 | 7 | 1 | TRUE | 1 |
| R/mod_compare.R | mod_compare_server | 333 | 7 | 2 | FALSE | 0 |
| R/mod_compare.R | mod_compare_server | 371 | 7 | 1 | TRUE | 1 |
| R/mod_compare.R | mod_compare_server | 371 | 7 | 2 | FALSE | 0 |
| R/mod_compare.R | mod_compare_server | 394 | 5 | 1 | TRUE | 0 |
| R/mod_compare.R | mod_compare_server | 394 | 5 | 2 | FALSE | 3 |
| R/mod_compare.R | mod_compare_server | 404 | 7 | 1 | TRUE | 0 |
| R/mod_compare.R | mod_compare_server | 404 | 7 | 2 | FALSE | 0 |
| R/mod_compare.R | mod_compare_server | 474 | 7 | 1 | TRUE | 0 |
| R/mod_compare.R | mod_compare_server | 474 | 7 | 2 | FALSE | 0 |
| R/mod_compare.R | mod_compare_server | 496 | 7 | 1 | TRUE | 0 |
| R/mod_compare.R | mod_compare_server | 496 | 7 | 2 | FALSE | 0 |
| R/mod_compare.R | mod_compare_server | 547 | 9 | 1 | TRUE | 1 |
| R/mod_compare.R | mod_compare_server | 547 | 9 | 2 | FALSE | 1 |
| R/mod_select.R | mod_select_ui | 43 | 3 | 1 | TRUE | 2 |
| R/mod_select.R | mod_select_ui | 43 | 3 | 2 | FALSE | 1 |
| R/mod_select.R | mod_select_ui | 94 | 3 | 1 | TRUE | 2 |
| R/mod_select.R | mod_select_ui | 94 | 3 | 2 | FALSE | 1 |
| R/mod_select.R | mod_select_server | 253 | 5 | 1 | TRUE | 0 |
| R/mod_select.R | mod_select_server | 253 | 5 | 2 | FALSE | 2 |
| R/mod_select.R | mod_select_server | 316 | 5 | 1 | TRUE | 0 |
| R/mod_select.R | mod_select_server | 316 | 5 | 2 | FALSE | 2 |
| R/mod_select.R | mod_select_server | 394 | 7 | 1 | TRUE | 1 |
| R/mod_select.R | mod_select_server | 394 | 7 | 2 | FALSE | 1 |
| R/mod_select.R | mod_select_server | 429 | 7 | 1 | TRUE | 1 |
| R/mod_select.R | mod_select_server | 429 | 7 | 2 | FALSE | 1 |
| R/mod_select.R | mod_select_server | 470 | 11 | 1 | TRUE | 1 |
| R/mod_select.R | mod_select_server | 470 | 11 | 2 | FALSE | 1 |
| R/mod_select.R | mod_select_server | 509 | 11 | 1 | TRUE | 1 |
| R/mod_select.R | mod_select_server | 509 | 11 | 2 | FALSE | 0 |
| R/mod_upload.R | mod_upload_ui | 82 | 3 | 1 | TRUE | 3 |
| R/mod_upload.R | mod_upload_ui | 82 | 3 | 2 | FALSE | 1 |
| R/mod_upload.R | mod_upload_ui | 175 | 3 | 1 | TRUE | 3 |
| R/mod_upload.R | mod_upload_ui | 175 | 3 | 2 | FALSE | 1 |
| R/mod_upload.R | mod_upload_server | 235 | 7 | 1 | TRUE | 1 |
| R/mod_upload.R | mod_upload_server | 235 | 7 | 2 | FALSE | 2 |
| R/mod_upload.R | mod_upload_server | 257 | 7 | 1 | TRUE | 1 |
| R/mod_upload.R | mod_upload_server | 257 | 7 | 2 | FALSE | 1 |
| R/mod_upload.R | mod_upload_server | 289 | 5 | 1 | TRUE | 0 |
| R/mod_upload.R | mod_upload_server | 289 | 5 | 2 | FALSE | 4 |
| R/mod_upload.R | mod_upload_server | 315 | 7 | 1 | TRUE | 0 |
| R/mod_upload.R | mod_upload_server | 315 | 7 | 2 | FALSE | 1 |
| R/mod_upload.R | mod_upload_server | 337 | 7 | 1 | TRUE | 1 |
| R/mod_upload.R | mod_upload_server | 337 | 7 | 2 | FALSE | 0 |
| R/mod_upload.R | mod_upload_server | 369 | 5 | 1 | TRUE | 0 |
| R/mod_upload.R | mod_upload_server | 369 | 5 | 2 | FALSE | 4 |
| R/mod_upload.R | mod_upload_server | 400 | 11 | 1 | TRUE | 1 |
| R/mod_upload.R | mod_upload_server | 400 | 11 | 2 | FALSE | 1 |
| R/mod_upload.R | mod_upload_server | 413 | 11 | 1 | TRUE | 1 |
| R/mod_upload.R | mod_upload_server | 413 | 11 | 2 | FALSE | 0 |
| R/mod_upload.R | mod_upload_server | 423 | 11 | 1 | TRUE | 1 |
| R/mod_upload.R | mod_upload_server | 423 | 11 | 2 | FALSE | 0 |
| R/mod_upload.R | mod_upload_server | 436 | 11 | 1 | TRUE | 0 |
| R/mod_upload.R | mod_upload_server | 436 | 11 | 2 | FALSE | 0 |
| R/react_themes.R | base_react_theme | 7 | 3 | 1 | TRUE | 0 |
| R/react_themes.R | base_react_theme | 7 | 3 | 2 | FALSE | 6 |
| R/react_themes.R | comp_react_theme | 39 | 3 | 1 | TRUE | 0 |
| R/react_themes.R | comp_react_theme | 39 | 3 | 2 | FALSE | 5 |
| R/react_themes.R | new_react_theme | 71 | 3 | 1 | TRUE | 0 |
| R/react_themes.R | new_react_theme | 71 | 3 | 2 | FALSE | 0 |
| R/react_themes.R | deleted_react_theme | 103 | 3 | 1 | TRUE | 0 |
| R/react_themes.R | deleted_react_theme | 103 | 3 | 2 | FALSE | 0 |
| R/react_themes.R | changed_react_theme | 135 | 3 | 1 | TRUE | 0 |
| R/react_themes.R | changed_react_theme | 135 | 3 | 2 | FALSE | 0 |
| R/react_themes.R | info_react_theme | 168 | 3 | 1 | TRUE | 0 |
| R/react_themes.R | info_react_theme | 168 | 3 | 2 | FALSE | 4 |
| R/upload_data.R | load_flat_file | 17 | 11 | 1 | txt | 0 |
| R/upload_data.R | load_flat_file | 17 | 11 | 2 | csv | 4 |
| R/upload_data.R | load_flat_file | 17 | 11 | 3 | tsv | 0 |
| R/upload_data.R | load_flat_file | 17 | 11 | 4 | sas7bdat | 0 |
| R/upload_data.R | load_flat_file | 17 | 11 | 5 | sas7bcat | 0 |
| R/upload_data.R | load_flat_file | 17 | 11 | 6 | sav | 0 |
| R/upload_data.R | load_flat_file | 17 | 11 | 7 | dta | 0 |
| R/upload_data.R | load_flat_file | 17 | 11 | 8 |  | 0 |
| R/upload_data.R | upload_data | 44 | 3 | 1 | TRUE | 2 |
| R/upload_data.R | upload_data | 44 | 3 | 2 | FALSE | 4 |

[`vignette("code-complexity")`](https://mjfrigaard.github.io/dfdiffs/articles/code-complexity.md)
covers the size and complexity of the code.
