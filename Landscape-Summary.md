# Three Trees
I have studied and compared the definition of expressions in the three ASTs, more closely. As expected, it seems like we cannot just pick one of the three ASTs. Good news is that the HSE AST (annotated one) and HsSyn AST are quite close. 

TH AST seems to be less useful. It can be used as a measure on what metaprogramming facilities (e.g., reification machinery) should be provided for the unified AST.

HSE is the most popular and user friendly. It can be used as a guideline on how the unified AST should look like, and as a measure on what tools and features are actually useful in practice (important to avoid over-engineering). 

The HsSyn is the most comprehensive, tested, and maintained. It can be used as measure on what information the unified AST is required to carry.

# Course of Action

Generally speaking, we need to update HsSyn AST to be practically useful (rather than a presentation only suitable for GHC internal machinery) and replace TH with that. HSE provides such an AST, proven to be useful in practice. However, it may not be "large enough" to carry all the information required for the passes inside GHC's front-end. Good news is that HsSyn AST and HSE AST are already pretty similar. The key design step is to find an isomorphic (i.e., large enough) variant of HsSyn AST which is the closest to HSE AST. 
I have started to do so, by studying and comparing the two ASTs. 
The repository currently includes a minimal, yet executable, definition of expressions in HsSyn and HSE (the rest, like patterns, will follow soon), that I use for such study and comparison.



   