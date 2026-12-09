# Portfolio de Julian Pasteur

Mon portfolio de développeur, conçu et développé from scratch, sur le thème d'un **match de football** : chaque projet est une passe, le dernier inscrit un but.

**Voir le site : [jpstr1.github.io/portfolio](https://jpstr1.github.io/portfolio/)**

![Page d'accueil du portfolio](docs/apercu.png)

## Contenu

| Section | Ce qu'on y trouve |
| --- | --- |
| À propos | Présentation, formation, langues |
| Projets | 6 projets sur un terrain animé, dans l'ordre chronologique, avec captures et stack |
| Expérience | Stage de 2e année et alternance chez Kuba (AWS, .NET, Angular) |
| Compétences | Carte joueur : langages, frameworks, outils, savoir-être |
| Formation | Parcours, du premier programme Scratch au BUT Informatique |
| Veille | Nouveaux modèles d'IA et composants PC, avec sources |
| CV | Téléchargement du CV en PDF |
| Contact | Formulaire, mail et lien GitHub |

## Stack

- **HTML, CSS et JavaScript natifs**, sans framework ni étape de build : une seule page `index.html`.
- **Responsive** (ordinateur, tablette, mobile) et respect de `prefers-reduced-motion` pour les animations.
- Polices Google Fonts (Big Shoulders Display, Barlow).
- Formulaire de contact via **Web3Forms**.
- Hébergement **GitHub Pages**.

## Arborescence

```
index.html          la page complète (structure, style, scripts)
public/
  moi/              photos (portrait, carte joueur)
  kuba/             logo de l'entreprise
  cv/               CV en PDF et son aperçu
  projets/          un dossier par projet, numéroté comme sur le terrain
  favicon.svg
```

Le détail du rangement des images est dans [`public/LISEZMOI.md`](public/LISEZMOI.md).

## Lancer en local

Aucune installation nécessaire : ouvrir `index.html` dans un navigateur, ou servir le dossier :

```bash
git clone https://github.com/Jpstr1/portfolio.git
cd portfolio
python -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Auteur

**Julian Pasteur**, étudiant en BUT Informatique (parcours back-end) à l'IUT Nord Franche-Comté, alternant développeur full-stack chez Kuba.
