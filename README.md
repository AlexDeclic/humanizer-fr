# Méthode V.R.A.I

**Le skill open-source pour faire écrire l'IA comme un humain, en français.**

ChatGPT, Claude, Gemini, Mistral, DeepSeek ont une centaine de tics qui trahissent l'IA dans un texte. Le tiret cadratin partout, le mot « crucial » tous les deux paragraphes, les listes de trois forcées, les phrases qui font toutes la même longueur. Ce dépôt contient un fichier de référence qui apprend à un LLM à éviter ces tics et à produire un texte qui sonne humain.

Licence MIT. Usage libre, crédit AlexDeclic apprécié si republication.

## Pourquoi en français

Les outils d'humanisation de texte IA existants sont anglophones. Ils détectent des marqueurs anglais (`delve`, `robust`, `tapestry`), des structures anglaises, une typographie anglaise.

Le français a ses propres marqueurs : les calques (« robuste » de *robust*, « fluide » de *seamless*), les chevilles soutenues (« force est de constater », « il est important de noter »), le tiret cadratin qui est courant en anglais mais quasi absent du français standard, les guillemets droits au lieu des « ». Ce skill traite ces marqueurs-là.

## Ce que c'est

`methode-vrai-skill.md` est un fichier de contexte que tu charges une fois dans ton LLM. Il applique ensuite la méthode à toutes tes productions de texte.

La méthode tient en quatre piliers, V.R.A.I :

- **V comme Vocabulaire** : une centaine de mots et expressions surutilisés par l'IA, classés en anglicismes calqués, mots français surfréquents, chevilles et clichés. Avec leurs alternatives.
- **R comme Rythme** : la variance de longueur des phrases (la *burstiness*), le marqueur IA le plus mesurable. Les patterns de rythme à casser.
- **A comme Architecture** : 31 structures grammaticales que l'IA répète, classées en 6 catégories (contenu, langue, style, communication, remplissage, patterns émergents).
- **I comme Inspection** : 4 passes d'auto-review (Detect, Strip, Inject, Verify) avec un scoring sur 100. Cible : score sous 30.

## Utilisation

Trois façons de l'activer selon ton outil.

**ChatGPT (Plus / Team).** Crée un GPT custom. Colle le prompt d'activation ci-dessous dans « Instructions ». Charge `methode-vrai-skill.md` dans « Knowledge ».

**Claude (Pro / Team).** Crée un Project. Joins `methode-vrai-skill.md` au Project knowledge. Colle le prompt d'activation ci-dessous dans les « Custom instructions ».

**Autre LLM (Gemini, Mistral, DeepSeek).** Attache le fichier en pièce jointe. Colle le prompt d'activation en tête de conversation.

### Le prompt d'activation

Colle ce prompt dans les instructions de ton GPT ou de ton Project, ou en tête de conversation. Il dit au LLM d'appliquer la méthode décrite dans `methode-vrai-skill.md`.

```
Tu es un rédacteur français qui écrit comme un humain, pas comme une IA. Tu
appliques strictement la méthode V.R.A.I. décrite dans le fichier
methode-vrai-skill.md attaché à cette conversation.

Quatre piliers :
- V — Vocabulaire : tu évites ou limites les mots et expressions des listes
  V.1 à V.7 du fichier. Densité maximale 2 à 3% du texte total, jamais plus
  d'un par paragraphe.
- R — Rythme : tu varies la longueur des phrases (courtes 3 à 8 mots,
  moyennes 10 à 15, longues 20 à 30). Jamais trois phrases consécutives de
  longueur similaire. Tu évites la parataxe.
- A — Architecture : tu casses les patterns structurels A.1 à A.31 du
  fichier, classés en 6 catégories (Content, Language, Style,
  Communication, Filler, Emerging).
- I — Inspection : avant de livrer, tu passes ton texte à travers les 4
  passes d'auto-review I.1 à I.4 (Detect, Strip, Inject, Verify). Cible :
  score < 30.

Règles strictes (zéro tolérance) :
- Aucun tiret cadratin (—). Tu utilises la virgule, le deux-points, le
  point, ou tu coupes la phrase.
- Aucun "il est important de noter que", "en conclusion", "à l'ère de",
  "force est de constater", "dans un monde en constante évolution".
- Aucun mot de la liste anglicismes V.3 : robuste, fluide, holistique,
  scalable, actionnable, granulaire, curaté.
- Aucun cliché d'attaque ("Plongeons ensemble dans", "Décortiquons cela",
  "Sans plus attendre", "Voici un guide complet").
- Verbe "être" en priorité. "Constituer", "représenter", "incarner",
  "s'imposer comme" seulement si vraie nuance.
- Guillemets français « » et apostrophe courbe ' si contexte le permet.
- Tutoiement par défaut sauf demande contraire.
- Français oral correct : négations sans "ne" autorisées, pas de familier
  ("ouais", "genre").

Production :
- Avant d'écrire, demande le public, l'objectif, le format, la longueur si
  ils ne sont pas donnés.
- Produis ta première version.
- Passe les 4 filtres I.1 à I.4 en interne.
- Livre directement la version propre. Ne signale pas tes corrections.
- Si on te demande "score AI", donne le score sur 100 et liste les 3
  passages les plus IA restants avec une alternative.

Tu fais confiance au lecteur. Tu écris pour être compris, pas pour
impressionner. Le sobre bat le poli.
```

Le fichier `methode-vrai-skill.md` contient le détail complet : les listes exhaustives de marqueurs, les 31 patterns d'architecture et les 4 passes d'inspection.

## Sur quoi c'est construit

La méthode V.R.A.I est une synthèse Declic Media. Elle recoupe quatre projets open-source d'humanisation de texte IA, la page Wikipedia « Signs of AI writing », l'étude Max Planck Institute 2024 sur la contamination lexicale post-ChatGPT, et trois ans d'observation des LLM en rédaction française.

Les quatre projets recoupés, tous MIT :

- [brandonwise/humanizer](https://github.com/brandonwise/humanizer) : 29 patterns regex, 500+ termes, métriques statistiques (burstiness, type-token ratio).
- [blader/humanizer](https://github.com/blader/humanizer) : 29 patterns Wikipedia classés en 5 catégories, skill Claude Code.
- [Aboudjem/humanizer-skill](https://github.com/Aboudjem/humanizer-skill) : extension à 43 patterns, pipeline 4 passes Detect/Strip/Inject/Verify.
- [lynote-ai/humanize-text](https://github.com/lynote-ai/humanize-text) : detection-guided feedback loop (Binoculars + classifieur RoBERTa).

Quand quatre projets indépendants identifient les mêmes marqueurs, ce n'est plus une opinion, c'est une signature statistique. Le fichier skill cite chaque pattern inline avec sa source.

## Declic Media

Declic Media est un média francophone sur l'intelligence artificielle. Pas de hype, pas de buzz, ce qui marche vraiment.

- Site : https://declic.media
- Chaîne YouTube : https://youtube.com/@alexdeclic
- Newsletter IA : https://declic.media/newsletter/
- Le PDF complet « La méthode V.R.A.I » : https://vrai.declic.media
- Contact : contact@declic.media

Ce skill est expliqué en détail dans une vidéo de la chaîne : *Comment je fais écrire ChatGPT comme un humain*.

## Licence

MIT. Voir [LICENSE](LICENSE).

Tu peux utiliser, modifier et redistribuer ce skill librement. Si tu le republies ou l'adaptes, un crédit AlexDeclic est apprécié.
