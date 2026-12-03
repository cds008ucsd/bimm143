# Class 6: R Functions
Crystal Smith (TSS: 200266427)

- [Background](#background)
- [A first function](#a-first-function)
- [For homework!](#for-homework)
- [A new generate protein function](#a-new-generate-protein-function)

## Background

All functions in R have at least 3 things:

- a *name* (we pick that and use it to call the function)
- input *arguments* (one or more comma separated inputs that go inside
  the brackets when we call the function)
- the *body* (the lines of R code that do the work of the function)

## A first function

Here we will create a function `add()` to add numbers together.
\>**Q1.a.** Your first version of the function should add two input
numbers together. For example, add(4,7) should return 11.

``` r
add<- function(x=4,y=7){
  x + y
}
```

Let’s test our new function

``` r
add(4,7)
```

    [1] 11

How about:

``` r
add(10)
```

    [1] 17

``` r
add<- function(x,y=0, z=0){
  x + y + z
}
```

``` r
add(10,10,100)
```

    [1] 120

> **Q1.b.** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4, 7) and add( c(4,7,10) ).

``` r
add<- function(x,y=0){
  sum(x,y)
}
```

``` r
add(4,7)
```

    [1] 11

``` r
add(c(4,7,10))
```

    [1] 21

> **Q1.c.** Finally, on your own (outside of class) create a third
> version of your function that can add any number of inputs that the
> user provides. For example, add(1, 2, 3, -4) should return 2. Hint:
> explore the … `(dots)` argument or the base R function `sum()`.

``` r
add<- function(...){
  sum(as.numeric(c(...)), na.rm = TRUE)
}
```

``` r
add(1,2,3,-4)
```

    [1] 2

## For homework!

Write a function `generate_dna()` that returns a random DNA sequence of
a length specified by the user.

> **Q2.a.** Your first version should return a multi-element vector of
> single character nucleotides. For example generate_dna(6) might return
> “A”, “T”, “T”, “G”, “A”, “C”.

Useful base R functions that you may (or may not) find useful for this
lab include: `sample()`, `paste()`, `paste0()`, `if()`, `for()`,
`sapply()`, `nchar()`, and `cat()`.

The `sample()` function looks useful. There are two **required**
arguments\*\* (i.e. inputs I must give that don’t have a default value)

``` r
sample(x=1:10, size=4)
```

    [1] 5 4 1 6

We can use this with “A” “C” “G” “T” as input x to make random
nucleotide sequences:

``` r
sample(x=c("A","C","G","T") , size=6, replace= TRUE)
```

    [1] "G" "A" "G" "C" "G" "T"

Cool! We have a working snippet of code that does something useful! This
can serve as the “body” of our first function `generate_dna()` function.

``` r
generate_dna<- function(len){
  sample(x=c("A","C","G","T") , size=len, replace= TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "T" "C" "G" "A" "A" "G"

> **Q2.b.** Your second version should optionally be able to return
> either a multi-element vector of single character nucleotides (as
> before) or a single character string (not a vector of single letters
> but a singe vector of multiple letters). For example “AAGGCTG”.

``` r
paste(c("A","C","T","G"), collapse="")
```

    [1] "ACTG"

``` r
flag<- FALSE
if(flag) {
  cat("Look at me! We are in here")
} else {
  cat("Noooo!")
}
```

    Noooo!

``` r
generate_dna<- function(len, collapse=TRUE){
  # Multi-element nucleotide vector
s<- sample(x=c("A","C","G","T") , size=len, replace= TRUE)
  if(collapse){
  # Make a single element vector
 s<- paste(s, collapse="")
    #cat("You picked TRUE!")
  }
  return(s)
} 
```

``` r
generate_dna(6, collapse = T)
```

    [1] "GCATAT"

``` r
generate_dna(6, collapse = F)
```

    [1] "C" "G" "G" "A" "A" "C"

``` r
generate_dna(6)
```

    [1] "AACTAA"

> **Q2.c.** Finally, create a final version of your function that prints
> out a FASTA format sequence with an id line indicating the sequence
> length. For example: len9 CGAAGGCTG

``` r
len<-9
paste(">length", len, sep="")
```

    [1] ">length9"

``` r
generate_dna<- function(len, fasta=FALSE){
  #Mult-element nucleotide vector
s<- sample(x=c("A","C","G","T") , size=len, replace= TRUE)
  if(fasta){
  # Make a single element vector
 s<- paste(s, collapse="")
    
    ##Add a FASTA ID>id line
 id<- paste(">len", len, sep="")
 s<- paste(id, s, sep="\n")
    cat(s)
  }
  return(s)
} 
```

``` r
x<- generate_dna(10, fasta=T)
```

    >len10
    CTCCGCCTTC

``` r
cat(x)
```

    >len10
    CTCCGCCTTC

## A new generate protein function

> **Q3.**Write a function generate_protein() that returns a random
> peptide/protein sequence of a length specified by the user. For
> example `generate_protein(6)` might return “WQRTAG”.

``` r
##From page 1 of lab sheet
aa<- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")
generate_protein<- function(len, fasta=FALSE){
  #Mult-element nucleotide vector
s<- sample(x=aa , size=len, replace= TRUE)
  if(fasta){
  # Make a single element vector
 s<- paste(s, collapse="")
    
    ##Add a FASTA ID>id line
 id<- paste(">len", len, sep="")
 s<- paste(id, s, "\n", sep="\n")
    cat(s)
  }
  return(s)
} 
```

``` r
x<- generate_protein(6, fasta= TRUE)
```

    >len6
    AAALQS

> **Q4.** Generate random protein sequences of length 6 to 13. Adapt and
> use your `generate_protein()` function to generate a series of random
> protein sequences ranging from 6 to 13 amino acids in length (one
> sequence per length). Take advantage of the base R function `for()` or
> `sapply()` so that you do not have to call generate_protein() eight
> times by hand.

``` r
x<- generate_protein(6, fasta=T)
```

    >len6
    SSFSRF

``` r
x<- generate_protein(7, fasta=T)
```

    >len7
    VKKPIFM

``` r
x<- generate_protein(8, fasta=T)
```

    >len8
    QDNMNNDR

``` r
x<- generate_protein(9, fasta=T)
```

    >len9
    IERQAVEKT

``` r
x<- generate_protein(10, fasta=T)
```

    >len10
    DFNYEHGIFP

``` r
x<- generate_protein(11, fasta=T)
```

    >len11
    FKSNPPWNMVF

``` r
x<- generate_protein(12, fasta=T)
```

    >len12
    PTDLMAPVHGQN

``` r
x<- generate_protein(13, fasta=T)
```

    >len13
    RMWTYGHPHNTKQ

We can do this with a `for()` loop:

``` r
for(i in 1:10) {
  cat(i, "\n")
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
for(len in 6:13) {
  #cat("length=", len, "\n")
  x<-generate_protein(len, fasta=T)
}
```

    >len6
    RVSFYG

    >len7
    IHEDTAS

    >len8
    RPHHWWMN

    >len9
    TTRQEPWDE

    >len10
    IWDPSIGYVS

    >len11
    YETRIMDEFMT

    >len12
    AYLQFARGTCEV

    >len13
    VCFSWACWWPGPA

``` r
sapply(6:13, generate_protein, fasta=T)
```

    >len6
    VGKIFC

    >len7
    WYRAWPV

    >len8
    VFCYTCQW

    >len9
    NTMESNNYC

    >len10
    EDYCDMDSPP

    >len11
    DFWHMDPKFLQ

    >len12
    KIVPIHLAYTMW

    >len13
    GNISFYKETSATF

    [1] ">len6\nVGKIFC\n\n"         ">len7\nWYRAWPV\n\n"       
    [3] ">len8\nVFCYTCQW\n\n"       ">len9\nNTMESNNYC\n\n"     
    [5] ">len10\nEDYCDMDSPP\n\n"    ">len11\nDFWHMDPKFLQ\n\n"  
    [7] ">len12\nKIVPIHLAYTMW\n\n"  ">len13\nGNISFYKETSATF\n\n"

\##BLASTp search against nr- are our peptides “unique in nature”?

> **Q5.** Take your FASTA-formatted peptides from Q4 and run them as a
> single BLASTp search against the Non-redundant protein sequences (nr)
> database at https://blast.ncbi.nlm.nih.gov/. For this question do not
> restrict the organism (leave the Organism field blank so that the full
> nr database is searched).
>
> | Length | %Coverage | %Identity | Unique (Y/N) |
> |--------|-----------|-----------|--------------|
> | 6      | 100       | 100       | N            |
> | 7      | 100       | 100       | N            |
> | 8      | 88        | 100       | N            |
> | 9      | 89        | 100       | N            |
> | 10     | 90        | 88.89     | Y            |
> | 11     | 82        | 88.89     | Y            |
> | 12     | 75        | 88.89     | Y            |
> | 13     | 92        | 75        | Y            |

> **Q5a.** At which sequence length do your randomly generated peptides
> start to look “unique in nature” (i.e. no 100% coverage + 100%
> identity hit)?

> The sequence length of randomly generated peptides begins to look
> “unique in nature” at length 10.

> **Q5b**. Speculate why very short random peptides are almost always
> found in nr, while longer ones typically are not. Your answer should
> refer both to the size of the sequence space (20𝐿 for a peptide of
> length 𝐿) and to the size of the known protein universe.

> There are millions of possible 20 length amino acid sequences in the
> protein universe that make up a peptide so it is likely that shorter
> peptides of length 9 or below would produce duplicates amongst
> different peptides or amino acid sequences found in existing proteins,
> while longer ones would produce even more variation and less duplicate
> sequences.

> **Q6.** In 3–6 sentences total and using your Q5 data and the
> reasoning from Q5b, what do you think this minimum length is and why
> might it be a bad design choice for the immune system to present very
> short peptides?

> In the Q5 data above, it appears that unique sequences begin
> approximately at a length of 9 amino acids. It is likely that any
> peptide or amino acid sequence less than 9 may display sequences not
> in the human species due to redundancy of the possibility of various
> 20 length sequences. Repetition or redundancy of shorter sequences may
> be a bad design choice for the immune system as there is also a chance
> the sequence has no relation to the human immune system.
