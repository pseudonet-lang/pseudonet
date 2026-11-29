# Pseudo.NET

**Écrivez votre pseudocode avec vos propres mots. Obtenez un programme qui s'exécute.**

Pseudo.NET compile du pseudocode *libre* en C# grâce à un modèle de langage **local** ([Ollama](https://ollama.com)).
Aucune syntaxe n'est imposée : écrivez en français, anglais, espagnol, chinois… avec des accolades, avec de la
seule indentation, ou en phrases. Pas de compte, pas de clé d'API, rien ne quitte votre machine.

> **À noter :** l'extension ne contient pas le modèle de langage qui lit votre pseudocode. Elle a besoin d'[Ollama](https://ollama.com) et d'un modèle d'environ 5 Go installés sur votre ordinateur, ou, au choix, d'une clé gratuite [OpenRouter](https://openrouter.ai) ([voir comment](#facultatif--un-modèle-distant-à-la-place-dollama) ; votre pseudocode est alors envoyé à ce service). Les exemples prêts à lancer fonctionnent sans l'un ni l'autre.

[English](README.md) · [Galerie d'exemples](https://pseudonet-lang.github.io/gallery/) · [Marketplace](https://marketplace.visualstudio.com/items?itemName=pseudonet-lang.pseudonet) · [Site](https://pseudonet-lang.github.io/fr/) · [Soutenir le projet](#soutenir)

![Tetris écrit en pseudocode](docs/demo-tetris.gif)

## À quoi ça ressemble

```text
On veut trouver tous les nombres premiers jusqu'à 50.

nombresPremiers = une nouvelle liste

définir est-ce que compteur est premier, qui retourne un booléen
	estPremier = vrai
	si compteur est inférieur à 2 alors
		estPremier = faux
	répéter diviseur de 2 à 50
		si diviseur est inférieur à compteur alors
			reste = compteur modulo diviseur
			si reste est égal à 0 alors
				estPremier = faux
	retourner estPremier

répéter compteur de 2 à 50
	premier = est-ce que compteur est premier
	si premier alors
		ajouter compteur à nombresPremiers

afficher le texte "Nombres premiers jusqu'à 50 :"
pour chaque nombre dans nombresPremiers
	afficher nombre
```

Ici, seule l'indentation délimite les blocs : ni accolade, ni « fin si ».

## Deux types de projet

| Modèle | Produit | Idéal pour |
|---|---|---|
| **PseudoCode** | application Console | algorithmique, enseignement, exercices |
| **PseudrawCode** | fenêtre (WinForms) : dessin, clavier, minuterie | petits jeux, animations |

Six exemples prêts à lancer sont fournis comme modèles de projet : **Snake, Tetris, Balle rebondissante, Nombres
premiers, Tri à bulles, Devine le nombre** (en anglais dans le paquet). Ils embarquent leur réponse pré-calculée : le
*premier lancement n'exige pas Ollama*.

## Pourquoi

Les agents écrivent du code, mais il faut toujours apprendre à *raisonner* algorithmiquement. Le pseudocode est la
méthode classique pour l'enseigner, mais il n'a jamais été exécutable. Pseudo.NET le rend exécutable sans lui retirer
sa liberté, et le C# généré est un vrai programme que l'élève peut ensuite ouvrir et lire.

## Installation

1. Installez **Visual Studio 2026** (Community suffit). Visual Studio 2022 est visé mais pas encore testé.
2. Installez **[Ollama](https://ollama.com)** puis téléchargez le modèle une fois (environ 5 Go), ou utilisez plutôt un modèle distant gratuit ([voir plus bas](#facultatif--un-modèle-distant-à-la-place-dollama)) :
   ```bash
   ollama pull qwen2.5-coder:7b
   ```
3. Installez l'extension depuis le **[Marketplace de Visual Studio](https://marketplace.visualstudio.com/items?itemName=pseudonet-lang.pseudonet)**, ou directement dans Visual Studio :
   *Extensions → Gérer les extensions* → cherchez **Pseudo.NET** → *Installer*. (Sinon, téléchargez
   `PseudoNet.Vsix.vsix` depuis la page [Releases](../../releases) et double-cliquez dessus.)
4. *Fichier → Nouveau → Projet* → cherchez **Pseudo** → *PseudoCode*, *PseudrawCode* ou un exemple. **F5**.

### Ou en ligne de commande (tout éditeur, SDK .NET 8+)

```bash
dotnet new install PseudoNet.Templates
dotnet new pseudocode -n Bonjour
cd Bonjour
dotnet run
```

Noms courts : `pseudocode`, `pseudrawcode` (Windows), et les exemples `pseudo-snake`, `pseudo-tetris`, `pseudo-bounce`,
`pseudo-primes`, `pseudo-bubble-sort`, `pseudo-guess-number`.

## Fonctionnement

```
.pseudo → LLM local → AST JSON → validation / réparation → C# → build .NET habituel
```

- Les réponses sont **mises en cache** (par empreinte du pseudocode) : un programme inchangé n'appelle plus le modèle.
- L'AST est validé ; si le modèle se trompe, le compilateur lui demande de se corriger (2 tours max), sinon il avertit.
- Les noms de couleurs et de touches (`rouge`, `gauche`, `红色`…) sont dans des tables JSON par langue : ajouter la
  vôtre revient à écrire un fichier.

## Facultatif : un modèle distant à la place d'Ollama

Par défaut, rien ne quitte votre ordinateur. Si vous préférez ne pas installer Ollama et son modèle de 5 Go (pour
essayer le langage, par exemple), le compilateur peut interroger un modèle distant, y compris gratuit.

> **Votre pseudocode est alors envoyé à ce service.** Tout le contenu du fichier `.pseudo` quitte votre ordinateur et
> relève des conditions du fournisseur ; avec OpenRouter, il part chez OpenRouter et chez le fournisseur du modèle.
> Si ce sont des élèves qui écrivent les programmes, décidez si c'est acceptable pour eux avant d'activer cette
> option. Le compilateur affiche un avertissement (`PSEUDO008`) qui nomme la destination chaque fois qu'il envoie
> réellement quelque chose ; une réponse déjà en cache n'est pas renvoyée.

### Gratuit, en une dizaine de minutes : OpenRouter

1. Créez un compte sur [openrouter.ai](https://openrouter.ai), puis **Keys > Create Key**. Copiez la clé (elle
   commence par `sk-or-`) : elle ne s'affiche qu'une fois.
2. Dans un terminal Windows, tapez ces quatre commandes (collez votre clé dans la dernière) :
   ```
   setx PSEUDONET_PROVIDER openai
   setx PSEUDONET_API_URL https://openrouter.ai/api/v1
   setx PSEUDONET_MODEL nvidia/nemotron-3.5-lightning:free
   setx PSEUDONET_API_KEY "sk-or-votre-cle"
   ```
3. Redémarrez Visual Studio (ou ouvrez un nouveau terminal si vous utilisez `dotnet run`) pour qu'il voie les
   variables.
4. Créez un projet PseudoCode, écrivez votre programme, compilez. Un programme nouveau prend environ 20 à 60
   secondes ; un programme inchangé est instantané.

Ce que nous avons mesuré avec `nvidia/nemotron-3.5-lightning:free` (29 novembre 2026, une exécution par programme) :
le [test de fidélité](docs/examples/faithfulness) **8 sur 8** (chaque programme volontairement faux reste faux ; le
modèle local par défaut obtient 7 sur 8) et les [programmes de style AP CSP](docs/examples/ap-csp-style) **7 sur 10**
(modèle local par défaut : 5 sur 10).

Limites de la voie gratuite :
- Les modèles gratuits ont un nombre de requêtes limité par jour et peuvent être saturés aux heures chargées :
  réessayez plus tard, ou choisissez un autre modèle dont le nom finit par `:free` sur
  [openrouter.ai/models](https://openrouter.ai/models). Les modèles gratuits Gemma de Google ont été saturés à chaque
  essai pendant deux jours de test.
- La liste des modèles gratuits change ; celui indiqué ci-dessus peut disparaître.
- `setx` enregistre la clé dans les variables d'environnement de votre utilisateur Windows. Révoquez-la dans
  OpenRouter quand vous n'en avez plus besoin.

### Tous les réglages

| Variable | Rôle |
|---|---|
| `PSEUDONET_PROVIDER` | `anthropic` (API Claude) ou `openai` (OpenAI, ou toute API compatible OpenAI comme OpenRouter). Absente = Ollama. |
| `PSEUDONET_API_KEY` | votre clé d'API (ou `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`). Lue dans l'environnement uniquement, jamais écrite nulle part. |
| `PSEUDONET_MODEL` | le nom du modèle. Par défaut `claude-haiku-5-5` avec `anthropic` ; obligatoire avec `openai`. |
| `PSEUDONET_API_URL` | URL de base facultative ; pour un service compatible OpenAI, jusqu'à `/v1` (ex. `https://openrouter.ai/api/v1`). |

Avec une clé payante (Claude, OpenAI...), chaque appel est facturé par le fournisseur. `PseudoNet.Compiler
--check-ollama` vérifie la configuration sans rien envoyer. Les réponses sont mises en cache séparément par fournisseur
et par modèle. Parmi les modèles distants, seul `nvidia/nemotron-3.5-lightning:free` a été mesuré pour l'instant.

## Limites assumées

- Un modèle local de 7 milliards de paramètres est bon, pas parfait : un programme très long ou ambigu peut demander
  une reformulation.
- **Un programme faux est le plus souvent conservé faux, mais pas toujours.** Pseudo.NET doit transcrire la logique de
  l'élève, bogues compris, pour que l'élève voie l'erreur s'exécuter. Nous l'avons testé avec
  [six programmes volontairement faux](docs/examples/faithfulness) (boucle décalée d'un cran, mauvaise comparaison, test
  inversé, `return` dans une boucle, priorité des opérateurs...). Le modèle par défaut a conservé l'erreur dans cinq
  d'entre eux. Dans le sixième, un total jamais remis à zéro, un commentaire énonçant le but (« afficher 6, 12, 18 »)
  a poussé le modèle à réparer le code en silence ; le même programme sans ce commentaire est resté faux (un septième test). Pour un
  exercice de débogage, **n'écrivez donc pas le résultat attendu dans un commentaire**, et si la sortie surprend, lisez
  le C# généré (l'option qui le rend visible). Le modèle plus gros `qwen2.5-coder:14b` (9 Go, plus lent ;
  `PSEUDONET_MODEL=qwen2.5-coder:14b`) a conservé toutes les erreurs. C'est une seule exécution d'un petit test, pas une
  garantie.
- Windows et Visual Studio uniquement pour l'instant.
- La première génération d'un *nouveau* programme prend de quelques secondes à quelques minutes selon la machine.

## Votre avis

Questions, idées, programmes qui échouent ou que vous aimeriez en exemple : [ouvrez une discussion](https://github.com/pseudonet-lang/pseudonet/discussions) (en français ou en anglais).

## Soutenir

Pseudo.NET est gratuit, sous licence MIT, et le restera. Si l'outil vous a servi, à vous ou à vos élèves, et que vous
souhaitez remercier pour l'idée, un don volontaire est le bienvenu, jamais obligatoire :

**[Soutenir sur Ko-fi](https://ko-fi.com/pseudonetlang)** (PayPal ou carte)

Les étoiles, rapports de bugs, tables de langues et programmes d'exemple aident tout autant.

## Licence

[MIT](LICENSE.txt) © 2026 Malek AIT OUARET
