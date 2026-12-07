# Provides the content of an xml file designed for time series.

Provides the content of an xml file designed for time series.

## Usage

``` r
xml_content(file, charset = NULL)
```

## Arguments

- file:

  The considered file.

- charset:

  The character set used in the file (NULL to use the default).

## Value

Provides all the names of the time series contained in the file, grouped
by collection.

## Examples

``` r
if (rjd3jars::check_java_version(silent = TRUE)) {
    # \donttest{
    set_xml_paths(system.file("extdata", package = "rjd3providers"))
    xml_content("Prod.xml")
    print(xml_content)
    # }
}
#> function (file, charset = NULL) 
#> {
#>     jsource <- .xml_source(file, charset)
#>     sheets <- .jcall("jdplus/text/base/r/XmlFiles", "[S", "sheets", 
#>         jsource)
#>     rslt <- list()
#>     n <- length(sheets)
#>     for (i in 1:n) {
#>         series <- .jcall("jdplus/text/base/r/XmlFiles", "[S", 
#>             "series", jsource, as.integer(i))
#>         rslt[[sheets[i]]] <- series
#>     }
#>     return(rslt)
#> }
#> <bytecode: 0x5c20075a2c68>
#> <environment: namespace:rjd3providers>
```
