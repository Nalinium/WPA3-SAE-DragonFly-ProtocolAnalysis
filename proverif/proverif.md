## Abstractions possibles

1. Abstraction de l'élément de mot de passe (PE)
**But**: lier le PE au mot de passe via une fonction irréversible (fonction à sens unique)

Dans ProVerif toute fonction déclarée avec le mot fun est, par défaut, une fonction que l'attaquant ne peut pas inverser.

Dans la documentation:

```txt
Constructors (function symbols) are used to build terms modeling primitives used by cryptographic
protocols; for example: one-way hash functions, encryptions, and digital signatures. Constructors are
defined by
fun f (t1 , . . . , tn ) : t .
where f is a constructor of arity n, t is its return type, and t1 , . . . , tn are the types of its arguments.
```

On peut donc par exemple modéliser le PE comme ceci:

```pv
type password.
type G. (* Groupe ECC *)

fun derive_PE(password): G. (* Modelisation du PE *)
```

Dans un process on aurait donc

```pv
let PE = derive_PE(pw) in
```

2. Nombres aléatoires privées
```
type exponent.
```

```
new pA: exponent; (* privateA *)
new mA: exponent; (* maskA *)
```

3. Password
```
free pw: password [private]. (* Le mot de passe secret *)
```

4. Abstraction calcul scalaire
Pour $s_A = (p_A + m_A) \pmod q$ : On utilise une fonction plus(exponent, exponent): 
```
fun plus(exponent, exponent): exponent.
```

5. Abstraction calcul element
Pour $E_A = \text{inverse}(m_A \cdot PE)$ : On utilise une fonction inv_mult(exponent, G): G.
```
fun inv_mult(exponent, G): G.
```