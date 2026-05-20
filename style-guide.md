# Style Guide — Rétrofuturisme Organique
**Antonin Bareau · Design System v1.0**

---

## Identité de marque

**Univers** : Rétrofuturisme organique — robot pop art, Brazil, Art Nouveau, végétation mêlée au mécanique  
**Personnalité** : Visionnaire · Explorateur · Passeur  
**Émotion cible** : Étonnement + sentiment de qualité et de nuance  
**Références visuelles** : Victor Horta (lignes organiques, ferronnerie, lumière tamisée) · M.C. Escher (complexité géométrique maîtrisée, impossible rendu évident)  
**À bannir** : flashy, racoleur, simpliste, polarisant, angles droits purs dans les ornements

---

## Palette de couleurs

| Nom | Hex | RGB | Usage sémantique |
|-----|-----|-----|-----------------|
| Teal | `#127676` | `18, 118, 118` | VALIDATION · STRUCTURE · SUCCÈS |
| Orange | `#E4632E` | `228, 99, 46` | ACTION · ERREUR · CTA |
| Jaune | `#E3A535` | `227, 165, 53` | BONUS · HOVER · HIGHLIGHT |
| Ink | `#0D1617` | `13, 22, 23` | TEXTE PRINCIPAL · FOND SOMBRE |
| Paper | `#F2EFE6` | `242, 239, 230` | FOND CLAIR · ZONES DE LECTURE |

### Règles d'utilisation

- **Règle 60-30-10** : 60% paper/ink · 30% teal · 10% orange+jaune
- **Règle d'or** : toujours au moins une couleur froide (teal/ink) + une chaude (orange/jaune) par composition
- **Fond principal** : toujours paper ou ink — jamais de fond saturé
- **Gradients** : teal → orange → jaune uniquement (jamais orange → teal)

### Cohérence sémantique stricte

| État | Couleur | Interdit |
|------|---------|----------|
| Succès / Correct | Teal | orange, jaune |
| Erreur / Incorrect | Orange | teal, jaune |
| Avertissement / Nuance | Jaune | teal pour erreur |
| Action principale (CTA) | Orange + Jaune | paper seul |
| Hover / Focus | Jaune | ink (trop froid) |
| Désactivé | Ink 40% opacité | orange |

### Contraste accessibilité

- Texte normal : minimum 4.5:1
- Texte ≥18px bold : minimum 3:1
- ⚠️ Paper sur orange = 4.3:1 — uniquement ≥18px bold, sinon utiliser ink

---

## Typographie

### Familles

| Rôle | Police | Style |
|------|--------|-------|
| Titres display (H1) | Anton, puis Oswald | Uppercase · letter-spacing 0.1em |
| Titres courants (H2–H3) | Oswald 700/600 | Uppercase · letter-spacing 0.05–0.08em |
| Corps de texte | Inter 400/500/600 | Normal · line-height 1.6 |
| Labels / UI | Oswald 600 | Uppercase · letter-spacing 0.12em |

### Import Google Fonts

```
https://fonts.googleapis.com/css2?family=Anton&family=Oswald:wght@400;600;700&family=Inter:wght@400;500;600&display=swap
```

### Tailles (fluides)

- H1 : clamp(2rem, 5vw, 4rem)
- H2 : clamp(1.5rem, 3.5vw, 2.5rem)
- H3 : clamp(1.1rem, 2.5vw, 1.75rem)
- Corps : clamp(0.95rem, 1.5vw, 1.1rem)

---

## Formes et bordures

### Principe d'asymétrie (règle absolue)

Toute carte est **asymétrique**. Jamais de `border-radius` uniforme. Jamais la même forme entre carte principale et cartes secondaires.

### Hiérarchie des cartes

| Niveau | Usage | Border-radius | Diagonale |
|--------|-------|---------------|-----------|
| N1 — Principale | Page frame, modale, écran d'accueil | `24px 8px 24px 8px` | ↘ forte |
| N2 — Secondaire | Grille de cartes, sections | `8px 24px 8px 24px` | ↗ miroir |
| N3 — Tertiaire | Mini-items, tags, sous-sections | `12px 4px 12px 4px` | ↘ douce |
| Pill | Boutons CTA | `50px` | Circulaire |

### Bordures

- Carte N1 et N2 : 3px solid teal + inset 2px orange
- Carte N3 : 2px solid teal + inset 1px orange
- Page frame : 3px solid orange + inset 2px teal (inversé)

---

## Composants clés

### Page Frame
Conteneur principal de chaque page. Exposé sur les 4 bords pour laisser voir le fond Art Nouveau.
- Bordure : 3px orange + inset 2px teal
- Radius : `24px 8px 24px 8px`
- Margin : 16px mobile · 40px tablette · 120px desktop
- Ornements de coin SVG Art Nouveau (variante B — Floral Nouveau)

### Bouton Pill (CTA principal)
Section gauche jaune (label) + section droite orange (icône) — encadrement teal.
- Min-height : 44px (accessibilité tactile)
- Font : Oswald 700 uppercase

### Séparateurs
Ligne dégradée (transparent → teal → transparent) avec caractère central.
Caractères : ❧ ✿ ❀ ⚘ ✾ ❁

### Navigation
- Logo : Anton uppercase
- Liens : Oswald 600 uppercase
- Menu hamburger sous 768px
- Bordure inférieure : 2px teal

---

## Ornements Art Nouveau

**Règle absolue** : ornements de coin uniquement sur la carte principale (N1) et le page frame. Jamais sur les cartes secondaires ou tertiaires.

### Variante B — Floral Nouveau (usage recommandé : page frame, écrans d'accueil)

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="55" height="55" viewBox="0 0 100 100" fill="currentColor">
  <path d="M5,95 Q5,5 95,5 Q70,5 55,20 C40,35 45,55 30,65 Q15,75 5,95 Z" opacity="0.3"/>
  <path d="M10,90 Q10,25 75,10" fill="none" stroke="currentColor" stroke-width="3"/>
  <circle cx="75" cy="10" r="6"/>
  <circle cx="55" cy="22" r="4"/>
  <circle cx="38" cy="38" r="3"/>
  <path d="M20,80 Q25,60 40,55 Q55,50 50,35" fill="none" stroke="currentColor" stroke-width="2"/>
  <circle cx="20" cy="80" r="5"/>
  <path d="M60,30 Q70,20 80,25 Q75,35 60,30 Z"/>
</svg>
```

Couleur : teal (`#127676`) · Opacité : 0.6–0.7

### Variante A — Feuille simple (fond chargé, usage sobre)
### Variante C — Entrelac géométrique (app fonctionnelle, interface compacte)

---

## Responsive

**Mobile-first** — écrire le CSS pour mobile, enrichir avec media queries.

| Breakpoint | Largeur min |
|------------|-------------|
| Mobile (base) | — |
| Tablette | 640px |
| Desktop | 1024px |

- Zones tactiles ≥ 44×44px sur tout élément interactif
- Grilles : 1 colonne sur mobile, multi-colonnes sur desktop
- Menu hamburger sous 768px
- Typographie fluide : `clamp()` sur H1 et H2

---

## Motifs de fond (body)

Le fond du body doit être un motif Art Nouveau complexe, visible autour du `.page-frame`.  
Inspiration : tessellations Escher, entrelacs végétaux Horta, courbes en S.  
Couleurs du motif : teal très désaturé sur paper, ou teal lumineux sur ink.  
Opacité du motif : 0.04 à 0.08 (subtil, jamais saturé).

---

## Anti-patterns

| ❌ Interdit | ✅ Correct |
|-------------|-----------|
| Orange pour succès | Teal pour succès |
| Teal pour erreur | Orange pour erreur |
| Fond saturé comme fond principal | Paper ou ink comme fond |
| Paper sur orange en petit texte | Ink sur orange, ou paper ≥18px bold |
| Gradients orange→teal | Gradients teal→orange→jaune |
| Trop de jaune | Jaune réservé aux highlights ponctuels |
| Border-radius uniforme sur une carte | Asymétrie obligatoire |
| Même radius N1 et N2 | N1 ↘ fort · N2 ↗ miroir · N3 ↘ doux |
| Angles droits dans les ornements | Courbes, entrelacs, végétal (Horta) |
| Flashy, criard, racoleur | Étonnant, qualité, nuancé |
| Ornements sur cartes secondaires | Ornements uniquement sur carte N1 / page-frame |

---

## Checklist de validation

- [ ] Tension froid/chaud présente (teal/ink + orange/jaune)
- [ ] Contraste texte/fond ≥ 4.5:1
- [ ] Titres en typographie géométrique uppercase espacée
- [ ] Ratio 60/30/10 respecté
- [ ] Succès = teal · Erreur = orange · Warning = jaune
- [ ] Fond principal neutre (paper ou ink)
- [ ] Toutes les cartes asymétriques
- [ ] N1 ≠ N2 (diagonale différente)
- [ ] Ornements uniquement sur carte N1 / page-frame
- [ ] Google Fonts importé
- [ ] Zones tactiles ≥ 44px
- [ ] Mobile-first
