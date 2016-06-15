# Week 1

1. Code for Comparing Annotation Techniques:

   I have implemented a tiny language using the different annotation techniques [discussed](https://github.com/shayan-najd/NativeMetaprogramming/wiki/Proposed-Changes#where-to-store-annotations) in Haskell and wrote translations between them. The code is available [here]( 
        https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Annotations.hs).

2. Line-By-Line Comparison:

   To facilitate the comparison between HSE AST and HsSyn AST, I have reordered their self-contained code in the    repository, so that constructs of the same meaning appear at the same line number (for constructs in lines from 1-308). For example, the constructor `SectionL` in HsSyn corresponds to `LeftSection` in HSE, and they both appear at line 14.

   HsSyn AST:

      https://github.com/shayan-najd/NativeMetaprogramming/blob/master/HsSyn/Syntax.hs

   HSE    AST:

     https://github.com/shayan-najd/NativeMetaprogramming/blob/master/HSE/Syntax.hs

   Missing constructors in one side appear as comments in that side.
   I have done above for the expressions, patterns, literals, declarations, and types.
   It helps me to do the comparison, and write the results as headings in wiki/Proposed-Changes.
   I hope you find it helpful as well, although there are no comments in the code.

3. Updated [wiki/Proposed-Changes](https://github.com/shayan-najd/NativeMetaprogramming/wiki/Proposed-Changes)

4. I have setup my system to develop GHC, and got myself familiar with the current implementation by implementing dummy quotation and splice mechanisms.

