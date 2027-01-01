# Room Status by Lutarym

[English](README.md) · [Deutsch](README.de.md) · **Français** · [日本語](README.ja.md)

![Aperçu de la carte avec des données d’exemple](docs/preview.png)

Une **carte Lovelace personnalisée pour Home Assistant** : un plan de bureau qui montre jusqu’à 4 pièces autour d’un couloir central. Chaque pièce est colorée selon son statut (occupé / non occupé / libre / réservé / fermé), avec une flèche animée vers la prochaine pièce libre, un personnage dans le couloir quand une pièce est active, et une fenêtre pour changer le statut.

**Nouveau :** bandeau d’avertissement pour afficher un signal (par ex. un panneau STOP) dès qu’aucune pièce n’est libre !

## Fonctions

- ✓ **Interface en quatre langues** : allemand, anglais, français et japonais, selon la langue de Home Assistant
- ✓ **Jusqu’à 4 pièces** autour d’un couloir
- ✓ **5 statuts par pièce** : libre, occupé, non occupé, réservé, fermé
- ✓ **Zone de texte** avec le contenu d’une entité (nouveau !)
- ✓ **Flèches animées** vers les pièces libres (10 animations différentes)
- ✓ **Pièces colorées** selon le statut
- ✓ **Fenêtre de changement** du statut en touchant la pièce
- ✓ **Bandeau d’avertissement** avec image et texte (nouveau !)
- ✓ **Entièrement configurable dans l’éditeur**
- ✓ **Affichage adaptatif** pour mobile et ordinateur
- ✓ **Avec des entrées `input_select` ou `input_text`**

## Installation avec HACS

1. HACS → Frontend → **⋮** → Dépôts personnalisés
2. Saisir l’URL du dépôt : `https://github.com/Lutarym/Room-Status-by-Lutarym`
3. Catégorie : **Dashboard**
4. Installer « Room Status by Lutarym »
5. Recharger Home Assistant (vider le cache du navigateur !)

## Installation manuelle

1. Copier `lutarym-room-status-card.js` dans `config/www/`
2. Copier `Stop.png` dans `config/www/`
3. Ajouter la ressource dans Lovelace :

```yaml
resources:
  - url: /local/lutarym-room-status-card.js
    type: module
```

## Configuration de base

### Configuration YAML minimale :

```yaml
type: custom:lutarym-room-status-card
rooms:
  - position: top-left
    label: Bureau 1
    entity: input_select.office1_status

  - position: top-right
    label: Bureau 2
    entity: input_select.office2_status
```

### Avec bandeau d’avertissement :

```yaml
type: custom:lutarym-room-status-card
rooms:
  - position: top-left
    label: Bureau 1
    entity: input_select.office1_status
    person: Jean Martin

  - position: top-right
    label: Bureau 2
    entity: input_select.office2_status

warning_banner:
  enabled: true
  image_path: /local/Stop.png
  text: Merci de n’entrer que lorsque la pièce est libre
```

## Référence de configuration

### Configuration des pièces

| Paramètre | Type | Exemple | Description |
|-----------|-----|---------|-------------|
| `position` | string | `top-left` | Position : `top-left`, `top-right`, `bottom-left`, `bottom-right` |
| `label` | string | `Bureau 1` | Nom de la pièce (affiché) |
| `entity` | string | `input_select.office_status` | Entrée qui contient le statut |
| `person` | string | `Jean Martin` | Facultatif : nom de la personne (affiché sur le plan) |
| `is_exit` | boolean | `true` | Facultatif : marque une sortie/sortie de secours |

Chaque position ne peut apparaître qu’une fois. Si vous choisissez dans l’éditeur
une position déjà prise par une autre pièce, les deux pièces échangent leurs
places. Une pièce dont la position est en double ou non valide n’est pas affichée ;
l’éditeur le signale.

### Configuration du bandeau d’avertissement

| Paramètre | Type | Par défaut | Description |
|-----------|-----|----------|-------------|
| `enabled` | boolean | `false` | Activer le bandeau |
| `image_path` | string | `/local/Stop.png` | Chemin de l’image (PNG) |
| `image_size` | number | `100` | Côté de l’image en px |
| `font_size` | number | `16` | Taille du texte d’avertissement en px |
| `text_align` | string | `left` | Alignement : `left`, `center`, `right`, `justify` |
| `text` | string | `Merci de n’entrer...` | Texte d’avertissement, par défaut dans la langue de Home Assistant |
| `show_when` | string | vide | `immer` (toujours) pour un affichage permanent. Sans valeur, le bandeau apparaît dès qu’aucune pièce n’est libre |

### Hauteur du plan

Le plan a une hauteur fixe et ne change pas lorsque l’avertissement ou une zone de
texte apparaît ou disparaît. Les pièces gardent donc leur taille à chaque
changement de statut.

```yaml
room_height: 300
```

Réglable aussi dans l’éditeur sous « Hauteur du plan (px) ». La valeur par défaut est 250.

### Hauteur de la carte

Normalement, la carte détermine elle-même la place dont elle a besoin. Si cela ne
convient pas à votre tableau de bord, vous pouvez fixer la valeur :

```yaml
card_height: 520
```

Dans l’éditeur, le champ s’appelle « Hauteur de la carte (px) ». S’il reste vide, la
carte calcule elle-même. S’il contient une valeur, celle-ci est prioritaire et la
carte ne se mesure plus.

Si la carte a été redimensionnée en la tirant dans la disposition en sections
(enregistré comme `grid_options` dans le YAML), cette taille est prioritaire.

### Zones de texte

Deux autres blocs peuvent être affichés sous l’avertissement. Une ligne de
séparation apparaît entre les blocs, mais seulement si quelque chose est
réellement visible au-dessus.

**La zone de texte 1 (`info_box`)** est un simple texte centré, de hauteur fixe.

**La zone de texte 2 (`info_box_2`)** est construite comme l’avertissement : une
image à gauche, le texte à droite.

```yaml
info_box:
  entity: input_text.note_piece
  font_size: 20
  height: 80
  font_family: arial
  font_weight: bold

info_box_2:
  entity: input_text.deuxieme_note
  image_path: /local/Info.png
  image_size: 100
  font_size: 16
  text_align: left
  font_family: georgia
  italic: true
```

Le texte des deux blocs provient de l’état de l’entité. S’il est vide, `unknown` ou
`unavailable`, le bloc est masqué avec sa ligne de séparation. Si le chemin de
l’image de la zone 2 est vide, seul le texte apparaît.

### Zone de texte 1 (`info_box`)

| Paramètre | Type | Par défaut | Description |
|-----------|-----|----------|-------------|
| `entity` | string | | Entité dont l’état est affiché comme texte |
| `font_size` | number | `18` | Taille du texte en px |
| `height` | number | `80` | Hauteur de la zone en px |
| `font_family` | string | `theme` | Police, voir plus bas |
| `font_weight` | string | `normal` | `normal`, `semibold` ou `bold` |
| `italic` | boolean | `false` | Italique |
| `underline` | boolean | `false` | Souligné |

La zone utilise toujours toute la largeur et centre le texte.

### Zone de texte 2 (`info_box_2`)

| Paramètre | Type | Par défaut | Description |
|-----------|-----|----------|-------------|
| `entity` | string | | Entité dont l’état est affiché comme texte |
| `image_path` | string | | Chemin de l’image à gauche. Vide : texte seul |
| `image_size` | number | `100` | Côté de l’image en px |
| `font_size` | number | `16` | Taille du texte en px |
| `text_align` | string | `left` | `left`, `center`, `right`, `justify` |
| `font_family` | string | `theme` | Police, voir plus bas |
| `font_weight` | string | `semibold` | `normal`, `semibold` ou `bold` |
| `italic` | boolean | `false` | Italique |
| `underline` | boolean | `false` | Souligné |

### Polices

Valeurs de `font_family` : `theme` (police du tableau de bord), `roboto`, `arial`,
`verdana`, `tahoma`, `trebuchet`, `georgia`, `times`, `courier`, ainsi que les
polices système `sans` (sans empattement), `serif` (avec empattement) et `mono`
(chasse fixe).

La police doit être présente sur l’appareil d’affichage. Sinon, une police proche
est utilisée. Home Assistant fournit lui-même Roboto, elle est donc disponible
partout.

Dans l’éditeur, ces options se trouvent dans « Zone de texte 1 » et « Zone de texte 2 ».

### Configuration globale

| Paramètre | Type | Par défaut | Description |
|-----------|-----|----------|-------------|
| `corridor_width` | number | `68` | Largeur du couloir en px |
| `room_height` | number | `250` | Hauteur fixe du plan en px |
| `card_height` | number | automatique | Hauteur réservée par HA pour la carte. Laisser vide pour automatique |
| `person_icon_size` | number | `34` | Taille du personnage en px |
| `arrow_animation` | number | `1` | Type d’animation de la flèche (1-10) |
| `font_size_label` | number | `1.2` | Taille du nom des pièces |
| `font_size_person` | number | `0.88` | Taille du nom de la personne |
| `font_size_status` | number | `1.05` | Taille du texte de statut |
| `font_size_closed` | number | `1.2` | Taille du texte « Fermé » |
| `reference_width` | number | `800` | Largeur de référence pour la mise à l’échelle |
| `status_labels` | object | - | Libellés personnalisés des statuts |
| `status_show_wayfinding` | object | - | Afficher une flèche par statut |

## Créer les entrées

Les valeurs de statut restent en allemand dans toutes les langues, car elles sont
enregistrées dans l’entrée. Ce que la carte affiche est traduit. Utilisez
exactement ces valeurs :

### Avec `input_select` (recommandé) :

```yaml
input_select:
  office_status:
    name: "Statut bureau"
    options:
      - frei
      - belegt
      - nicht besetzt
      - reserviert
      - geschlossen
    initial: frei
```

### Avec `input_text` :

```yaml
input_text:
  office_status:
    name: "Statut bureau"
    initial: frei
```

## Valeurs de statut

- **frei** (libre) : la pièce est libre, la flèche pointe vers elle
- **belegt** (occupé) : la pièce est occupée par une personne
- **nicht besetzt** (non occupé) : personne n’est dans la pièce
- **reserviert** (réservé) : la pièce est réservée
- **geschlossen** (fermé) : la pièce est fermée (grisée)

Les majuscules, minuscules et espaces superflus n’ont pas d’importance : `Belegt`
vaut `belegt`. La carte affiche toute autre valeur comme fermée et indique
l’entité et la valeur dans la console du navigateur (F12).

## Utilisation

- Toucher une pièce ouvre la fenêtre de changement de statut.
- Toucher le statut actuel de la pièce ferme simplement la fenêtre.
- Une pièce sans entité n’ouvre pas de fenêtre.
- Si un changement échoue, par exemple parce que l’option manque dans une liste
  déroulante, Home Assistant affiche un message avec la raison.

## Passer de la carte d’origine en anglais

Les valeurs anglaises de la carte d’origine ne sont plus lues. Renommez-les dans
`status_labels` et `status_show_wayfinding` :

| Origine | Nouvelle valeur |
|----------|---------|
| `free` | `frei` |
| `occupied` | `belegt` |
| `appointment` | `nicht besetzt` |
| `reserved` | `reserviert` |
| `closed` | `geschlossen` |

Si la carte trouve encore d’anciennes valeurs, elle les indique dans la console du navigateur (F12).

## Animations de la flèche

1. **Draw** : se dessine
2. **Pulse** : pulse
3. **Blink** : clignote
4. **Glow** : s’illumine
5. **Bounce** : rebondit
6. **Flow** : s’écoule
7. **Wave** : effet de vague
8. **Chase** : poursuite
9. **Dots** : points
10. **Runlight** : chenillard

## Configurer dans l’éditeur

La carte se configure entièrement dans l’éditeur visuel de Lovelace :

1. **Modifier le tableau de bord** → Ajouter une carte
2. Choisir `Room Status by Lutarym` (type de carte : `custom:lutarym-room-status-card`)
3. Régler tous les paramètres dans le panneau de droite
4. **Enregistrer** et voir le résultat

## Exemples de bandeau d’avertissement

### Avertir dès qu’aucune pièce n’est libre :
```yaml
warning_banner:
  enabled: true
  image_path: /local/Stop.png
  text: Merci de patienter, aucune pièce n’est libre
```
Le bandeau apparaît dès qu’aucune pièce n’est libre. Le statut exact des pièces n’a
pas d’importance. La sortie de secours ne compte pas :

| Pièce 1 | Pièce 2 | Pièce 3 | Bandeau |
|--------|--------|--------|--------|
| occupé | libre | fermé | non |
| occupé | occupé | libre | non |
| occupé | réservé | non occupé | oui |
| occupé | occupé | fermé | oui |
| fermé | fermé | fermé | oui |

Les valeurs d’anciennes versions comme `show_when: belegt` ont le même effet.

### Afficher le panneau stop en permanence :
```yaml
warning_banner:
  enabled: true
  image_path: /local/Stop.png
  image_size: 120
  font_size: 22
  text_align: center
  text: Merci de n’entrer que lorsque la pièce est libre
  show_when: immer
```
Avec `immer`, le panneau reste visible quel que soit le statut des pièces.

### Zone de texte sous le bandeau :
```yaml
info_box:
  entity: input_text.note_piece
  font_size: 22
  height: 100
```
Si l’état de l’entité est vide, la zone est masquée.

## Exigences pour les images

- **Format :** PNG à fond transparent
- **Taille recommandée :** 200×200 pixels
- **Taille d’affichage :** réglable avec `image_size`, 100 px par défaut

## Aide et erreurs

- Signaler une erreur : GitHub Issues
- Des questions ? Consultez le README et la documentation de l’éditeur

## Licence

GNU General Public License v3.0 (GPL-3.0), voir [LICENSE](LICENSE).

## Journal des modifications

### v2.1.0
- ✨ Interface et README en allemand, anglais, français et japonais

### v2.0.0
- ✨ Bandeau d’avertissement ajouté
- ✨ Noms de statut allemands : frei, belegt, nicht besetzt, reserviert, geschlossen
- ✨ Interface et documentation entièrement en allemand
- ✨ Configuration du bandeau dans l’éditeur
- ✨ Affichage adaptatif pour mobile
- ✨ Zones de texte 1 et 2 alimentées par des entités, avec police, graisse, italique et souligné
- ✨ Hauteur de la carte et du plan réglables
- 🔧 Toucher le statut actuel ferme seulement la fenêtre (la carte d’origine passait la pièce à fermé)
- 🔧 Statuts indépendants des majuscules ; valeurs inconnues et anciennes clés anglaises indiquées dans la console
- 🔧 Les changements de statut échoués apparaissent comme message dans Home Assistant
- 🔧 Éditeur : le focus est conservé entre les champs, la dernière pièce ne peut pas être supprimée, les positions en double sont échangées
- 🔧 La fenêtre couvre tout l’écran, même avec des thèmes à effet de flou
- 🔧 Hauteur : le cadre de ha-card et les hauteurs de ligne en rem sont correctement pris en compte

---

**Bonne utilisation !** 🚀
