# Com'Pass

La page d'accueil de la suite : trois outils de communication et de supports
visuels, et deux applications de jeux. Une seule page HTML, sans dépendance,
servie par GitHub Pages à la racine du domaine :
**https://julienverstraet.github.io/**

> on se comprend

## Les cinq applications

**Trois outils**, qu'on ouvre pour préparer quelque chose.

**[Pictool](https://julienverstraet.github.io/pictool/)** — supports visuels à
imprimer : séquentiels, cartes à découper, tableaux de langage assisté, planning
de la semaine, calendrier du mois. Recherche de pictogrammes ARASAAC, photos,
export PDF en A4 ou A3. ([dépôt](https://github.com/julienverstraet/pictool))

**[Com'On](https://julienverstraet.github.io/comon/)** — communication alternative
et améliorée : on appuie sur une image, l'application lit le message à voix haute.
13 000 pictogrammes, ses propres photos, une deuxième langue.
([dépôt](https://github.com/julienverstraet/comon))

**[Time'On](https://julienverstraet.github.io/timeon/)** — montrer le temps qui
reste : un disque se vide, et au centre le pictogramme de ce qui vient après. Les
minuteurs disent combien de temps ; celui-ci dit aussi quoi ensuite, et dans quel
ordre se déroule la journée. ([dépôt](https://github.com/julienverstraet/timeon))

**Puis deux jeux**, qu'on ouvre pour le plaisir et pas pour préparer quoi que ce
soit. Aucun des deux ne se gagne ni ne se perd : ni score, ni chronomètre, ni
partie ratée. Ils ne demandent jamais rien au réseau.

**[Calm'On](https://julienverstraet.github.io/calmon/)** — trois jouets à
toucher : du sable qui tombe, des bulles qu'on éclate, de la couleur qui
tourbillonne. On touche, ça répond ; il n'y a rien à finir et rien qui s'arrête
tout seul. ([dépôt](https://github.com/julienverstraet/calmon))

**[Fun'On](https://julienverstraet.github.io/funon/)** — l'application de jeux,
dont le premier est la conduite d'une rame de métro sur un réseau inventé, qu'on
renomme et qu'on agrandit. Il y a un but — le terminus — et on voit toujours
combien il reste de stations. ([dépôt](https://github.com/julienverstraet/funon))

Pictool et Com'On suivent le même code couleur, la **clé de Fitzgerald**, celle
de TD Snap et d'ARASAAC : qui connaît déjà le tableau papier retrouve ses repères
à l'écran. La page d'accueil en montre la légende complète.

## Le dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | La page entière : styles et script en ligne. **Aucune dépendance externe.** |
| `polices/` | Bricolage Grotesque et Inter, hébergées ici, avec leurs licences OFL. |
| `compass-logo.svg` | La marque Com'Pass, en fichier autonome. La page embarque la même image en SVG en ligne, pour l'en-tête et le favicon. |

Le dépôt ne contient que ce qui est publié : les brouillons et les documents de
travail restent en local, écartés par le `.gitignore`.

Pour travailler dessus, ouvrez `index.html` dans un navigateur : il n'y a rien à
installer ni à compiler. Les couleurs sont des variables CSS déclarées en haut du
`<style>`, thème sombre d'abord puis thème clair. Chaque application y a sa paire
de couleurs — `--funon-1` et `--funon-2` pour la dernière — déclinée en `--*-txt`
pour le titre de sa carte, qui ne peut pas être la même sur fond sombre et sur
fond clair.

Les trois outils sont dans la première grille, les deux jeux dans un groupe à
part en bas de page. Un groupe « jeux » n'a été créé qu'avec sa deuxième carte :
avec une seule, il n'aurait rien voulu dire.

**Pas de zoom par double tape**, ici comme dans les cinq applications. Sur un
iPhone, deux tapes rapprochées grossissent la page autour du point touché, et
sur une page qui n'est qu'une rangée de portes à pousser, hésiter entre deux
applications suffit à les déclencher. `touch-action: manipulation` retire ce
seul geste ; le zoom à deux doigts reste, et c'est lui qui sert à grossir.

**Le sous-titre d'une application s'écrit à deux endroits** : sur sa carte ici,
et dans le `<small>` de son propre en-tête, dans un autre dépôt — et rien ne
tient les deux ensemble. C'est comme cela que Time'On s'est retrouvé avec deux
sous-titres divergents. Les écrire dans la même séance, et vérifier.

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
qu'utilisent Pictool, Com'On et Time'On proviennent d'ARASAAC et restent sous
CC BY-NC-SA, comme indiqué dans les crédits ci-dessus. Calm'On et Fun'On, eux,
n'en emploient aucun : tout y est dessiné par le code.
