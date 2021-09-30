# Introduction to R

R is a programming language designed for mathematic analysis. This wiki page is designed as a reference to students currently enrolled in a statistical class or lab with no programming experience. 

# R [Primitive Types](https://github.com/Jonathan-Chandra/help-me/wiki/General-Terminology#primitive-data-type)

## Installing Packages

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


## Variables

To assign a variable in *R*, we use ```<-``` such as ```a <- b```, which assigns the value `b` to variable `a`. If a variable `a` already exists, it will overwrite the previous value and it will be lost. If there is no variable `a`, one will be created and assigned the value `b`. You may also use ```=``` to assign variables.

> Examples:
> ```r
> a <- 30
> b = 30
> c = a + b
> ```

## 