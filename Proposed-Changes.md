The [preliminary plan](https://github.com/shayan-najd/NativeMetaprogramming/wiki/Landscape-Summary#course-of-action) is to update HsSyn AST by the following proposed changes.

# Parameterising Over Annotation Type

Simon: please let's give some use-cases for annotations.  GHC uses them for source locations.  What else?  The whole point of parameterising is to be able to vary them.

Should we parametrise the AST based on the type of the binders (as in GHC) *and* the type of annotations (as in HSE)?

For example,

```haskell
data HsExpr id = ...
```
changes to
```haskell
data Exp ann id = ...
type HsExpr id = Exp SrcSpan id
```

Shayan: I vote for such parameterisation, but suspect there are some other forms of annotations in the GHC AST that may not be necessary for metaprogramming.

Richard: Sounds reasonable to me.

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

2. Sum-Annotations,
   where annotations are carried in a separate wrapper node, e.g.,
   ```haskell
   data Exp ann id = Ann ann (Exp ann id)
                   | Lit Lit
                   | App (Exp ann id) (Exp ann id)
                   | ...
   ```
   as done in Feldspar; and

3. Recursion-Annotations,
   where each recursion point is annotated, e.g.,
   ```haskell
   newtype AnnExp ann id = Ann ann (Exp ann id)
   data Exp ann id = Lit Lit
                   | App (AnnExp ann id) (AnnExp ann id)
                   | ...
   ```
   as done in HsSyn AST.

4. A combination of above

5. Simon asks: What about Alan's API annotations approach?  https://ghc.haskell.org/trac/ghc/wiki/ApiAnnotations

Simon: you don't say anything about advantages and disadvantages!  Surely that's the basis on which we decide.  For example:

* Advantage of (2): annotations are always optional. Eg when constructing syntax trees where you don't have interesting location information, you can just not put a location annotation.  Fantastic!

* Advantage of (3): you know exactly where an annotation will be.  Eg there are lots of `getLoc` calls in the compiler.

* Disadvantage of (3) you have to put an annotation whether you like it or not.  In practice this enforced alternation is extremely tiresome.

* Disadvantage of (1): you can't deal with annotations in one place.  Eg. in GHC the location annotation is dealt with once, and put in the monad, and the dozens of individual cases don't need to bother about it.  I think (1) is a non-starter.

* Advantage of (5): you can add annotations for things that are not sub-trees.  E.g. Alan wants the source location for each comma and keyword; but commas and keywords don't exist in the AST at all.  You could add a whole bunch of src-locs to each construct (variant of (1)) but that would be hugely burdensome.

What other tradeoffs are there?

Simon: I think (2) is worth a try, with some judicious use of `Located blah` where you want to be certain of a location info. 

Shayan: I vote for (3), though I do not have a strong opinion about this.

Richard: No opinion

Simon: The huge disadvantage [of approach (1) above] is that every piece of code that builds trees is forced to add annotations. For location information it's pretty tiresome, even when it's totally clear what the info is.
I rather like Alan's approach [(?) above] a separate table of API annotations because it is so non-invastive.

# Groupping Related Nodes 

Should related nodes be grouped together?
For example, list comprehensions, parallel array comprehensions, do notations, and other similar syntactic terms are all represented by the constructor `HsDo` in HsSyn AST, where its first argument, of the type `HsStmtContext`, is used to distinguish between them. In HSE AST, often a separate constructor is assigned to these. 

Shayan: 
In general, I am in favour of assigning separate constructors, as in HSE, since

1. it avoids defining a separate datatypes (like `HsStmtContext`), which makes the representation less complicated pedagogically;

2. it is closer to the parse tree; and

3. sometimes such grouping forces adding dummy fields as place-holders. In practice, there are trade-offs between how nested/flat, we want it to be. Possibly, we should decide such nested/flatness per constructor. HSE AST seems to provide a good economy.

Richard: 
This is always a judgment call, I think. I believe GHC has made its decisions based on what's easier to implement. The different `HsDo` forms all lead to similar processing downstream, so it's convenient to group. This convenience might not be realized if you're doing something other than compilation however.

# Renaming Constructors
Should the name of constructors (and some datatypes) carry  a `Hs` prefix?
If the goal is to distinguish between ASTs in different passes of compiler, why not using qualified names?
For example, why not using `Hs.App` instead of `HsApp` in the compiler, and allowing users of (Native) Template Haskell to write `App` instead of `HsApp`.

Shayan: I vote for dropping `Hs` prefix.




