Vous avez choisi de partager vos connaissances sur Linux ou l'ethical hacking ? Alors tout commence ici:

1. Créez-vous ou connectez-vous à votre compte GitHub.

2. Faites un fork du repo.

3. Clonez le repository du site:

```bash 
$ git clone https://github.com/thelinuxcamp/thelinuxcamp.github.io.git
```

4. * **Attention, votre article doit suivre la mise en page Markdown**
   * Le nom du fichier dans être écrit de cette manière : AAAA-MM-JJ-Titre-article.md
   * Ajoutez votre article dans le dossier *_posts* et des images (facultatif) dans le dossiers *assets*. 
   * Veillez à votre orthographe.
   * Mettez en tête de fichier les lignes suivantes:

```markdown
---
layout: post
author: votre_pseudo
title: votre_titre
subtitle: # sous-titre si voulu
permalink: # /linux/le-titre-adapté ou /hacking/le-titre-adapté (utilisez des tirets car meilleurs pour le référencement)
# si besoin d'une image en bannière:
image: /assets/MM-JJ-AAAA/image.webp
---
```
5. Créez une Pull Request depuis votre repo forké.

6. L'équipe décidera de la publication de votre article.
