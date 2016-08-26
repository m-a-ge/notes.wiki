Features:
* operators have contextual behaviour;
* most of operations on vectors (arrays) doesn't require writing loops;

Style guide: [Google's R Style Guide](https://google.github.io/styleguide/Rguide.xml)

## Syntax
### Operators
operator | comment
-------- | -------
`<-` | assignment
`1:10` | returns a list of numbers between 1 and 10

```r
x <- 1:5 # assignment operator
y <- c(5,6,7,8,9,10)
```

### Comments
```r
# single line comment
```

### Functions
```r
print("Hello World!")
```
function | result
-------- | ------
`help("library")` | shows help for a particular function
`x <- c(1,2,3,4)` | concatenate elements 
`ls()` | list objects
`str(test.csv)` | show structure of an object
`install.packages("devtools")` | install packages
`library(AnomalyDetection)` | `library` and `require` load and attach add-on packages.

## Read CSV file
```r
test.csv <- read.csv("C:\\Users\\ikhadykin\\Desktop\\test.csv", header = TRUE, sep = ",") # Windows
```

# Packages
Package | Comment
------- | -------
[twitter/AnomalyDetection](https://github.com/twitter/AnomalyDetection) | AnomalyDetection R package to detect anomalies which is robust, from a statistical standpoint, in the presence of seasonality and an underlying trend
[hadley/devtools](https://github.com/hadley/devtools) | devtools makes package development easier by providing R functions that simplify common tasks

### devtools and proxy settings
```r
require(httr)
set_config(
  use_proxy(url="18.91.12.23", port=8080, username="user",password="password")
)
```
One can also add this to .Rprofile for consistency

## Rtools
https://cran.r-project.org/bin/windows/Rtools/