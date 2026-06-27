# Listing des propriétés de sécurité que le protocole doit garantir

## Propriétés testées et validées via ProVerif à ce jour :
### 1. Authentification mutuelle injective
- On souhaite que les deux parties puissent s'assurer qu'elles ont bien dérivé le même password durant la même session, et qu'aucun attaquant n'a réussi 

### 2. Secrecy de ss
- ss doit être secret et l'attaquant ne doit avoir aucun moyen de le récupérer

## Autres propriétés à garantir

### 3. Résistance aux attaques par dictionnaire hors ligne
### 4. Forward secrecy
- Un attaquant qui compromet un password ne doit pas pouvoir retrouver les anciennes clés de sessions

### 5. Non réversibilité du PE
- PE ne doit pas être reversible

### 6. Protection contre les attaques par rejeu
- S'assurer que les nombres aléatoires changent à chaque session
