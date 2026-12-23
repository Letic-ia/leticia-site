---
title: Licence & données envoyées
---

# Licence & données envoyées

Leticia tourne chez vous, sur votre machine. Cette page dit exactement ce qui
en sort, pourquoi, et comment l'arrêter.

## Votre clé de licence

Elle est **vérifiée hors ligne**. La date d'expiration et le nombre de salles
autorisées voyagent à l'intérieur de la clé, signée par l'éditeur : Leticia n'a
besoin de personne pour savoir si votre licence est valable. Une salle sans
internet fonctionne normalement.

Depuis la version 0.43, une clé porte aussi une **date d'entrée en vigueur**.
Si Leticia affiche « licence valable à partir du... » alors que la date est
passée, c'est l'horloge de la machine qui est fausse, pas la licence.

## Le contact quotidien avec l'éditeur

Une fois par jour, en tâche de fond, Leticia s'annonce à l'éditeur. C'est ce
qui lui permet de savoir quelles versions tournent, de vous prévenir avant une
échéance et de vous aider quand vous appelez.

### Ce qui part

| Donnée | Pourquoi |
|---|---|
| Un numéro d'installation tiré au sort | Distinguer deux postes d'un même client. Il ne désigne ni la machine, ni une personne |
| L'empreinte de votre clé, et son identifiant | Savoir de quelle licence il s'agit |
| Votre nom de client, l'état et l'échéance de la licence | Vous prévenir avant qu'elle expire |
| Le nombre de salles, la version, le système | Savoir ce qui tourne, pour le support |
| Le nombre de parties jouées par jour | Comprendre l'usage réel du produit |

En retour, l'éditeur peut joindre la **liste des licences retirées** (voir plus
bas). C'est la seule chose qui redescend.

### Ce qui ne part jamais

- **Votre clé de licence elle-même.** Seule son empreinte est envoyée : une
  empreinte ne permet pas de reconstituer la clé, donc personne ne peut s'en
  servir à votre place.
- **Rien du contenu de vos parties** : ni titre de scénario, ni personnage, ni
  résumé, ni la moindre réplique, ni aucune donnée de joueur.
- **Ni l'adresse MAC, ni l'adresse IP de votre machine.** Le serveur en déduit
  seulement un réseau tronqué, de quoi distinguer deux sites, pas un abonné.

Du nombre de parties par jour, pas une partie en détail. Les trente derniers
jours sont renvoyés à chaque fois, pour qu'une coupure de réseau d'une semaine
ne laisse pas de trou.

## Si votre licence est révoquée

L'éditeur peut retirer une licence, par exemple après un impayé ou si une clé
a été diffusée. Leticia l'apprend au contact quotidien et l'indique sur la
page **Administration**, avec la date et le motif quand il y en a un.

Deux choses méritent d'être dites, parce qu'elles vous protègent :

- **La décision est signée par l'éditeur**, et votre installation la vérifie
  elle-même, hors ligne, avec la même clé qui valide votre licence. Un serveur
  piraté ne peut donc pas couper votre salle : il ne sait pas fabriquer une
  révocation.
- **Rien ne s'arrête en pleine partie.** La licence est contrôlée au démarrage
  d'une partie, jamais pendant.

Si une révocation vous paraît injustifiée, appelez l'éditeur : elle se lève du
même geste qu'elle a été posée.

## Si le contact ne passe plus

**Rien ne se bloque, jamais.** Un serveur injoignable, une box coupée, un
pare-feu fermé : vos parties démarrent comme d'habitude. Seule la vérification
hors ligne de la clé décide de ce que Leticia autorise.

Au bout de trente jours sans contact, la page **Administration** affiche un
avertissement. Il ne vous empêche de rien : il signale qu'il y a sans doute un
problème de réseau sur cette machine, et que l'éditeur ne peut plus vous
prévenir de grand-chose.

La page affiche aussi la date du dernier contact et le numéro de cette
installation, que le support vous demandera quand deux de vos salles appellent
le même jour.

## Si votre salle est volontairement coupée d'internet

C'est un cas prévu. Lancez Leticia avec la variable d'environnement
`LETICIA_PRESENCE=false` : le contact quotidien n'a plus lieu, et
l'avertissement des trente jours ne s'affiche pas. Votre licence continue de
fonctionner normalement, puisqu'elle n'a jamais eu besoin du réseau.

:::info[Une question sur ces données]
Écrivez à l'éditeur. Une demande d'accès ou de suppression portant sur les
données ci-dessus est traitée comme n'importe quelle demande de ce type.
:::
