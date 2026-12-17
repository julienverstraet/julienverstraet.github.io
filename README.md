# Com'Pass

La page d'accueil de mes applications de communication et de supports visuels.
Une seule page HTML, sans dépendance, servie par GitHub Pages à la racine du
domaine : **https://julienverstraet.github.io/**

> on se comprend

## Les deux applications

**[Pictool](https://julienverstraet.github.io/pictool/)** — supports visuels à
imprimer : séquentiels, cartes à découper, tableaux de langage assisté, planning
de la semaine, calendrier du mois. Recherche de pictogrammes ARASAAC, photos,
export PDF en A4 ou A3. ([dépôt](https://github.com/julienverstraet/pictool))

**[Com'On](https://julienverstraet.github.io/comon/)** — communication alternative
et améliorée : on appuie sur une image, l'application lit le message à voix haute.
13 000 pictogrammes, ses propres photos, une deuxième langue.
([dépôt](https://github.com/julienverstraet/comon))

Les deux suivent le même code couleur, la **clé de Fitzgerald**, celle de TD Snap
et d'ARASAAC : qui connaît déjà le tableau papier retrouve ses repères à l'écran.
La page d'accueil en montre la légende complète.

## Le dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | La page entière : styles et script en ligne. **Aucune dépendance externe.** |
| `polices/` | Bricolage Grotesque et Inter, hébergées ici, avec leurs licences OFL. |
| `compass-logo.svg` | La marque Com'Pass, en fichier autonome. La page embarque la même image en SVG en ligne, pour l'en-tête et le favicon. |

Pour travailler dessus, ouvrez `index.html` dans un navigateur : il n'y a rien à
installer ni à compiler. Les couleurs sont des variables CSS déclarées en haut du
`<style>`, thème sombre d'abord puis thème clair.

## Mise en ligne

Le dépôt s'appelle `julienverstraet.github.io`, donc GitHub Pages le publie
automatiquement à la racine du domaine depuis la branche `main`. Un `git push`
suffit ; la mise à jour est visible au bout d'une minute environ.

## Crédits

Les symboles pictographiques utilisés sont la propriété du Gouvernement d'Aragon
et ont été créés par Sergio Palao pour [ARASAAC](https://arasaac.org), qui les
distribue sous licence Creative Commons (BY-NC-SA).

Les polices sont hébergées dans `polices/` plutôt qu'appelées chez un tiers, pour
que la page ne fasse aucune requête extérieure. **Bricolage Grotesque**, par
l'[Atelier Triay](https://github.com/ateliertriay/bricolage), et **Inter**, par le
[projet Inter](https://github.com/rsms/inter), sont toutes deux distribuées sous
[SIL Open Font License 1.1](https://openfontlicense.org) — dont le texte accompagne
chaque fichier, comme cette licence l'exige.

Conçu par Julien, éducateur spécialisé — développé avec l'assistance de Claude
(Anthropic).

## Licence

Le code de ce dépôt est sous licence **MIT**, au nom de Julien Verstraet — voir
[LICENSE](LICENSE). N'importe qui peut l'utiliser, l'héberger, le modifier et le
redistribuer, sans rien demander ni rien devoir ; en contrepartie il est fourni
sans garantie.

Deux éléments de ce dépôt ne sont pas couverts par cette licence :

- **Bricolage Grotesque** (`polices/BricolageGrotesque-*.woff2`), par l'Atelier
  Triay, sous SIL Open Font License 1.1 ;
- **Inter** (`polices/Inter-*.woff2`), par le projet Inter, sous SIL Open Font
  License 1.1.

Le texte de ces deux licences accompagne les fichiers dans `polices/`, comme
l'OFL l'exige, et doit être conservé en cas de redistribution.

Com'Pass n'affiche aucun pictogramme : c'est une page de présentation. Ceux
qu'utilisent les applications de la suite proviennent d'ARASAAC et restent sous
CC BY-NC-SA, comme indiqué dans les crédits ci-dessus.
