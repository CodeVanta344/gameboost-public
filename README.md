# GameBoost — fichiers publics

Ce dépôt ne contient **aucun code**. Il sert uniquement à publier les fichiers que
l'application GameBoost télécharge, et qui doivent être accessibles sans authentification.

Le code source de GameBoost est privé.

## `revocations.txt` — liste de révocation des licences

Liste des licences retirées : partagées publiquement, revendues, ou remboursées.

Le fichier est **signé en ECDSA P-256** avec la clé privée de l'éditeur. GameBoost vérifie
cette signature avant de tenir compte de la liste — HTTPS seul ne suffirait pas, puisque
n'importe qui peut détourner le DNS de sa propre machine pour servir une liste vide.

```
GBR1.<charge utile base64url>.<signature base64url>
```

La charge utile décodée est un objet JSON :

```json
{ "v": 1, "iss": 1787577083, "ids": [] }
```

| Champ | Rôle |
|---|---|
| `v` | Numéro de version, **strictement croissant** |
| `iss` | Date d'émission, en secondes Unix |
| `ids` | Identifiants de licence révoqués |

### Pourquoi un numéro de version

Sans lui, il suffirait de rejouer une liste **antérieure** — parfaitement signée — où
l'identifiant révoqué n'apparaît pas encore. GameBoost mémorise le plus haut numéro qu'il
ait vu et refuse tout numéro inférieur ou égal, quelle que soit la validité de la signature.

### Ce que la liste ne contient pas

Aucun nom, aucune adresse e-mail, aucune empreinte machine. Uniquement des identifiants de
licence opaques. Ce fichier est public : y écrire les coordonnées de clients reviendrait à
les exposer sans nécessité.

### Ce que GameBoost n'envoie pas

L'application fait un seul `GET` sur ce fichier, **au plus une fois par jour**, et
**uniquement si une licence est installée** — un utilisateur en période d'essai n'émet
aucune requête. L'adresse est constante : elle ne transporte ni identifiant de licence ni
empreinte machine, ce qui est vérifiable à l'œil.

Si ce dépôt est injoignable, GameBoost continue de fonctionner normalement avec la dernière
liste connue. Une licence valide le reste : personne ne doit perdre son logiciel parce qu'il
est hors ligne.

### Ce que la révocation n'arrête pas

Le cache est un fichier local. Quelqu'un de déterminé peut le supprimer, couper le réseau,
ou modifier le binaire — GameBoost n'est pas obfusqué et ne prétend pas l'être. La
révocation élève le coût du partage ; elle ne le rend pas impossible.
