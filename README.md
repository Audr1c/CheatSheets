# Fiches résumé

Fiches pratiques imprimables (A4 paysage recto-verso, 3 colonnes par page) en LaTeX :
C, C++, Git, Python (base et avancé), Verilog, SystemVerilog/UVM, VHDL, systèmes temps réel (SysTRe).

## Compiler

Prérequis : XeLaTeX (TeX Live ou MiKTeX), GNU make, polices
[Hurmit Nerd Font](https://www.nerdfonts.com/font-downloads) et
[IBM Plex Sans](https://github.com/IBM/plex) installées.

```sh
make              # aide : liste des commandes et des dossiers
make all          # toutes les fiches
make Git          # les fiches d'un dossier
make liste        # les fiches trouvées
make clean        # fichiers auxiliaires (clean-Git : un seul dossier)
make mrproper     # aussi les PDF
```

Le Makefile fonctionne sous Linux et sous Windows (`sh` ou `cmd.exe`). On peut aussi lancer
`make` dans un dossier de fiche, ou `xelatex <fiche>.tex` depuis ce dossier. Les PDF compilés
localement ne sont pas versionnés : ils se régénèrent avec `make all`.

## PDF publiés (version release)

GitHub Actions ([`.github/workflows/fiches.yml`](.github/workflows/fiches.yml)) compile les fiches :

- à chaque push : vérifie que tout compile, PDF téléchargeables dans l'artefact `fiches-pdf` du run ;
- à chaque tag `v*` : publie la version release, c'est-à-dire une
  [GitHub Release](../../releases/latest) avec les PDF, et le dossier [`pdf/`](pdf/) mis à jour sur `main`.

```sh
git tag v1.0
git push origin v1.0   # puis git pull : le bot ajoute les PDF dans pdf/
```

## Organisation : le style est séparé du contenu

```
librairie/
  fiche.sty            commun à toutes les fiches : polices, tailles, couleurs, barre,
                       encadrés, tableaux mesurés, colonnes nommées, espacements
  theme-<nom>.tex      propre à une fiche : catégories et icônes, couleurs des colonnes,
                       barre d'en-tête, légende, schémas particuliers
<Dossier>/
  <sujet>.tex          le contenu : \usepackage[<nom>]{../librairie/fiche} puis \input{langage}
  langage.tex          mots-clés colorés (\lstdefinelanguage{CODE})
audit/                 audits de lisibilité (SYNTHESE.md, un rapport par fiche)
```

- Changer la police, la barre du haut ou un espacement de **toutes** les fiches :
  `librairie/fiche.sty`.
- Changer l'apparence d'**une** fiche : son `librairie/theme-<nom>.tex`.
- Nouvelle fiche : un dossier `<Dossier>/<sujet>.tex` ; le Makefile la trouve tout seul.

La librairie (version 2.1) met en page proprement par construction (rythme vertical unique, tableaux
mesurés, code qui ne déborde pas, collisions signalées). Après compilation,
`grep "\[fiche\]" <fiche>.log` donne l'espace libre de chaque colonne (négatif = déborde) et
les collisions éventuelles.
