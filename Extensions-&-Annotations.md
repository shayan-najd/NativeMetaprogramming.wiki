Introduction
============
As the first step in this SoH project, we are trying to find the proper design to unify the ASTs in HSE and HSE, before exposing the unified AST to the TH users.
Unlike HSE AST, HsSyn AST comes with a set of extra information baked into it. 
We refer to these extra information as annotations.
These annotations are necessary for the passes inside GHC.
However, these extra information are not necessarily useful for the external users, they make the AST unnecessarily large, and come with unnecessary dependencies (on the definition of the annotations). 
We naturally want to expose an annotation-free  AST to the TH users, while making sure that annotations can be added later per use case. 
Passes inside GHC that currently act over HsSyn AST are some of these use cases.
For example, compare the following representations of lambda terms with n-ary tuples.

[Annotation-Free](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Unannotated.hs):

```haskell
data Exp id
  = Var id
  | Abs id (Exp id)
  | App (Exp id) (Exp id)
  | Tpl [Exp id]
```
[Annotated](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Annotated.hs):

```haskell
data Exp id
  = Var            id
  | Abs Typ SrcLoc id (Exp id)
  | App Typ        (Exp id) (Exp id)
  | Tpl [Typ]      [Exp id]
  | Out Typ        (Exp id)
```

We would like the unified AST exposed to the users to be represented like the former, while a representation like the latter is what it is needed for different use cases.

## Row and column extension

Stepping back a bit, we can see this is an instance of row (record) and column (variant) extensiblity problem.

Row extensions are the new fields that are added to the constructors. 
For examples, the constructor `Abs :: id -> Exp id -> Exp id` in the annotation-free `Exp` above, is row-extended compared to the constructor `Abs :: Typ -> SrcLoc -> id -> Exp id -> Exp id` in the annotated `Exp` above. The fields of the type `Typ` and `SrcLoc` are the row extensions for the constructor `Abs`.

Column extensions are the new constructors that are added to a datatype. 
For examples, the annotation-free `Exp` above is column-extended with the constructor `Out :: Typ -> Exp id -> Exp id` compared to the annotated `Exp`. The constructor `Out :: Typ -> Exp id -> Exp id` is the column extension.

There are multiple solutions to the row/column extensibility problem, and there are multiple criteria to what solutions are acceptable.

Solutions
=========

So far, we have identified 10 solutions:

1.  Annotations stored inside the AST:

     1. Normal Sum Annotations:

         https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Sum.hs

     2. Normal Product Annotations:

         https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Product.hs

     3. Normal Recursion Annotations:

         https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Recursion.hs

     4. Indexed Sum Annotations:         

         https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/SumIndexed.hs

     5. Indexed Product Annotations:

         https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/ProductIndexed.hs

     6. Indexed Recursion Annotations:

         https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/RecursionIndexed.hs

2. Annotations stored outside the AST (in a separate table indexed with a unique identifier (UID)):

     1. Using UID stored inside the AST:

         1.   UID stored as sum annotation 

         2.  UID stored as product annotation
  
         3. UID stored as recursion annotation (Alan's solution):

               https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/External.hs

     2. Using path from the root as UID which does not need to be stored inside the AST

3. A combination of above

Assumptions and Criteria
========================

After studying HsSyn, HSE, and the design space; we can assume the following:

1. Annotations are stored inside the AST:

   We want to be able to store some annotations *inside* the ASTs, per use
   case.  Both, HSE and HsSyn do that. In GHC, the annotations appear both
   as additional fields to some of the existing constructors, and also as
   additional constructors.  Viewed under the lens of row/column extensibility
   problem, the former is row extension and the latter being column extension.

   In the example above, the constructor `Abs` is (row-)extended with annotations 
   of the types `Typ` and `SrcLoc`, and the datatype is (column-)extended with 
   the new constructor `Out`

   This assumption rules out solutions that store annotations outside the AST (2.*.* above).

2. Constructors may be annotated non-uniformly (different number of annotations and different types):

   Row extensions are not uniform in the number and type of extensions. 
   That is, type and number of additional fields may vary from one constructor to another.

   In the example above, the constructor `Var` has no row-extension, but the constructor 
   `Abs` is extended with two fields of the types `Typ` and `SrcLoc`.

   This assumption rules out solutions with a plain type parameter to represent type of 
   all row extensions.

3. Annotated AST should be at least as large as the non-annotated one:

   Extended AST should be able to carry at least the same amount of information as the original
   AST.

   In above example, the annotated version of `Exp` is able to carry at least the same amount of 
   information as the original datatype.

   All of the solutions discussed so far respect this.

4. Annotated AST should not be too large (which will cause problems with totality checker discussed earlier):

   Extending AST should not allow storing more information that the ones intended by the extensions. 
   Some of the solutions discussed so far respect the assumptions above, but by allowing "too much"
   annotations. It is particularly harmful since it forces programmers to use catch-all cases
   to silent the totality checker.

   For example, consider the following method to introduce row extensions (sum annotation):
   ```haskell
   data Exp row id
     = Var id     
     | Abs id           (Exp row id)
     | App (Exp row id) (Exp row id)
     | Tpl [Exp row id]
     | Ann row (Exp row id)
   ```
   It allows for constructing a term like 

   ```haskell
   let a0 , a1, ..., an :: Typ
       a0 = ... 
       a1 = ... 
       ...
       an = ...
       l , m :: Exp Typ id
       l = ...
       m = ...
   in Ann a0 (Ann a1 (... (Ann an (App l m)))
   ```
   while the intended row extension (annotation) for `App`, in the annotated `Exp` above,
   has only *one* field of the type `Typ` 
   (i.e., `App :: Typ -> Exp id -> Exp id -> Exp id` in the annotated `Exp` above).

   This assumption rules out normal sum annotations, since they can only model a list of 
   annotations (as above), and cannot be used when a constructor has a single annotation. 
   (The [translations](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Translations.hs) between different annotation methods, also shows this)
   This assumption also rules out normal product or recursion annotations since, by using them, every 
   constructor is assigned the same row extension while some of the constructors may require less or no row
   extension. (related to Assumption 2)

5. The definition of ASTs may not be polluted (Richard rightly uses the word "ugly" here) with indices and GADT style definitions (though extensions may use GADTs, or the like).

   It rules out Solution A.4 and solution A.6.

The only remaining solution is Solution A.5.

Other Pros and Cons (outdated currently)
========================================


[Normal Sum Annotations (Solution 1.i)](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Sum.hs)
---------------------------------------

Pros:
   * annotations are always optional. E.g., when constructing syntax trees where you don't have interesting location information, you can just not put a location annotation. 

Cons:
   * danger that annotations might start to have semantic meaning.  It should always be the case that erasing all annotations should produce something which is semantically identical to the starting point, right?

[Normal Product Annotations (Solution 1.ii)](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Product.hs)
--------------------------------------------

Pros:
   * It's the design that HSE follows (HSE is popular and practical). 
   * It guarantees that every node is annotated, useful in some applications.

Cons:
   * You can't deal with annotations in one place. E.g., in GHC the location annotation is dealt with once, and put in the monad, and the dozens of individual cases don't need to bother about it. 
   * The huge disadvantage is that every piece of code that builds trees is forced to add annotations. For location information it's pretty tiresome, even when it's totally clear what the info is.
    
[Normal Recursion Annotations (Solution 1.iii)](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/Recursion.hs)
-----------------------------------------------

Pros:
   * you know exactly where an annotation will be.  Eg there are lots of `getLoc` calls in the compiler.
   * HsSyn is already annotated with source locations in this way (less change)
   * different kinds of annotations can co-exist without conflict, as it is just an index from the AST to the annotations. There may be scope to re-use some machinery for managing/processing annotations in this model between different users of them.  (Alan)  

Cons:
   * you have to put an annotation whether you like it or not.  In practice this enforced alternation is extremely tiresome.  This completely kills usability.
   * you might need to be careful about reconstructing ASTs.  Easiest solution: hash consing.  This has been used for annotations in the Lisp world for decades, and has proven its worth.

[Indexed Sum Annotations (Solution 1.iv)](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/SumIndexed.hs)
-----------------------------------------

[Indexed Product Annotations (Solution 1.v)](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/ProductIndexed.hs)
--------------------------------------------

[Indexed Recursion Annotations (Solution 1.vi)](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/RecursionIndexed.hs)
-----------------------------------------------

Annotations stored outside the AST -- UID stored inside AST (Solutions 2.i.*)
-----------------------------------------------------------
(includes [UID stored as recursion annotation (Alan's solution)](https://github.com/shayan-najd/NativeMetaprogramming/blob/master/Comparison/External.hs))

Pros:
   * you can add annotations only where you need them.    
   * sharing.  If many nodes are annotated in the same way, the annotation, even if large, can be stored once.
   * you can add annotations for things that are not sub-trees.  E.g. Alan wants the source location for each comma and keyword; but commas and keywords don't exist in the AST at all.  You could add a whole bunch of src-locs to each construct but that would be hugely burdensome.

Cons:
   * depending on how UID is stored it inherits the cons of the corresponding annotation method (i.e., Solutions 1.*)

Annotations stored outside the AST -- Using path from the root as UID (Solution 2.ii)
-------------------------------------------------------------------------------------

Pros:
   * you can add annotations only where you need them.    
   * sharing.  If many nodes are annotated in the same way, the annotation, even if large, can be stored once.
   * you can add annotations for things that are not sub-trees.  E.g. Alan wants the source location for each comma and keyword; but commas and keywords don't exist in the AST at all.  You could add a whole bunch of src-locs to each construct but that would be hugely burdensome.

Cons:
   * You cannot move pieces of an annotated AST around, each piece has "global" scope in the annotations.



A combination of above (Solution 3)
-----------------------------------
