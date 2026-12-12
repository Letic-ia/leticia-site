---
title: Premiers pas & configuration
---

# Premiers pas & configuration

## 1. Créer le compte administrateur

Au tout premier accès, Leticia affiche un écran de **configuration initiale**.
Renseignez un nom d'utilisateur et un mot de passe : ce compte est
l'**administrateur** de l'instance. Il a tous les droits (configuration, gestion
des utilisateurs, contenu).

Tant que ce compte n'existe pas, l'application reste verrouillée.

## 2. Déclarer vos serveurs

Rendez-vous dans **Paramètres → Connexions**. L'écran se lit en deux temps :
en haut vos **serveurs**, en bas les **tâches** et le serveur qui sert chacune.

### Les serveurs

Un serveur, c'est un fournisseur, une adresse et, pour un service cloud, une
clé API. Leticia sait parler à trois familles :

| Fournisseur | Usage |
|---|---|
| **OpenAI** | Cloud, clé API requise |
| **Google Gemini** | Cloud, clé API requise |
| **Personnalisé** | Serveur **local** compatible OpenAI (Ollama, LM Studio, vLLM, Speaches…) |

**Ajouter une connexion** demande un nom, le fournisseur, l'adresse et la clé
éventuelle. Le nom est le vôtre : « Ollama du salon » vaut mieux que
« Personnalisé ». Pour un serveur local, l'adresse est celle de la machine qui
l'héberge, joignable depuis le serveur Leticia (ex. `http://localhost:11434/v1`).

Un serveur n'est saisi **qu'une fois**, même s'il rend plusieurs services. Un
Speaches qui fait la transcription et la voix est une seule connexion, partagée
par les deux tâches : corriger son adresse une fois suffit.

Le bouton **Tester** vérifie la connexion.

:::info[Déjà configuré ?]
Si vous aviez réglé Leticia avec les anciens onglets, vos serveurs sont déjà là,
nommés d'après leur fournisseur. Renommez-les à votre guise : cela ne change
aucun réglage.
:::

### Les tâches

Le tableau du bas donne, pour chaque tâche, le serveur qui la sert, le modèle et
la voix :

| Tâche | Ce qu'elle fait |
|---|---|
| **Dialogue** | Les réponses des personnages (LLM) |
| **Transcription** | La parole du joueur transformée en texte (STT) |
| **Voix** | Les répliques lues à voix haute (TTS) |
| **Voix (anglais)** | Le modèle de voix des salles jouées en anglais |
| **Images** | La génération des portraits de personnages |

Chaque tâche principale a sa ligne de **secours** en retrait juste en dessous :
si le serveur principal ralentit trop ou tombe, Leticia bascule
automatiquement, pour qu'une session ne reste jamais bloquée. Cochez **Secours
actif** et choisissez-lui un serveur.

La **voix anglaise** suit la voix française : même serveur, même voix, seul son
modèle lui appartient (un modèle Piper ne parle qu'une langue). Son serveur est
donc affiché mais verrouillé. Voir
[Langue de la partie](./borne-joueur#langue-de-la-partie).

Le modèle et la voix sont des champs libres, avec les valeurs connues en
suggestion : un serveur local héberge ce que vous y avez installé, pas ce qu'un
catalogue prévoit.

Les choix de cet onglet s'appliquent **immédiatement** : il n'y a rien à
sauvegarder.

:::info[Providers & IA locale]
La liste complète des providers et des applications d'IA locale (LLM, STT, TTS,
images) avec leurs URL de base est détaillée sur la page
[Providers & IA locale](./providers-ia).
:::

## 3. Régler le comportement

**Paramètres → Comportement** règle **comment** l'IA répond, là où Connexions
règle **à qui** on parle. Cinq sections :

- **Génération** : longueur des réponses, réflexion du modèle, streaming, cache
  et historique ;
- **Ton et consignes** : l'instruction ajoutée à chaque prompt, et le mode
  enfant ;
- **Résilience** : délai avant bascule, nombre de tentatives, **message
  d'attente** (« le suspect réfléchit… ») et **réplique de repli** jouée en
  personnage si l'IA reste injoignable, chacun avec sa version anglaise ;
- **Limites par salle** : voir ci-dessous ;
- **Voix et transcription** : langue de transcription, format audio et lecture
  automatique.

### Plafonds de consommation

Avec un fournisseur cloud, chaque question est facturée. Deux plafonds, comptés
**par salle**, évitent une facture surprise :

- **Questions par minute et par salle** (20 par défaut) : coupe une boucle,
  par exemple un bouton de borne resté enfoncé ou un script qui s'emballe ;
- **Tokens par heure et par salle** (désactivé par défaut) : plafonne la
  consommation sur l'heure glissante, question et réponse comprises.

Au-delà d'un plafond, l'IA n'est pas appelée : le personnage répond par la
**réplique de repli**, la question du joueur reste dans le transcript, et un
avertissement apparaît dans le **Journal** (et en notification dans la
console). La valeur `0` désactive un plafond.

Ces plafonds portent sur le LLM seulement : la transcription et la synthèse
vocale ne sont pas plafonnées.

:::tip[Latence]
Un modèle local rapide (ou un petit modèle cloud) améliore nettement le ressenti
de conversation. Les réglages de génération (nombre de tokens, historique) sont
dans **Comportement → Génération**.
:::

## 4. C'est prêt

Les clés API sont **chiffrées** en base. Vous pouvez maintenant créer des
comptes opérateurs ([Comptes & rôles](./comptes)) et lancer une
[première session](./premiere-session).
