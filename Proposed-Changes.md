The [preliminary plan](https://github.com/shayan-najd/NativeMetaprogramming/wiki/Landscape-Summary#course-of-action) is to update HsSyn AST by the following proposed changes.

Jacques: I have 'updated' the preliminary plan to first do a proper analysis of the 3 different ASTs, their uses, and their requirements.

# Parameterising Over Annotation Type

Should we parameterise the AST based on the type of the binders (as in GHC) *and* the type of annotations (as in HSE)?

For example,

```haskell
data HsExpr id = ...
```
changes to
```haskell
data Exp ann id = ...
type HsExpr id = Exp SrcSpan id
```
Simon: please let's give some use-cases for annotations.  GHC uses them for source locations.  What else?  The whole point of parameterising is to be able to vary them.  (Jacques concurs)

Shayan: I vote for such parameterisation, but suspect there are some other forms of annotations in the GHC AST that may not be necessary for metaprogramming.

Richard: Sounds reasonable to me.

Jacques: exactly because the different ASTs have different use cases, they will have different needs for annotations.  For metaprogramming, you really do want annotations -- generally these come from doing (partial!) abstract interpretations of specific sub-trees.  So being polymorphic over annotations is very important.

# Where to Store Annotations

Where should annotations, like source locations, appear in the AST?

(The following are the options identified in from Najd (2013); if you have other suggestions please add)

1. Product-Annotations,
   where each node (constructor) in the AST contains an annotation, e.g.,
   ```haskell
   data Exp ann id = Lit ann Lit
                   | App ann (Exp ann id) (Exp ann id)
                   | ...
   ```
   as done in HSE AST;

   Pros:
   * It's the design that HSE follows (HSE is popular and practical). 
   * It guarantees that every node is annotated, useful in some applications.

   Cons:
   * You can't deal with annotations in one place.  Eg. in GHC the location annotation is dealt with once, and put in the monad, and the dozens of individual cases don't need to bother about it. I (Simon) think (1) is a non-starter.
   * The huge disadvantage is that every piece of code that builds trees is forced to add annotations. For location information it's pretty tiresome, even when it's totally clear what the info is.
    
2. Sum-Annotations,
   where annotations are carried in a separate wrapper node, e.g.,
   ```haskell
   data Exp ann id = Ann ann (Exp ann id)
                   | Lit Lit
                   | App (Exp ann id) (Exp ann id)
                   | ...
   ```
   as done in Feldspar; and

   Pros:
   * annotations are always optional. Eg when constructing syntax trees where you don't have interesting location information, you can just not put a location annotation.  Fantastic!

   Cons:
   * danger that annotations might start to have semantic meaning.  It should always be the case that erasing all annotations should produce something which is semantically identical to the starting point, right?

3. Recursion-Annotations,
   where each recursion point is annotated, e.g.,
   ```haskell
   newtype AnnExp ann id = Ann ann (Exp ann id)
   data Exp ann id = Lit Lit
                   | App (AnnExp ann id) (AnnExp ann id)
                   | ...
   ```
   as done in HsSyn AST.

   Pros:
   * you know exactly where an annotation will be.  Eg there are lots of `getLoc` calls in the compiler.
   * HsSyn is already annotated with source locations in this way (less change)
   * different kinds of annotations can co-exist without conflict, as it is just an index from the AST to the annotations. There may be scope to re-use some machinery for managing/processing annotations in this model between different users of them.  (Alan)  

   Cons:
   * you have to put an annotation whether you like it or not.  In practice this enforced alternation is extremely tiresome.  This completely kills usability.
   * you might need to be careful about reconstructing ASTs.  Easiest solution: hash consing.  This has been used for annotations in the Lisp world for decades, and has proven its worth.
 
   
4. A combination of all

5. External table ([Alan's approach](https://ghc.haskell.org/trac/ghc/wiki/ApiAnnotations)),
   where every node is decorated by a `SrcSpan` (by method (3) above) and annotations are stored in a separate key-value map such that the key corresponding to a node is the pair of the corresponding `SrcSpan` value and a keyword corresponding to the constructor of the node. Currently the keyword is `AnnKeywordId`, 
and Alan's proposal is to extend it to `(SrcSpan,Constr)`.

   Pros:
   * you can add annotations only where you need them.    
   * sharing.  If many nodes are annotated in the same way, the annotation, even if large, can be stored once.
   * you can add annotations for things that are not sub-trees.  E.g. Alan wants the source location for each comma and keyword; but commas and keywords don't exist in the AST at all.  You could add a whole bunch of src-locs to each construct (variant of (1)) but that would be hugely burdensome.

   Cons:
   * In method (5), method (3) is used to store `SrcSpan` for each node, therefore it inherits the disadvantages of (3) such that each node needs to be annotated with `SrcSpan`.

    
Simon: I think (2) is worth a try, with some judicious use of `Located blah` where you want to be certain of a location info. 

Simon: 
I rather like Alan's approach [(5) above] a separate table of API annotations because it is so non-invastive.

Shayan: I vote for (2)+(3) combination. This way, if annotations are parametric, we can simulate (5) also.

Jacques: I vote for (5).  Strongly against (3), which will kill usability
Jacques adds: just knowing advantages and disadvantages is not enough.  You need to have some planned use-cases, so that you can *test* whether your solution actually meets its requirements.  

Richard: No opinion

# Grouping Related Nodes 

Should related nodes be grouped together?
For example, list comprehensions, parallel array comprehensions, do notations, and other similar syntactic terms are all represented by the constructor `HsDo` in HsSyn AST, where its first argument, of the type `HsStmtContext`, is used to distinguish between them. In HSE AST, often a separate constructor is assigned to these. 

The choices are

1. As flat as possible
   
2. As flat as in HSE AST
   
   Pros:
   * it avoids defining a separate datatypes (like `HsStmtContext`), which makes the representation less complicated pedagogically
   * it is closer to the parse tree, and hence easier to understand

3. As grouped as possible

4. As grouped as in HsSyn AST

5. Let's discuss per case

Shayan: 
I vote for (2). In general, I am in favour of assigning separate constructors, as in HSE.
Sometimes such grouping forces adding dummy fields as place-holders. In practice, there are trade-offs between how nested/flat, we want it to be. Possibly, we should decide such nested/flatness per constructor. HSE AST seems to provide a good economy.

Richard: 
This is always a judgment call, I think. I believe GHC has made its decisions based on what's easier to implement. The different `HsDo` forms all lead to similar processing downstream, so it's convenient to group. This convenience might not be realized if you're doing something other than compilation however.

Jacques: As Richard says, and I have inserted above, it really depends on the requirements.  So without have use cases spelled out, it is rather premature to say which one will end up working well.

# Renaming Constructors
Should the name of constructors (and some datatypes) carry  a `Hs` prefix?
If the goal is to distinguish between ASTs in different passes of compiler, why not using qualified names?
For example, why not using `Hs.App` instead of `HsApp` in the compiler, and allowing users of (Native) Template Haskell to write `App` instead of `HsApp`.

Shayan: I vote for dropping `Hs` prefix.

Jacques: No opinion.

Alan: The GHC AST is deeply baked in to GHC. Changing it may not be all that trivial, especially in the scope of a summer-of-code proposal. Of course the output of the project could just be recommendations, but they need to be validated against an implementation. (Shayan: alpha renaming is one of the simplest changes we can do to HsSyn AST, and in this SoH project we are aiming to change HsSyn AST a bit more than this (I hope). Surely, the expected output of this project is more than a set of recommendations.)

# Backwards Compatibility
Do we want to keep the current TH AST, as a library on top of the *new* HsSyn AST? Or, we want to drop TH AST all together?

Simon:
[We should possibly drop TH AST altogether.]

I’m not sure this [(keeping the current TH AST)] is feasible, or even desirable, except as a backward compatibility measure to keep old programs working.
- desirability: THSyn is a big data type all by itself and our goal is to get rid of big data types that have to be kept in sync.

- feasibility: converting from TH Names to HsSyn Names is a monadic operation; it’s more than an easy, pure compatibility shim.

I’m sure that there will, in the end, be a compromise: do we want TH users to use HsSyn, and thus get full access to GHC’s functions etc over HsSyn and never be out of date; but at the price of a rather more complex data type?

For HSE, the goal is much more similar to HsSyn, so I’m more optimistic about merging.  

Shayan: OK, I also vote for dropping the current TH AST all together. 

Though, I trust the senior GHC developers to manage the potential angry TH users :) We should convince them that it is for their own good, since in the current design, TH-based code would have broken every now and then anyway (due to the necessary updates to TH to keep it in sync with GHC).

# Smaller Changes

## Lit vs OverLit
Should we keep `OverLit`? 
HSE does not have `OverLit`.

In HsSyn AST, literals are presented in two ways `Lit` and `OverLit`, where the former represents plain literals, while the later represents the overloaded ones. 

Shayan: Why `OverLit l` is not treated as `App fromX (Lit l)`, with an `X` corresponding to type of `l`? Is it to facilitate error reporting? Does it have to do with the defaulting mechanism? 

## Lambda
Which representation of lambda abstractions do we want?

1. HSE style: `Lam :: [LPat id] -> (LExp id) -> Exp id`, or 

2. HsSyn style: `Lam :: MatchGroup id (LExp id) -> Exp id`.

(lambda case, however, in HSE and HsSyn are represented in the same way)

Shayan: I vote for (1). More intuitive, less nested (no need to construct `MatchGroup`), and closer to the parse tree.

## Existing vs New 
To represent nonterminals of the grammar in the AST, we need to choose a type.

The choices are

1. pick from the existing types (e.g., by type synonyms), like list
 
   Pros:
   * using existing datatypes makes the code easier to read, and allows for direct reuse of existing functions.

   Cons: 
   * it would be harder to enforce constraints that avoid ill-formed terms. For example, consider `Lam :: [LPat id] -> (LExp id) -> Exp id`, where lists can be empty, while a lambda with no patterns (no variables) is invalid in Haskell. (Though, in some other languages, `\ -> M` represents thunks.)

2. define a new datatype?

Shayan: In general, I vote for (2), unless there are clear engineering trade-offs in favour of (1).
