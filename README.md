# Analyse formelle du protocole WPA3-SAE / Dragonfly

Analyse formelle et modélisation du protocole cryptographique **WPA3-SAE / Dragonfly** (RFC 7664) à l'aide de l'outil **ProVerif**.

Ce projet s'inscrit dans le cours "Sécurité des protocoles" proposé par M. Lucca Hirshi à la Faculté des Sciences et Techniques de l'Université de Lorraine.

## Protocole étudié

**WPA3-SAE / Dragonfly** est un protocole d'échange de clés utilisé dans le WiFi WPA3. Il repose sur un échange Diffie-Hellman sur courbes elliptiques (ECC) et permet une authentification mutuelle par mot de passe, résistante aux attaques par dictionnaire hors-ligne.

## Structure du projet

```
.
├── README.md
├── specification.md          # Spécification du protocole (RFC 7664)
├── rapport/
│   └── Rapport_Secu_Protocole.pdf
├── proverif/
│   ├── dragonfly_v1.pv       # Version 1 : échange DH simplifié
│   ├── dragonfly_v2.pv       # Version 2 : ajout du Confirm Exchange
│   ├── dragonfly_v3.pv       # Version 3 : scalaire, élément et masque complets
│   ├── proverif.md           # Notes sur les abstractions ProVerif
│   ├── examples/             # Exemples ProVerif de référence
│   └── html/                 # Sorties HTML générées par ProVerif (v1, v2, v3)
├── mermaid/
│   ├── propriete_securite.md # Liste des propriétés de sécurité vérifiées
│   ├── code/                 # Code source des diagrammes Mermaid
│   └── images/               # Diagrammes d'attaques générés
├── scheme/
│   ├── Alice_Bob_spec.drawio # Spécification Alice-Bob
│   └── attaques/             # Schémas des traces d'attaque
└── img/                      # Images utilisées dans la documentation
```

## Utilisation de ProVerif

Pour exécuter les scripts ProVerif (nécessite [ProVerif](https://proverif.inria.fr/) installé) :

```bash
proverif proverif/dragonfly_v1.pv
proverif proverif/dragonfly_v2.pv
proverif proverif/dragonfly_v3.pv
```

Les résultats HTML sont disponibles dans `proverif/html/`.

## Plan du projet

### 1. Analyse du protocole
- Spécification via la notation Alice-Bob et MSC (Message Sequence Chart)
- Description du modèle de menace : attaquants, capacités, parties compromises, quels canaux sont sécurisés, authentifiés ou publics
- Liste des propriétés de sécurité à vérifier (forward secrecy, résistance aux rejeux, etc.)

### 2. Modélisation et vérification dans ProVerif
- Développement progressif du modèle (v1 → v2 → v3)
- Transcription des propriétés de sécurité en requêtes ProVerif
- Analyse des résultats

Les choix d'abstraction sont documentés dans [`proverif/proverif.md`](proverif/proverif.md) et dans les commentaires des fichiers `.pv`.

### Rapport
Le rapport complet du projet est disponible dans [`rapport/Rapport_Secu_Protocole.pdf`](rapport/Rapport_Secu_Protocole.pdf).

## Équipe

- Oscar PLESSIS — oscar.plessis4@etu.univ-lorraine.fr
- Chakib SALMI — chakib.salmi8@etu.univ-lorraine.fr
- Kaya Rhabby Pascia Hershe — pascia-hershe.kaya-rhabby4@etu.univ-lorraine.fr
- Julien STAN — julien.stan7@etu.univ-lorraine.fr
- Nathanaël LEMAIRE — nathanael.lemaire4@etu.univ-lorraine.fr

## Références

- RFC 7664 — Dragonfly Key Exchange : https://www.rfc-editor.org/rfc/rfc7664
- ProVerif : https://proverif.inria.fr/
