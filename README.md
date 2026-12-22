# Com'Pass

[Com'Pass](https://julienverstraet.github.io/) réunit trois outils et deux jeux
gratuits. Un navigateur suffit, sans compte ni installation.

> on se comprend

## Les cinq applications

Chaque carte est un lien unique. Le logo, le nom et une action courte permettent
de choisir une application. Sur ordinateur, les trois outils sont alignés
au-dessus des deux jeux. Sur téléphone, les cinq cartes se suivent dans le même
ordre, en une colonne.

### Les outils

**[Com'On](https://julienverstraet.github.io/comon/)** permet de parler avec
des pictogrammes ou des photos. L'application lit le message à voix haute.
([dépôt](https://github.com/julienverstraet/comon))

**[Pictool](https://julienverstraet.github.io/pictool/)** permet de créer et
d'imprimer des séquentiels, des cartes à découper, des tableaux de langage
assisté, des plannings et des calendriers avec des pictogrammes ARASAAC ou
des photos. Les supports s'exportent en PDF au format A4 ou A3.
([dépôt](https://github.com/julienverstraet/pictool))

**[Time'On](https://julienverstraet.github.io/timeon/)** montre le temps qui
reste, l'activité suivante et le déroulement de la journée.
([dépôt](https://github.com/julienverstraet/timeon))

### Les jeux

Chacun joue à son rythme, sans score ni limite de temps.

**[Calm'On](https://julienverstraet.github.io/calmon/)** propose cinq jeux à
toucher. On peut notamment faire couler du sable, éclater des bulles ou mélanger
des couleurs. ([dépôt](https://github.com/julienverstraet/calmon))

**[Fun'On](https://julienverstraet.github.io/funon/)** réunit quatre jeux.
Dessin propose des feuilles libres, des coloriages et des tracés. Paires fait
retrouver des images identiques, en paires, au loto ou parmi beaucoup d'autres,
avec des pictogrammes ARASAAC ou des photos. Briques permet de construire, et
Métro de conduire une rame ou de la laisser avancer.
([dépôt](https://github.com/julienverstraet/funon))

## Les trois volets

Sous les cartes, trois volets indépendants sont fermés au départ.

- **Vie privée** explique ce que reçoivent ARASAAC et les fournisseurs de voix,
  comment les photos sont conservées et ce que journalise GitHub Pages.
- **La clé de Fitzgerald** présente les huit couleurs des tableaux de langage
  assisté de Pictool. Com'On reprend ce principe avec quelques couleurs différentes.
- **À propos de Com'Pass** présente le public de la suite et les crédits.

## Le dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | La page entière : styles et script en ligne. **Aucune dépendance externe.** |
| `polices/` | Bricolage Grotesque et Inter, hébergées ici, avec leurs licences OFL. |
| `compass-logo.svg` | La marque Com'Pass, en fichier autonome. La page embarque la même image en SVG en ligne, pour l'en-tête et le favicon. |

Le dépôt ne contient que ce qui est publié : les brouillons et les documents de
travail restent en local, écartés par le `.gitignore`.

Ouvrez `index.html` dans un navigateur. Il n'y a rien à installer ni à compiler.
Les liens des cartes ouvrent les applications publiées, même depuis le fichier
local.

Les couleurs des cartes et les deux thèmes sont définis au début du CSS.
La page suit le thème du système jusqu'à ce qu'on choisisse le thème clair
ou sombre. Le navigateur mémorise ce choix sous la clé `theme`.

Les cartes sont des liens HTML et les volets utilisent `details` et `summary`.
La touche Tab parcourt le bouton de thème, les cinq applications puis les
volets. Entrée ouvre un lien. Entrée ou Espace ouvre et referme un volet.
Sur écran tactile, `touch-action: manipulation` conserve le zoom à deux doigts
et évite le zoom accidentel par double appui.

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
(Anthropic) et de ChatGPT (OpenAI).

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
qu'utilisent Pictool, Com'On, Time'On et le jeu Paires de Fun'On proviennent
d'ARASAAC et restent sous CC BY-NC-SA, comme indiqué dans les crédits
ci-dessus. Calm'On et les autres jeux de Fun'On n'en emploient aucun : tout y
est dessiné par le code.
