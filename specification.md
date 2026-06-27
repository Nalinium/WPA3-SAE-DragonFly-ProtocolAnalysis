# Spécification du protocole cryptographique

Notre équipe a choisi d'analyser le protocole WPA3-SAE / Dragonfly (RFC 7664), un protocole d'échange de clés utilisé dans le WiFi WPA3.

## Contexte
WPA3 est arrivé pour améliorer WPA2, qui a de nombreuses failles comme les attaques par dictionnaires hors-ligne. WPA3 améliore également le forward secrecy qui par définition est une propriété de sécurité qui garantit qu'une clé compromise à un moment donné ne compromet pas les communications passées.

WPA3 supporte SAE (Simultaneous Authentication of Equals) handshake.

## Résumé de WPA3 et introduction à SAE / Dragonfly
### Courbes elliptiques
WPA3-SAE utilise des courbes elliptiques pour l'échange de clés (ECC: Elliptic Curve Cryptography).

Une courbe elliptique est un ensemble de points vérifiant une équation de la forme y^2 = x^3 + ax + b.

Ces courbes sont par exemple utilisées dans le protocole Diffie-Hellman pour l'échange de clés.

Elles permettent d'obtenir de meilleures fonctions à sens unique (dites à trappe). 

Un exemple via GeoGebra avec a=-1 et b=1:
![courbe elliptique](img/elliptic_curve.png)

Cette courbe est symétrique par rapport à l'axe des abscisses. Chaque ligne non verticale passant à travers la courbe accepte au plus 3 points d'intersection.

### SAE Complete Handshake

![SAE scheme](/img/dragonfly_scheme.png)

Les étapes du handshake sont les suivantes :
1. Le point d'accès broadcast un message de "beacon" pour indiquer sa présence (il peut évidemment cacher le SSID). Le client envoie une requête de connexion au point d'accès.
2. Le client compatible WPA3 peut voir le "beacon" et les informations "RSNE" (Robust Security Network Element) qu'il contient. Il sélectionne ensuite un chiffrement parmi les options disponibles et lance le handshake SAE.
3. À noter que l'échange SAE peut se passer simultanément (on peut par exemple modéliser cela via des flèches en croix). Le point d'accès ou le client peut initier le handshake. En pratique, c'est souvent le client qui l'initie.
4. L'handshake SAE démarre lorsque le client décide de se connecter au SSID après avoir sélectionné le chiffrement.
5. L'handshake SAE repose sur 10 principes :
- Chaque courbe elliptique est définie par l'équation y^2 = x^3 + ax + b mod p, où p est un nombre premier et a, b dépendent de la courbe choisie.
- Pour les groupes de courbes elliptiques modulo un nombre premier (ECP), nous utiliserons **G** pour déterminer celui-ci. "**q**" désigne l'ordre de G.
- Lorsque SAE est en cours, le password lisible par le client est converti en un élément de groupe (G). L'élément password résultant est désigné par **P**.
- Nombre aléatoire : **ri** appartient à [2,q]
- Masque aléatoire : **mi** appartient à [2,q]
- La somme des points **e** et **f = Ei = mi** appartient à [2,q]
- **K** est le point secret partagé (sur la courbe elliptique)
- **k** est la coordonnée x (sur la courbe elliptique) de K
- **tr** est le résumé du handshake
- **ci** est calculé via le HMAC de tr et en utilisant k.
6. L'échange SAE se déroule en 2 phases :
- La phase de commit : dans cette phase on obtient les éléments aléatoires (ri, mi) et Ei est calculé. Chaque partie vérifie ensuite si les éléments reçus sont valides (appartiennent à [2,q]) et si Ei est un point valide sur la courbe. La propriété de forward secrecy est assurée par la difficulté de dériver mi étant donné P et Ei.
- La phase de confirmation : après vérification des éléments le point secret partagé K est calculé. Enfin, ci est calculé. Si celui-ci correspond à celui reçu, alors le handshake est considéré comme réussi. Finalement, k devient PMK (Pairwise Master Key) et est utilisé pour dériver les clés de session.
7. La négociation normale et le handshake à 4 étapes suivent, à partir desquelles PTK (Pairwise Transient Key) et GTK (Group Temporal Key) sont générés.

### Dérivation du password
Les étapes suivantes permettent de comprendre comment un device peut placer le password comme un élément de la courbe elliptique :
1. Le password est converti en un point de la courbe via un algorithme *hash-to-curve*.
2. SAE hache le password et la MAC address du client et du point d'accès pour obtenir la coordonnée x de la courbe elliptique.
3. Ensuite, on recherche la coordonnée y correspondante en utilisant l'équation de la courbe elliptique.
4. Si la solution existe alors (x,y) devient P (Password Element).
5. Si aucune solution n'existe, on ajoute 1 au compteur et d'autres essais sont faits.
6. Pour mitiger les attaques par timing, l'algorithme est exécuté k fois. Les itérations supplémentaires sont calculées sur la base des générations de mots de passe aléatoires plutôt que sur celle du mot de passe d'origine. (le temps pour dériver P est donc indépendant du mot de passe d'origine)

### Mode de transition
WPA3 utilise MFP (Management Frame Protection – 802.11w) qui est obligatoire pour les deux parties. Il permet de prévenir les attaques de type "deauth" (lorsqu'un attaquant tente de déconnecter des clients pour récupérer des informations ou leur empêcher d'accéder au réseau). 

WPA3 est compatible avec les clients WPA2 et permet de mieux sécuriser les WLAN.

Néanmoins une vulnérabilité existe : Dragonblood vulnerability.

Cette introduction au WPA3 et au handshake est utile afin de comprendre les spécifications du RFC 7664 et les propriétés de sécurité que nous allons vérifier dans ProVerif.

## RFC 7664

Dragonfly Key Exchange

Échange de clé utilisant le logarithme discret, authentification via un mot de passe. Résistant aux attaques actives, passives et par dictionnaire hors-ligne.

Chaque partie dérive une clé éphémère pendant l'échange avec le respect d'un domaine de paramètres. Un groupe peut être basé sur ECC (vu précédemment) ou sur des FFC (Finite Field Cryptography).

3 opérations sont définies :
- *scalar operation* : prend un scalaire et un élément de groupe pour produire un autre élément (**Z = scalar-op(x, Y)**)
- *element operation* : prend deux éléments de groupe pour en produire un troisième (**Z = element-op(X, Y)**)
- "inverse operation" : prend un élément du groupe et renvoie son inverse, de sorte que l'opération de groupe appliquée aux deux donne l'élément neutre (**Y = inverse(X)**)

### Notation
On rappelle les notations suivantes :
- Pour les groupes de courbes elliptiques modulo un nombre premier (ECP), nous utiliserons **G** pour déterminer celui-ci. "**q**" désigne l'ordre de G.
- Lorsque SAE est en cours, le password lisible par le client est converti en un élément de groupe (G). L'élément password résultant est désigné par **P**.
- Nombre aléatoire : **ri** appartient à [2,q]
- Masque aléatoire : **mi** appartient à [2,q]
- La somme des points **e** et **f = Ei = mi** appartient à [2,q]
- **K** est le point secret partagé (sur la courbe elliptique)
- **k** est la coordonnée x (sur la courbe elliptique) de K
- **tr** est le résumé du handshake
- **ci** est calculé via le HMAC de tr et en utilisant k.
- **p** est un nombre premier, **GF(p)** est l'ensemble des entiers modulo p.

#### ECC
Un point (x,y) dans GF(p) x GF(p) est sur la courbe elliptique si (y² - x³ - ax - b) mod p = 0.

Une paire (x,y) est un élément ECC valide si :
1. x et y sont compris entre [0,p]
2. x et y sont des points valides sur la courbe elliptique

- Le point Y est multiplié x fois pour produire d'autres points Z :

Z = scalar-op(x,Y) = x*Y

- Addition de deux points sur la courbe pour produire un autre point Z :

Z = element-op(X,Y) = X + Y

- La fonction inverse est définie telle que la somme d'un élément et de son inverse fasse 0 :

R + inverse(R) = "0"

- scalar-op(x, Y) peut être vue comme x itérations de element-op() :

scalar-op(x, Y) = x*Y = Y + (x-1)*Y d'où

```maths
pour x>1: scalar-op(x, Y) = element-op(Y, scalar-op(x-1, Y))
```

Note : Il existe un autre paramètre associé aux courbes elliptiques, appelé cofacteur 
*h*. Dans le cadre de l'authentification Dragonfly, les groupes de courbes elliptiques utilisés doivent avoir un cofacteur égal à 1.

#### FFC
Les groupes Finite Field Cryptography sont utilisés dans DragonFly.

En sachant un nombre premier p, le groupe FFC est un sous-groupe de GF(p)* (groupe multiplicatif des éléments non nuls dans GF(p))

- Un élément **G** dans GF(p)* va servir de générateur pour le groupe FFC. G est choisi de telle sorte que son ordre soit un diviseur premier suffisamment grand de ((p-1)/2)

- Un nombre premier **q** qui est l'ordre multiplicatif de G et donc la taille du sous-groupe GF(p)*

Un nombre est un élément valide dans un groupe FFC si :
1. 1 < element < p-1
2. si q = 1

- Z = scalar-op(x, Y) = Y^x mod p

- Z = element-op(X, Y) = (X*Y) mod p

L'inverse est défini comme : le produit d'un élément et de son inverse modulo p est égal à 1.

- (R * inverse(R)) mod p = 1

### The Dragonfly Key Exchange

Deux parties : Alice et Bob

Les deux parties ont un password partagé, et chacun accepte de choisir entre ECC et FFC comme set de paramètres. 

Dans l'échange, Alice et Bob partagent la même vue du password. (ex : Alice a le password et Bob a un vérificateur non inversible).

Dragonfly s'utilise en client-server ou peer-to-peer.

Comme vu précédemment, l'échange Dragonfly se compose de 2 parties : "Commit Exchange" (commit a single guess of the password) & "Confirm Exchange" (confirm the knowledge of the password).

Dragonfly utilise une fonction aléatoire **H()**, une *mapping function* **F()** (conversion d'un élément du groupe en un entier afin de pouvoir l'utiliser comme clé), une *key derivation function* **KDF()**

#### Hypothèses

Pour éviter les attaques, quelques hypothèses sont posées :

1. H associe une chaîne binaire de longueur arbitraire sur une chaîne binaire de longueur fixe de x bits.
```
H: {0,1}^* --> {0,1}^x
```

2. F est une fonction qui prend un élément dans un groupe et retourne un entier. Pour ECC, elle retourne la coordonnée x de l'élément. Pour FFC, tous les éléments sont déjà des entiers, sauf le nombre premier.
```
 ECC: x = F(P), where P=(x,y)
 FFC: x = F(x)
```

3. KDF prend une clé k, un label à associer à la clé et une indication de l'output désirée **n**.
```
stretch = KDF-n(k, label)
```
tel que len(stretch) = n

4. Le problème de logarithme discret est difficile

5. Il existe des passwords faibles. L'attaquant peut avoir accès à ceux-ci.

6. Les nombres aléatoires sont de qualité.

#### Dérivation du Password Element (PE)

On note **PE** le Password Element. Du point de vue de l'attaquant, PE est un élément aléatoire. C'est la représentation cryptographique du password dans le groupe choisi (ECC ou FFC).

Le protocole ne manipule que le PE (pas le password directement).

On stocke les passwords hachés et salés. 

*Note : dû à la nature symétrique de Dragonfly, saler les passwords ne prévient pas de l'attaque par usurpation d'identité.*

Le processus déterministe pour choisir le PE commence par choisir une *secret seed* et réaliser une technique *hunting-and-pecking* selon le groupe choisi.

Le paramètre **k** est utilisé pour assurer que k itérations sont toujours réalisées. Il doit être suffisamment grand pour que la probabilité de trouver le PE soit plus grande que k itérations.

1. Un compteur de 8 bits est mis à 1 et la *secret base* est calculée en utilisant **H**, l'identité des deux participants, le password et le compteur. Les identités sont passées dans les fonctions max() et min() pour avoir un ordre déterministe des entrées de la fonction H(), tout en permettant un échange dans lequel Alice et Bob peuvent se considérer comme "initiateur" de l'échange.

```
base = H(max(Alice,Bob) | min(Alice,Bob) | password | counter)
```

2. La valeur base est ensuite étendue puis on utilise KDF afin de produire un flot de bits de longueur len(p). Cette valeur est réduite mod(p−1) et décalée de 1 pour obtenir une seed comprise dans l'intervalle [1,p-1]

```
n = len(p) + 64

temp = KDF-n(base, "Dragonfly Hunting and Pecking")

seed = (temp mod (p - 1)) + 1
```

Cette seed est ensuite utilisée comme entrée de l'algorithme hunting-and-pecking.

Note : des nonces aléatoires doivent être intégrés au calcul de base, si le protocole le permet, afin de garantir que chaque exécution du protocole produise un PE différent, renforçant ainsi la résistance aux attaques par rejeu et par corrélation.

### Algorithme Hunting and Pecking
#### ECC Groups

Boucle jusqu'à trouver un point valide sur la courbe elliptique. La seed est utilisée comme coordonnée x. On regarde si le résultat de l'équation est un résidu quadratique modulo p.

##### Résidu Quadratique
Vérifier que la solution obtenue est bien un carré qui modulo p donne le résultat attendu.

Si c'est bien un résidu quadratique modulo p alors x = seed et la base est stockée. À la fin, x est utilisé avec l'équation de la courbe pour résoudre y. Une ambiguïté existe si deux valeurs de y sont valides : on utilise le low-order bit de la base pour déterminer le bon y. La paire (x,y) devient le PE.

Algorithme cf RFC.

Vérifier que la valeur est un résidu quadratique mod p peut faire fuiter des informations par rapport à la valeur (via des attaques par canal auxiliaire).
Il est donc recommandé d'utiliser un nombre aléatoire entre [1, p-1] afin d'aveugler la valeur tout en gardant sa résiduosité quadratique. 

Dans le cadre de ce projet, nous faisons le choix de ne pas appliquer ce mécanisme d'aveuglement, afin de simplifier le modèle formel sous ProVerif.

#### FFC Groups

Nous faisons également le choix d'utiliser uniquement ECC pour modéliser le protocole. Cette partie peut donc être passée.

Surtout que vu précédemment, WPA3 utilise uniquement ECC dans la vraie vie.

### The Commit Exchange

Chaque partie propose une unique supposition du password puis génère un scalaire et un élément du sous-groupe et les échange. Il récupère ce scalaire et cet élément pour générer un secret partagé et commun.

- Dans un premier temps, chaque partie génère deux nombres aléatoires (private & mask). Ces paramètres doivent être compris dans ]1,q[, q étant l'ordre du domain parameter set (dans notre cas ECC).

Les deux secrets et le PE sont ensuite utilisés pour construire le scalaire et l'élément :

```
scalar = (private + mask) modulo q
Element = inverse(scalar-op(mask, PE))
```

Si le scalaire est < 2 alors le nombre *private* et *mask* doivent être supprimés et regénérés. Une fois le scalaire et l'élément valides, le masque n'est plus nécessaire et doit être détruit de manière irréversible.

#### Chaque partie compare leurs scalaire / élément

- S'ils ont exactement les mêmes alors c'est le signe d'une attaque par réflexion et l'échange doit être stoppé.
- Si les nombres diffèrent alors on suppose qu'ils sont valides.

Le scalaire obtenu est noté **peer-scalar** et doit être compris entre ]1,q[.

L'élément obtenu est noté **Peer-Element** et (dans le cas de ECC) doit être une paire (x,y) valide.

- Si une des deux valeurs n'est pas valide, l'échange s'arrête et l'authentification échoue.
- Si tout est ok alors ils utilisent le PE afin de dériver un secret partagé **ss** où
```
ss = F(scalar-op(private,
 element-op(peer-Element,
 scalar-op(peer-scalar, PE))))
```

Pour renforcer le protocole, le secret partagé est séparé en deux subkeys. Une clé de confirmation **kck** et un master key **mk**. Chaque subkeys devrait être de taille len(p), p étant le nombre premier utilisé dans le groupe.

On a donc :
```
kck | mk = KDF-n(ss, "Dragonfly Key Derivation")

où n = len(p)*2
```

**Nous pourrons discuter de la faisabilité de ce principe dans ProVerif et si oui ou non nous faisons l'abstraction de celui-ci pour simplifier le modèle.**

### The Confirm Exchange

Dans le Confirm Exchange, chaque partie souhaite confirmer qu'ils ont dérivé le même secret et donc qu'ils ont le même password.

Dans le Commit Exchange l'ordre est le suivant : les données échangées sortent de la fonction random **H()**, les scalaires arrivent avant les éléments et la valeur de l'envoyeur **sender** arrive avant la valeur du receveur. Donc on peut avoir ceci :
```
confirm = H(kck | scalar | peer-scalar |
 Element | Peer-Element | <sender-id>)

 où <sender-id> est l'identité de l'envoyeur du message confirmé.
 ```
Finalement, les deux parties échangent leurs confirmations et en comparant vérifient si elle est correcte.

- Si les deux sont correctes alors l'authentification réussit et **mk** peut être utilisé comme secret key pouvant être utilisé dans d'autres protocoles (IPsec, ...)

- Sinon, elle échoue et tous les états éphémères créés par Dragonfly doivent être détruits.


### Considérations de sécurité
Il faut choisir un mot de passe assez grand pour éviter les attaques par bruteforce.

Il est possible de mettre en place des contre-mesures comme refuser à partir d'un certain nombre de tentatives ou temps.

Il est recommandé d'avoir un k avec une valeur > 40.

## Références
RFC 7664 :
- https://www.rfc-editor.org/rfc/rfc7664

Sites webs annexes :
- https://balramdot11b.com/2020/05/17/wpa3-and-dragonfly-sae/
- https://sarwiki.informatik.hu-berlin.de/WPA3_Dragonfly_Handshake
