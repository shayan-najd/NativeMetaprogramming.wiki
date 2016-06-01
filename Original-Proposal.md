# Goal
The goal is to update Template Haskell, so that meta-programs can directly use the machinery implemented inside GHC to process Haskell programs. It is done by merging bits and pieces of GHC internal machinery, Haskell-Src-Exts, and Template Haskell.  (see a related existing [pre-proposal](https://ghc.haskell.org/trac/ghc/wiki/TemplateHaskell/Introspective))

# Description
Currently, there are three distinct popular ASTs and sets of tools to represent and process Haskell programs: Template Haskell (TH), Haskell-Src-Exts (HSE), and the machinery inside GHC. Among these, Haskell-Src-Exts is the most popular; and the GHC machinery is the most comprehensive, tested, and maintained.  The project starts by updating the front-end ASTs in GHC (HsSyn) for making them as close as possible to the ones in HSE. Initial investigations shows the two are already pretty close. Then, the ASTs in TH are replaced with the ones in HsSyn (the updated ones by then). Having done these, the machineries working on HsSyn can gradually be made available to the meta-programs without much duplications.

# Time Plan
By the end of first month, we will have the updated version of HsSyn. By the end of second month, we will have the updated version of TH (based on HsSyn).  By the end of last month, we will have some of the GHC machinery made available for metaprogramming.

# Benefits
Template Haskell will no longer lag behind GHC, and it avoids duplication.  The internal machineries inside GHC that work on HsSyn can be made directly available for metaprogramming.  Not only these will simplify metaprogramming in Haskell, but they will pave the way for further improvements to metaprogramming facilities in Haskell, such as better support for Quoted DSLs ([Najd et al (2016)](http://homepages.inf.ed.ac.uk/s1364660/qdsl.pdf)).
