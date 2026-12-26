<div align="center">

<img src="assets/mascotte.webp" alt="Mascotte Jäätelö — pingouin aux lunettes roses et à l'écharpe rose qui glisse" width="520">

# Jäätelö

### *Se prononce « ya-té-leu » — glace, en finnois*

**Des glaces artisanales faites maison à Dijon, sans arôme artificiel, sans colorant, sans conservateur.**
Juste le goût des ingrédients.

[![Site en ligne](https://img.shields.io/badge/Site_en_ligne-drkumassan.github.io%2FJaatelo-4A2E2A?style=for-the-badge)](https://drkumassan.github.io/Jaatelo/)
[![GitHub Pages](https://img.shields.io/badge/Hébergé_sur-GitHub_Pages-A4DBF8?style=for-the-badge&logo=github&logoColor=4A2E2A)](https://drkumassan.github.io/Jaatelo/)

</div>

---

## 🐧 Le projet

Site vitrine de **Jäätelö**, glacier artisanal fondé par deux frères, au **22 place de la République, 21000 Dijon**.

Direction artistique **premium ludique** : un nord imaginaire — banquise, icebergs, vagues bleu glacé — posé sur une base crème et chocolat, avec une mascotte pingouin aux lunettes roses qui glisse, nage et saute dans la page.

## ✨ Ce qu'il y a sur la page

- **Animation de chargement** — le pingouin glisse sur la banquise entre deux icebergs, rebondit, la glace se fissure et l'écran s'ouvre en deux. Passable au clic, une fois par session.
- **Header chocolat** — au survol d'une catégorie, le bas du header fond lentement en coulure de glace, texte bleu glacé.
- **Hero vivant** — le pingouin nage entre deux vagues dans son arche, traînée d'écume et petit saut toutes les 7 secondes.
- **Cornet interactif** — compose ton cornet jusqu'à 3 boules parmi les 5 parfums signatures. Chaque boule descend en vertical se poser sur la pile, et chaque composition a son nom : **25 combos nommés**, de *Lac de Minuit* à *Heure Dorée*.
- **Vagues animées** entre chaque section, révélations douces au scroll, `prefers-reduced-motion` respecté partout.

## 🍦 Les 5 parfums signatures

| Parfum | Combo 1 boule | Profil |
|---|---|---|
| **Myrtille** | *Lac de Minuit* | Fruitée, fraîche, légèrement acidulée |
| **Fraise Arctique** | *Rosée Arctique* | Douce, fruitée, délicate |
| **Crème Glaciaire** | *Première Neige* | Crémeuse, douce, réconfortante |
| **Choco** | *Nuit Polaire* | Intense, chocolatée, légèrement amère |
| **Brun Caramel** | *Soleil de Minuit* | Gourmande, ronde, chaleureuse |

<div align="center">
<img src="assets/myrtille.webp" alt="Boule Myrtille" width="110">
<img src="assets/fraise.webp" alt="Boule Fraise Arctique" width="110">
<img src="assets/creme.webp" alt="Boule Crème Glaciaire" width="110">
<img src="assets/choco.webp" alt="Boule Choco" width="110">
<img src="assets/caramel.webp" alt="Boule Brun Caramel" width="110">
<img src="assets/cornet.webp" alt="Cornet gaufrette" width="80">
</div>

## 🎨 Direction artistique

### Palette

| Couleur | Nom | Hex | Usage |
|---|---|---|---|
| 🟦 | Myrtille | `#A4DBF8` | Aplats, vagues, survols |
| 🩷 | Fraise Arctique | `#F4B7C2` | Aplats, accents ludiques |
| 🤍 | Crème Glaciaire | `#F7F0E6` | Fond principal |
| 🟨 | Or | `#D7B36B` | Filets et micro-détails |
| 🟫 | Choco | `#4A2E2A` | Texte, header, boutons |
| 🟧 | Brun Caramel | `#B57A59` | Accents chauds |

> Règle de contraste : bleu et rose en aplats seulement, or en filets, chocolat pour le texte et les boutons.

### Mascotte

Pingouin allongé qui glisse vers la droite, lunettes ovales roses, écharpe rose qui fait tout le tour du cou, gros bec jaune. **5 couleurs maximum** : blanc, bleu, bleu glacé, rose, jaune. L'image validée est utilisée telle quelle, jamais redessinée ni recolorée.

<div align="center">
<img src="assets/iceberg.webp" alt="Iceberg Jäätelö" width="300">
</div>

### Typographie

- **Titres** : serif display éditoriale, grands corps, mise en page asymétrique
- **Texte** : sans-serif lisible, ton concret, zéro vocabulaire creux

## 🛠️ Technique

- **HTML / CSS / JavaScript vanilla** — aucun framework, aucune dépendance
- **~0,5 Mo au total** : page de 119 Ko + images WebP redimensionnées à leur taille d'affichage, chargement différé sous le pli
- Responsive mobile d'abord, navigation clavier, focus visible, `aria-live` sur le cornet
- Hébergé sur **GitHub Pages**

```
Jaatelo/
├── index.html          # la page complète (structure, styles, animations)
├── assets/
│   ├── mascotte.webp   # le pingouin validé
│   ├── glaciers.webp   # fond de l'animation de chargement
│   ├── iceberg.webp    # les icebergs du loader
│   ├── myrtille.webp   # les 5 boules signatures
│   ├── fraise.webp
│   ├── creme.webp
│   ├── choco.webp
│   ├── caramel.webp
│   ├── cornet.webp     # le cornet gaufrette
│   └── favicon.png
└── README.md
```

## 🚀 Lancer en local

```bash
git clone https://github.com/DrKumassan/Jaatelo.git
cd Jaatelo
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

---

<div align="center">

**Jäätelö — Fait maison à Dijon** 🐧

*Par deux frères · Ingrédients choisis, rien d'artificiel*

</div>
