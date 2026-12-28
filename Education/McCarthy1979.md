---
category: Education
---

# G&Ouml;DEL'S LEMMA AND APPLICATIONS IN FIRST ORDER LISP

**John McCarthy**
Artificial Intelligence Laboratory, Computer Science Department
Stanford University, Stanford, California 94305
ARPANET: MCCARTHY@SU-AI

*Source: `GOEDEL[W79,JMC]`, SAIL archive, file dated 1979-01-17 ([https://saildart.org/GOEDEL[W79,JMC]](https://saildart.org/GOEDEL[W79,JMC])). Converted from [PUB](https://www.saildart.org/PUB.TES[S,DOC]) markup to [Markdown](https://en.wikipedia.org/wiki/Markdown). Text is McCarthy's; equation labels (a1 to a7) are the original PUB labels.*

## [The Diagonalization Lemma](https://plato.stanford.edu/entries/goedel-incompleteness/sup2.html)

The object of this note is to give a compact treatment of Goedel's Lemma in an axiomatization of Lisp in a first order logic fortified by first order lambda notation. The Lisp Goedel numbering [is] trivial by letting expressions be their own Goedel numbers, and the first order lambdas enable one to avoid the circumlocutions of the conventional treatment. The circumlocutions arise from the fact that Goedel's lemma is really about the application of first order predicate expressions to themselves, but a logic not admitting complex predicate expressions has to get around this fact by using wffs with one free variable and taking this variable to be *x* or some other standard name.

Adding first order lambdas to first order logic does not change its basic character, because any wff containing them can be transformed to an equivalent wff without them by making the indicated lambda conversions. As will be seen, however, it makes the metamathematics simpler, and it has other advantages for mathematical theory of computation.

Goedel's lemma is a key technical result making possible proofs of Goedel's incompleteness theorems in various forms, Tarski's theorem on the undefinability of truth, and other negative results of recursive function theory and formalized arithmetic. Goedel imbedded a special case in a longer proof, and other authors have isolated it. For an elegant conventional treatment we refer to (Boolos and Jeffrey 1974).

Let *p* be a one argument predicate expression in Lisp. We define

```
(a1)   diag p ← <p <" p>>
```

which becomes

```
(a1a)  (∀p)(diag(p) = <p <" p>>)
```

as a formula of logic and

```
(a2)   (DEF (DIAG P) (L P (L (" ") P))))
```

in compact S-expression Lisp. As a formula in a first order axiomatization of Lisp written in S-expressions, it would be

```
(a2a)  (∀ (P) (= (DIAG P) (L P (L (" ") P))))
```

Let *b* be a one place predicate expression, and consider the sentence

```
(a3)   g = ((λ (P) (b (DIAG P))) (" (λ (P) (b (DIAG P)))))
```

Performing the lambda conversion indicated in (a3) and carrying out the indicated evaluations of DIAG applied to quoted arguments gives

```
(a4)   g = ((λ (P) (b (DIAG P))) (" (λ (P) (b (DIAG P)))))
         = (b (DIAG (" (λ (P) (b (DIAG P))))))
         = (b (L (" (λ (P) (b (DIAG P)))) (L (" ") (" (λ (P) (b (DIAG P)))) )))
         = (b (L (" (λ (P) (b (DIAG P)))) (" (" (λ (P) (b (DIAG P))))) ))
         = (b (" ((λ (P) (b (DIAG P))) (" (λ (P) (b (DIAG P))))) ))
         = (b (" g))
```

Goedel's Lemma then takes the form

> **Theorem** - If *b* is a predicate expression of one argument in our first order language of Lisp, then there is a wff *g* satisfying
>
> ```
> (a5)   ⊢ g ≡ b <" g>
> ```
>
> or in S-expression form
>
> ```
> (a6)   (THEOREM (≡ g (b (LIST (" ") g))))
> ```

The proof is just the above calculation. The only rules used are lambda conversion, which is part of the logic with first order lambdas, and the computation of the Lisp function LIST applied to constant arguments.

**Remark:** In the above form, Goedel's lemma is just an imitation of a fixed point theorem of the lambda calculus, i.e. that `[λ x f(x(x))][λ x f(x(x))]` converts to `f([λ x f(x(x))][λ x f(x(x))])` and is therefore a fixed point of f. It is proved by just carrying out the indicated lambda conversion.

**Notational confession:** A desire for compactness has led to compressing Lisp notation according to the following table:

| Symbol | Stands for |
|--------|-----------|
| `"`    | QUOTE     |
| `λ`    | LAMBDA    |
| `L`    | LIST      |

**Further confession:** The afore-used S-expression theory of Lisp hasn't been written down. It is along the lines of (Cartwright and McCarthy 1979) but in S-expressions and simpler. Since only a version analogous to Abraham Robinson's Q is required, we don't need induction but only the algebraic properties of the basic functions and the recursive formula

```
(a7)   x ≤ y ≡ atom x ∨ [¬atom y ∧ [x = y ∨ x ≤ qa y ∨ x ≤ qd y]]
```

Maybe Goedel's lemma doesn't even require ≤.

The applications promised in the title are yet to come.

<hr>

## References

Boolos, George and Richard Jeffrey (1974): *Computability and Logic*, Cambridge University Press ([CUP](https://www.cambridge.org/core/books/computability-and-logic/440B4178B7CBF1C241694233716AB271)).

Cartwright, Robert and John McCarthy (1979): "First Order Programming Logic", in *Proceedings of the 6th ACM SIGACT-SIGPLAN Symposium on Principles of Programming Languages* (POPL '79), San Antonio, Texas, pp. 68-80. ACM. DOI: [10.1145/567752.567759](https://doi.org/10.1145/567752.567759).

Cartwright, Robert and John McCarthy (1979): "Recursive Programs as Functions in a First Order Theory", in E. K. Blum, M. Paul and S. Takasu (eds.), *Mathematical Studies of Information Processing*, Lecture Notes in Computer Science, vol. 75, pp. 576-629. Springer, Berlin, Heidelberg. DOI: [10.1007/3-540-09541-1_40](https://doi.org/10.1007/3-540-09541-1_40). Also available as a Stanford Artificial Intelligence Laboratory memo, March 1979 ([DTIC scan](https://apps.dtic.mil/sti/pdfs/ADA071421.pdf)).

*Editorial note: McCarthy cites "(Cartwright and McCarthy 1979)" without a title, and two papers by these authors appeared that year. The first is probably the one meant: the second paper cites a single "Cartwright and McCarthy 1979", and that is the POPL paper. McCarthy's Lisp axioms, however, resemble those given in the second paper.*

<hr>

## Conversion notes

- `%8r` in (a5) is rendered as `⊢`, a plausible reading of the SAIL font-8 symbol for "r"; not confirmable from the source.
- Equation (a2) has an unbalanced closing parenthesis in the original; left it as McCarthy typed it.
- The `.if false` block in the source (a commented-out copy of `(" (λ (P) (b (DIAG P))))`); omitted here.
- Spacing in the (a4) derivation chain was originally aligned with PUB's `∂(15)=` column command; aligned by hand here.

#Lisp