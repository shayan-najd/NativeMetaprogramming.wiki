# Goal
The goal is to create a single AST which can serve a purpose similar to what is currently served by Template Haskell (TH), Haskell-Src-Exts (HSE), and the machinery inside GHC.  Meta-programs could then leverage, much more directly, the machinery implemented in GHC to process Haskell programs.

# Approach
This will likely be done by merging bits and pieces of GHC internal machinery, Haskell-Src-Exts, and Template Haskell.  (see a related existing [pre-proposal](https://ghc.haskell.org/trac/ghc/wiki/TemplateHaskell/Introspective))

# Description
Currently, there are three distinct popular ASTs and sets of tools to represent and process Haskell programs: Template Haskell (TH), Haskell-Src-Exts (HSE), and the machinery inside GHC. Among these, Haskell-Src-Exts is the most popular; and the GHC machinery is the most comprehensive, tested, and maintained.  The project starts by
investigating how feasible a merge would be.  This is not straightforward, as the front-end ASTs in GHC (HsSyn) has different requirements than those of HSE (such as for error-reporting). While initial investigations shows the two are already pretty close, there are still some non-trivial places in which they differ. 

# Time Plan
By the end of the first two weeks, a careful analysis of the differences, including the rationale for the differences, will be produced.  By the end of first month, a new data-structure that merges the needs will be produced. By the end of second month, we will have the updated version of TH (based on the next structure).  By the end of last month, we will have some of the GHC machinery made available for metaprogramming.

# Benefits
Template Haskell will no longer lag behind GHC, and it avoids duplication.  The internal machineries inside GHC that work on Haskell ASTs can be made directly available for metaprogramming.  Not only these will simplify metaprogramming in Haskell, but they will pave the way for further improvements to metaprogramming facilities in Haskell.

# Clarifications

### Internal Machineries 
What are the internal machineries discussed above?

Intentionally, I have not specified which machineries I want to make available to the users, since I haven't been sure which ones I'll actually manage to make available by the end of the this three months (see Time Plan). 
Ideally (or naively), by directly using HsSyn in TH, one should be able to provide each pass in the compiler (e.g., parser, name resolver, type checker, "desugarer", etc), and utilities (e.g., pretty printer, exact printer, etc) working with HsSyn to the users of TH. And, such reuse of internal machinery is independent of whether (a) the environment needed for these machineries is reifiable/available at the meta-level, (b) their output can be put back (spliced) in the compilation pipeline (I can explain (a) and (b) further, if you want).
However, I don't expect this ideal case to happen (for the practical reasons), at least in its full glory.
We should prioritise and focus. We can do so possibly by studying HSE, TH, and the tools built for them (e.g., Haskell-Suite) to see which functionalities in these are of high demand.

I personally, for QDSLs (e.g., see [this talk](https://www.youtube.com/watch?v=r7HKnhLJnGw)) to work, want to have access to the type-checker and a normaliser based on Haskell's equational theory (which I suspect does not already exist inside GHC), but whether it is feasible to do in this three month period, I am not sure.

### QDSLs and the Goal
Is developing necessary machinery for QDSLs, the (eventual) goal of this project?

That is one of my personal eventual goals. Though, it is not directly the goal of this project.
Since this is a SoH project, I try to stay neutral and focused on " simplify[ing] metaprogramming in Haskell" both for the users and the GHC developers. The highest priority here is to merge the three ASTs and replace TH AST with the unified AST. Once this is done, the internal machineries mentioned above can gradually be made available, either as a part of this SoH project (if possible), or afterwards.



