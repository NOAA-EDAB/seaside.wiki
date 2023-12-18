## What is reproducibility?

Simply put, reproducibility means that someone else can run your code and produce the same outputs. 

## Best practices

### Documentation

#### Follow a template

### Make it a function

### Parameterize Rmarkdowns

### Keep scripts short

### Quick tips
* Avoid using `library()` if possible -- instead, call the package explicitly each time you use it with `::` notation
* Use pipes instead of nested functions (help page on tidyverse coming soon)
* Always include date in filenames to minimize the chances of overwriting previous work
* Shorten code by using loops --> shorten loops by using apply and map functions (help page coming soon)

## Links

* [Parameterized Rmarkdown, Mike Smith, rstudio::conf(2019)](https://www.youtube.com/watch?v=p55q2szc3I8)
* [R package book by Hadley Wickham and Jennifer Bryan](https://r-pkgs.org/)