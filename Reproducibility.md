## What is reproducibility?

Simply put, reproducibility means that someone else can run your code and produce the same outputs. Reproducible workflows are more efficient and produce more reliable results.

### It all comes down to keeping scripts short

The most well-intentioned code can quickly become unreproducible if a script is too long for a new user to understand and digest. Additionally, lengthy scripts are more prone to typos. Any script longer than ~250 lines is likely using repetitive code chunks, has unnecessary code, and/or is attempting to fit too much into a single place. These pitfalls can be avoided by writing functions, using efficient coding methods, and following file structure guidelines to organize your code ecosystem.

## Best practices

### Documentation & file structure

To be reproducible, code documentation must provide a new user of the code with a working knowledge of the necessary inputs, data manipulations and analyses, and outputs. The purpose of each section of code should be clear to someone viewing the code for the first time. 

#### Follow a template

R scripts can be made more "readable" by following layout guidelines, such as [the script template here](https://github.com/NOAA-EDAB/seaside/blob/master/inst/r_template.R).

#### Use R package development guidelines

The {roxygen2} package uses a unique comment structure to format documentation and help files for functions and data. Use `sinew::makeOxygen()` to create skeleton roxygen documentation for your functions and data. Use `sink()` and a for loop (or apply or map function) to quickly generate a txt file with skeleton documentation for all your objects.

#### Follow repository structure guidelines

We hope to develop a common repository structure that will help organize code.

### Make it a function

Most code chunks should be structured into their own function. Although it may feel like more work at the outset, "functionalizing" your code helps you to identify the inputs and outputs that are actually needed and makes it easier to apply the same analyses to similar data in the future. For an in-depth explanation of how and why to turn your scripts into functions, see [this chapter from R for Data Science by Hadley Wickham](https://r4ds.had.co.nz/functions.html). In general, if your analysis is more than ~5 lines of code, or if you are copying and pasting it to different places, it should be a function.

#### Parameterize Rmarkdowns

Parameterized Rmarkdowns are the Rmarkdown equivalent of a function replacing a lengthy script. However, depending on your use case, you may not need to parameterize your Rmarkdown. Rmarkdowns should be parameterized when the analyses contained in the Rmarkdown need to be updated with new input information, for example, to update an annual report or to apply the same suite of analyses to different input data (e.g., different fish stocks).

### Efficient coding

Coding is essentially talking to a computer, and there are many ways to get the computer to produce the same outputs. However, some methods are much more convenient and time-saving than others. For a full description with a lot of detail, I highly recommend reading the [R for Data Science book](https://r4ds.hadley.nz/). The short list of tips for efficient coding are: use the tidyverse and tidy data practices as much as possible; make your code iterative using the [tidyverse](https://r4ds.hadley.nz/iteration), [for loops](https://r4ds.hadley.nz/base-r#for-loops), [apply functions](https://r4ds.hadley.nz/base-r#apply-family), and/or [map functions](https://www.rebeccabarter.com/blog/2019-08-19_purrr); and make sure that your code is not redundant.

### Quick tips
* Avoid using `library()` if possible -- instead, call the package explicitly each time you use it with `::` notation
* Use [pipes](https://r4ds.hadley.nz/data-transform#sec-the-pipe) instead of nested functions
* Always include date in filenames to minimize the chances of overwriting previous work
* Shorten code by using loops --> shorten loops by using apply and map functions
* Use `janitor::clean_names()` to tidy up column names after reading in data
* Include metadata within the dataset itself rather than within file names (for example, "Region" column in the dataset instead of or in addition to adding a region to the filename) 

## Links

* [Parameterized Rmarkdown, Mike Smith, rstudio::conf(2019)](https://www.youtube.com/watch?v=p55q2szc3I8)
* [R package book by Hadley Wickham and Jennifer Bryan](https://r-pkgs.org/)
* [Simple intro to writing an R package by Hilary Parker](https://hilaryparker.com/2014/04/29/writing-an-r-package-from-scratch/)
* [Tidyverse learning resources landing page](https://www.tidyverse.org/learn/)
* [R for Data Science book](https://r4ds.hadley.nz/)
* [Intro to {purrr}](https://www.rebeccabarter.com/blog/2019-08-19_purrr)