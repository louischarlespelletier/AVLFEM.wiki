# Introduction
This wiki page is intended to standerdise the format used in the [AVLFEM wiki](https://github.com/louischarlespelletier/AVLFEM/wiki) particularly for the [Hanbooks](https://github.com/louischarlespelletier/AVLFEM/wiki/004-Handbooks) and [Examples](https://github.com/louischarlespelletier/AVLFEM/wiki/003-Exemples).

A very good wiki on the [GitHub markdown syntax](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

# Standards on this page
 - [Referencing/citations](https://github.com/louischarlespelletier/AVLFEM/wiki/011-AVLFEM-wiki-standards#referencingcitation)
 - [Page names](https://github.com/louischarlespelletier/AVLFEM/wiki/011-AVLFEM-wiki-standards#page-name)
 - [Figures](https://github.com/louischarlespelletier/AVLFEM/wiki/011-AVLFEM-wiki-standards#Figures)
 - [Code](https://github.com/louischarlespelletier/AVLFEM/wiki/999-Work-in-progress)
 - [Math](https://github.com/louischarlespelletier/AVLFEM/wiki/011-AVLFEM-wiki-standards#Math)
 
# Referencing/Citation

Any wiki page using referenced citations should have a [References](https://github.com/louischarlespelletier/AVLFEM/wiki/{YOUR PAGE}#references) section containing all references. The code bellow shows how to get the required format.


```
> # References
> [1] {FULL ref 1}
> [2] {FULL ref 2}
> ...
> [N] {FULL ref N}

```

Authors rights are important so any information that was taken from an external source must be referenced to the reference section.

The prefered style for referencing is IEEE citation guide line<sup>[ [1] ](https://github.com/louischarlespelletier/AVLFEM/wiki/011-AVLFEM-wiki-standards#references)</sup>

A cited reference should be numbered inline with the following<sup>[ [1] ](https://github.com/louischarlespelletier/AVLFEM/wiki/011-AVLFEM-wiki-standards#references)</sup> numbering style. The code bellow explains how to get the required style/


```
{"citation"}<sup>[ [{num}] ](https://github.com/louischarlespelletier/AVLFEM/wiki/{YOUR PAGE}#references)</sup>
```

# Page Name

Every wiki page needs to follow the naming standard as follows.

```
XXX-{PAGE NAME}
```
Once created a page name should never change. This is to avoid problems in linking pages across th wiki.

# Figures

A standard figure should be 600 x 400 px (width x height) or lower.

The prefered file format is .png file 

The figure folder should be named after the page for exemple this page would have the following folder.

```
./AVLFEM.wiki/Attachments/011-AVLFEM-wiki-standards/
```

# Code
>TBD

# Math

Math equations should be on a new line within a block comment.

[MathURL](http://mathurl.com/) is a good way to input math equation is the wiki.

![EXO](http://mathurl.com/5euwuy.png)

The folowing code would produce the above equation<sup>[ [2] ](https://github.com/louischarlespelletier/AVLFEM/wiki/{YOUR PAGE}#references)</sup>


```
![EXO](http://mathurl.com/5euwuy.png)
```

> # References
> [1] *IEEE citation Reference*, rev. Sept 9, IEEE, 2009 [online] available from : [IEEE website](https://www.ieee.org/documents/ieeecitationref.pdf) \
> [2] [online] available from : [MathURL](http://mathurl.com/)