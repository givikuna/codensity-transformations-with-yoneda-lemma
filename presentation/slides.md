# Formalizing Codensity Transformations in Category Theory

#### Mentee: Givi Tsvariani

#### Mentor: Anna Rose

---

## Introduction to Category Theory:

- Category Theory is a theory of mathematical structures and their relations.
- Focuses on the relations between objects than on objects themselves.
- The main mathematical object is the [[Category (Category Theory)|Category]].

---

## Goals:

- In this presentation we are going to see how [[Category Theory|Category Theory]] can be used to prove the logic of some [[Compiler Optimizations|compiler optimizations]] in [[Haskell (Programming Language)|Haskell]].

---

## Defining a Category:

- Consider a [[Category (Category Theory)|category]] $C$.
- It contains:
    - A [[Class (Set Theory)|class]] of [[Objects of a Category|objects]] $\text{Ob}(C)$
    - A [[Class (Set Theory)|class]] of [[Morphism (Category Theory)|morphisms]] (arrows between objects) $Hom_C$
        - $\text{Hom}_C(A,B)$ refers to the [[Class (Set Theory)|class]] of [[Morphism (Category Theory)|morphisms]] from $A$ to $B$.

- Such that:
    - Each Object has an [[Identity Morphism|Identity Morphism]]:
        - $\forall A\in\text{Ob}(C). \text{ }\exists \text{id}_A:A\rightarrow A$.
    - Morphisms [[Morphism Composition (Category Theory)|Compose]]:
        - $\exists f: A \rightarrow B, g: B \rightarrow C. \implies \exists g \circ f: A \rightarrow C$.

---

## Examples of Categories:

- $\text{Set}$:
    - Objects: [[Set (Set Theory)|sets]]
    - Morphisms: [[Set Mapping|maps]]
- $\text{Group}$:
    - Objects: [[Group (Group Theory)|groups]]
    - Morphisms: [[Group Homomorphism|group homomorphisms]]
- $\text{Ring}$:
    - Objects: [[Ring (Ring Theory)|rings]]
    - Morphisms: [[Homomorphism of rings|ring homomorphisms]]
- $\text{Cat}$:
    - Objects: [[Category (Category Theory)|categories]]
    - Morphisms: [[Functor (Category Theory)|functors]]

---

## Functors:

#### Consider the Functor: $F:C\rightarrow D$

- Maps [[Objects of a Category|objects]] of $C$ to [[Objects of a Category|objects]] of $D$:
    - $\forall c \in \text{Ob}(C). \text{ }\exists F(c)\in \text{Ob}(D)$.

- Maps [[Morphism (Category Theory)|morphisms]] of $C$ to [[Morphism (Category Theory)|morphisms]] of $D$:
    - $\forall f:c\rightarrow c'. \text{ }\exists F(f):F(c)\rightarrow F(c')$ where $c,c'\in\text{Ob}(C)$.
- Such that:
    - For any [[Morphism Composition (Category Theory)|composable]] $f$, $g$, in $C$, there exists $F(g)\circ F(f)=F(g\circ f)$ in $D$.
    - For each [[Objects of a Category|object]] $c$ in $C$, $F(1_C)=1_{F(c)}$

---

## Examples of Functors:

#### The Covariant Hom-Functor $\text{Hom}_C(a,-)$:

- Maps any [[Category (Category Theory)|category]] $C$ to a category of [[Set (Set Theory)|sets]]:
    - Consider $a\in\text{Ob}(C)$
    - Let $F:C\rightarrow\text{Set}$ s.t. $F=\text{Hom}_C(a,-)$
        - For [[Objects of a Category|Objects]]:
        - Then $\forall x\in C. \text{ }F(x)=\text{Hom}_C(a,x)$.
        - Essentially mapping all objects $x$ to the set of [[Morphism (Category Theory)|morphisms]] from $a$ to $x$

        - For [[Morphism (Category Theory)|Morphisms]]:
            - Let $g:X\rightarrow Y$ in $C$.
            - Then $F(g):\text{Hom}_C(a,X)\rightarrow\text{Hom}_C(a,Y)$.

---

## Natural Transformations:

- Consider two [[Functor (Category Theory)|functors]]:
    - $F:C\rightarrow D$
    - $G:C\rightarrow D$
- A [[Natural Transformation|natural transformation]] $\alpha: F\Rightarrow G$ is a collection of [[Morphism (Category Theory)|morphisms]] in $D$ such that for every [[Objects of a Category|object]] $A$ in $C$, there is a [[Morphism (Category Theory)|morphism]]:
    - $\alpha_A:F(A)\rightarrow G(A)$
- These individual morphisms are called the [[Components of a Natural Transformation|components]] of $\alpha$ at $A$.
- Essentially, a [[Natural Transformation|natural transformation]] maps a [[Functor (Category Theory)|functor]] to another [[Functor (Category Theory)|functor]].

---

## Yoneda Lemma:

- Consider a [[Category (Category Theory)|category]] $C$.
- Let $F:C\rightarrow\text{Set}$ be some [[Covariant Functor|covariant functor]].
- Let $a\in\text{Ob}(C)$ be a fixed object in $C$.

- The [[Yoneda Lemma]] states that there exists a [[Natural Isomorphism|natural isomorphism]] between the set of [[Natural Transformation|natural transformations]] from $\text{Hom}_C(a,-)$ to $F$ and the [[Set (Set Theory)|set]] $F(a)$.
- Formally:
    - $\text{Nat}(\text{Hom}_C(a,-), F) \cong F(a)$

---

## Haskell:

- [[Haskell (Programming Language)|Haskell]] is a [[Functional Programming|functional programming]] language that utilizes monads to allow for purely functional logic.
- It essentially allows for creating logic "without side effects."

---

## Monads:

- In [[Functional Programming|functional programming]], [[Monad (Functional Programming)|monads]] are used to sequence operations and abstract away possible functional [[Functional Impurities|impurities]].
- Monads act as containers for values and computation.

---

## The Free Monad:

- The [[Free Monad (Haskell)|Free Monad]] is a recursive data structure that allows for building an [[Abstract Syntax Tree]] of a [[Programming Language|programming language]].
- It has two states: `Pure` (where it stops running) and `Free` (where it continues on).
- In Code:

```Haskell
data Free f a
	= Pure a
	| Free (f (Free f a))
```

---

## Left-Associativity:

- The `Free` Monad is generally left-associative with its binds.
- Consider `m`, `f`, `g`, and `h` to be tree-like structures.
- Then `m >>= f >>= g >>= h` $\equiv$ `((m >>= f) >>= g) >>= h`.
- This is of $O(n^2)$ [[Time Complexity (Algorithms)|time complexity]].

---

## Right-Associativity:

- The [[Time Complexity (Algorithms)|time complexity]] would become $O(n)$ if evaluated in a right-associative way as the code only reads each element one time.
- `(m >>= (f >>= (g >>= h)))`.
- This causes a [[Time Complexity (Algorithms)|time complexity]] of $O(n)$.

---

## The Codensity Transformation:

- The optimization is achievable by something called a [[Codensity Transformation (Haskell)|Codensity Transformation]].

---

## The Codensity Monad:

```Haskell
newtype Codensity m a = Codensity {
	runCodensity :: forall r. (a -> m r) -> m r
}
```

Can be written mathematically as:

$$
\large \forall r. (a\rightarrow m(r))\rightarrow m(r)
$$

---

## Time Complexity:

- When we wrap a `Free` Monad into the `Codensity` type, we abstract the data structure away into continuation-passing style.
- We replace physical [[Node (Graph Theory)|nodes]] in the [[Tree (Graph Theory)|tree]] with [[Function (Programming)|functions]].
- Because of this, the bind operation `>>=` for the `Codensity` monad does not need to repeatedly traverse the tree-like structure generated by `Free`, therefore leading to a far more efficient system.

---

## Hask:

- [[Hask (Haskell)|Hask]] is the theoretical [[Category (Category Theory)|category]] that serves as the foundation for Haskell's type system and relationship with Category Theory.
- It is composed of:
    - Objects: Haskell Types (`Int`, `String`, `Bool`, `Float`, `Maybe Float`)
    - Morphisms: Haskell Functions between the types
        - $f:A\rightarrow B$ for some types $A$ and $B$
        - `f :: A -> B` for some types `A` and `B`
    - Identity: For every object $A$ there exists an identity morphism.
        - $\text{id}_A:A\rightarrow A$
        - `id :: A -> A`
    - Composition:
        - Given two functions $g:B\rightarrow C$ and $f: A\rightarrow B$ there exists a $g\circ f: A\rightarrow C$
        - In Haskell for `g :: B -> C` and `f :: A -> B`, there exists `g . f` such that `(g . f) x = g (f x)`. allowing for function composition

---

## Unfortunate Reality of Hask:

- Hask isn't truly a category due to the way types really work in Haskell.
- Its [[Lazy Evaluation|lazy]] style of evaluation and strictness for specific computations (like `seq` and bottoms) mean Hask cannot be a true category.
- But for our purposes, the aspects of Haskell that make Hask not a real category can be reasonably ignored.

---

## Kleisli Categories:

- A [[Kleisli Category|Kleisli Category]] is a [[Category (Category Theory)|category]] naturally assigned to any [[Monad (Functional Programming)|monad]] $m$.
- It is composed of:
    - Objects: still Haskell types
    - Morphisms:
        - Going from $A$ to $B$ requires $f: A\rightarrow m(B)$ where $B$ gets placed inside of the monad $A$
        - `a -> m b`
    - Identity:
        - $\text{id}_A:A\rightarrow m(A)$
        - In Haskell this is `return :: a -> m a`
    - Composition:
        - Let $f:A\rightarrow m(B)$
        - Let $g:B\rightarrow m(C)$
        - Then, $g\circ f: A\rightarrow m(C)$
        - In Haskell: `(>=>) :: (a -> m b) -> (b -> m c) -> (a -> m c)`

---

## Kl(m):

- Consider the [[Kleisli Category]] of monad $m$:
- That category would be $\text{Kl}(m)$.

---

## Yoneda Lemma for Codensity Transformations:

- We can map the abstract variables of the [[Yoneda Lemma|Yoneda Lemma]] to the specific structures we just defined.
- Let the category $C$ be the Kleisli Category $\text{Kl}(m)$.
- Let $A$ and $R$ be objects in $\text{Kl}(m)$ (they are standard Haskell types).
- Because we are in a Kleisli Category the arrows are $A\rightarrow m(R)$.

---

## The Functor $F$:

- We need to define the functor $F:\text{Kl}(m)\rightarrow\text{Hask}$.
- Let $F:\text{Kl}(m)\rightarrow\text{Hask}$ be a functor that maps an object (a Haskell type) $R$ to $m(R)$ in $\text{Hask}$.
- For $F$ to be a valid functor, it must map morphisms while preserving structure:
    - Let $f:X\rightarrow Y$ in $\text{Kl}(m)$.
    - Then $F(f)$ must map like: $F(f): m(X)\rightarrow m(Y)$ in $\text{Hask}$.
    - In Haskell this mapping is _exactly_ the bind operator `>>=`.
    - Takes a monadic value $m(X)$ and $X\rightarrow m(Y)$ and yields $m(Y)$.
- Therefore, $F$ is a valid functor.

---

## The Restated Yoneda Lemma:

- Recall the original symbolic representation of the [[Yoneda Lemma]]:
    - $\text{Nat}(\text{Hom}_C(a,-), F) \cong F(a)$
- A [[Natural Transformation|natural transformation]] requires a mapping across _every_ [[Objects of a Category|object]] in the [[Category (Category Theory)|category]].
- So the $\text{Nat}$ symbolic representation can be replaced by $\forall$:
    - $\forall r.(\text{Hom}_C(A,R)\rightarrow F(R))\cong F(A)$.
    - Note: This only works when dealing with [[Haskell (Programming Language)|Haskell]] because `forall` in Haskell implies [[Naturality]],
- Substituting the new values results in the following:
    - $\forall r. ((A\rightarrow m(R))\rightarrow m(R)) \cong m(A)$.
- This looks exactly like the type signature for the `Codensity Monad`:
    - `forall r. (a -> m r) -> m r`.
- Therefore, we have proven that `Codensity m a` is isomorphic to $m(a)$.

---

## The Isomorphism:

- The Codensity Monad is [[Isomorphism|isomorphic]] to the monad `m` of the [[Kleisli Category]].
- Since these two monads are isomorphic, transforming to one and then transforming back should, by definition, retain data and structural integrity.

---

## Conclusion:

- By transforming left-associated binds to right-associated binds, we speed up the process of binding.
- `(((m >>= f) >>= g) >>= h)` becomes `(m >>= (f >>= (g >>= h)))`.
- We went from $O(n^2)$ to $O(n)$ without changing the meaning and the logic of the code.
- And the Yoneda lemma guarantees that this optimization is safe from messing with the logic.
- Category Theory is guaranteeing software's ability to perform logically at high speeds.

## Thank You
