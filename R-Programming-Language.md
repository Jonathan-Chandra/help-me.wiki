# Introduction to R

R is a programming language designed for mathematic analysis. This wiki page is designed as a reference to students currently enrolled in a statistical class or lab with no programming experience. 

# R [Primitive Types](https://github.com/Jonathan-Chandra/help-me/wiki/General-Terminology#primitive-data-type)

1. character - a single letter, number, or symbol (Example: `a`, `!`, `\`, `2`)
2. numeric - (decimal or real) This is pretty self explanatory. (Example: 1, 2.5, <img src="https://latex.codecogs.com/gif.image?\dpi{200}&space;\bg_white&space;\inline&space;\pi" title="\bg_white \inline \pi" />)
3. integer - A whole number that is either positive, negative, or 0.
4. logical - a boolean value, either `TRUE` or `FALSE`
5. complex - a complex number in <img src="https://latex.codecogs.com/gif.image?\dpi{200}&space;\bg_white&space;\inline&space;\mathbb{C}" title="\bg_white \inline \mathbb{C}" />
> Example: 
>
> <img src="https://latex.codecogs.com/gif.image?\dpi{150}&space;\bg_white&space;\inline&space;1&plus;i=1&plus;\sqrt{-1}" title="\bg_white \inline 1+i=1+\sqrt{-1}" />

# Installing Packages

*R* allows for installation of collections of functions and data sets already 
written by others, also known as *packages*.

***To Install:*** Run or execute ```install.packages("Package Name")```. 
Example: ```install.packages("ggplot2")``` to install ggplot2.

Packages are not automatically imported. You must import a package before you use it.

***To Use a Package*** Run or execute ```library("Package Name")```.
> Example:
> ```r
> library("ggplot2")
> ```


# Variables

To assign a variable in *R*, we use ```<-``` such as ```a <- b```, which assigns the value `b` to variable `a`. If a variable `a` already exists, it will overwrite the previous value and it will be lost. If there is no variable `a`, one will be created and assigned the value `b`. You may also use ```=``` to assign variables.

> Examples:
> ```r
> a <- 30
> b = 30
> c = a + b
> ```

Variables and data are saved automatically in your R session. Opening the same project will load variables back so that you do not have to re-declare them. This may cause an issue in the future. to remove a single variable, type in `rm({variable name})`. 
> Example:
> ```r
> rm(a) # This will remove variable a
> ```
_**Remember:**_ R variable values can be overwritten, so be careful.
```r
a<-30 # Set variable a to 30
b<-40 # Set variable b to 40
a<-b # The previous value of a will be lost to set a = b
a # This will print 40
```


To remove all variables in your session, use `rm(list=ls())gc()`. `ls()` returns a vector list of all variables currently saved within your session and `gc()` calls the R garbage collector. Do not worry about how the R garbage collector works. In short, it frees up some memory.

# [Data Frames](https://www.rdocumentation.org/packages/base/versions/3.6.2/topics/data.frame)
Data frames are an object commonly returned when calling functions such as reading a csv file. What are the benefits of using a Data Frame instead of storing data in the form of a matrix, or array?
#### References
[R Primitives](https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/)