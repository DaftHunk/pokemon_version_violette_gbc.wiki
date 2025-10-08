# Documentation
- [Documentation complète](https://docs.google.com/spreadsheets/d/1nh3vi-TdhZu3ZT1ZbH4gDMEPXbZw5eX-k1_drcTCmc4/edit?usp=sharing) (Attention aux spoils !)
- [Carte complète](https://github.com/DaftHunk/pokemon_version_violette_gbc/blob/master/docs/Maps/Carte%20Version%20Violette.png)
- [Carte non-divulgâcheuse](https://github.com/DaftHunk/pokemon_version_violette_gbc/blob/master/docs/Maps/Carte%20Version%20Violette%20-%20non%20divulg%C3%A2cheuse.png)
- [Les sources](https://github.com/DaftHunk/pokemon_version_violette)

# Triches
/!\ A utiliser à vos risques et périls, je ne garantis pas que vous n'allez pas casser votre jeu en les utilisant, faites toujours une sauvegarde de côté en cas de soucis !
N'utilisez **JAMAIS** d'autres codes que ceux-ci, la mémoire n'est pas la même que dans le jeu de base donc **les codes du jeu original vont casser votre jeu**, même si ce n'est pas visible de suite !
- **01033CD1** : Désactiver les rencontres
- **010138CD** : Traverser les murs
- **00995FD3** : Argent infini
- **01FF16D0** : PV infini
- **01xxD8CF** : Remplacer les Pokémons sauvages (Remplacer xx pour l'[id $xx du Pokémon](https://github.com/DaftHunk/pokemon_version_violette/blob/master/constants/pokemon_constants.asm))
- **01xx7DCF** : Remplacer le premier objet du magasin (Remplacer xx pour l'[id $xx de l'objet](https://github.com/DaftHunk/pokemon_version_violette/blob/master/constants/item_constants.asm))
- **01xx22D3** : Remplacer le premier objet du sac (Remplacer xx pour l'[id $xx de l'objet](https://github.com/DaftHunk/pokemon_version_violette/blob/master/constants/item_constants.asm))
- **016323D3** : Rendre le premier objet du sac infini
- **0180C4CF** : Forcer la prochaine rencontre en Shiny (Attention !!! A désactiver une fois le Shiny apparu, sinon risque de causer des soucis !)

# Crédits et remerciements
- A huge thanks for the whole romhack community, open source rules and should be a norm !
- Ce projet est open-source, vous pouvez vous servir du contenu de ce projet comme bon vous semble, n'oubliez pas de créditer les auteurs originaux ;)
- [Pokémon Bleu Abysse](https://www.romstation.fr/games/gb/pokemon-bleu-abysse-r88400/) pour m'avoir donné envie de faire ma propre romhack
- [Pokered](https://github.com/pret/pokered) sans qui rien de tout ça ne serait possible
- [Shin Pokered](https://github.com/jojobear13/shinpokered) pour la base du hack et la qualité de sa romhack
- [Yellow Legacy](https://github.com/cRz-Shadows/Pokemon_Yellow_Legacy) qui m'a pas mal inspiré sur le nivelement et la progression du jeu et pour ces fantastiques miniatures du menu
- [pureRGB](https://github.com/Vortyne/pureRGB) pour ses magnifiques tuiles de la centrale, du volcan, certains backsprites améliorés, le pc portable et le capadex !
- [pokered-gbc-plus-fr](https://github.com/Engezerstorung/pokered-gbc-plus-fr) pour ses fantastiques sprites de pokémons dans le monde
- [tournepivoine](https://github.com/tournepivoine/shinpokered-fr) pour sa traduction qui m'a beaucoup fait gagner de temps
- [Red++](https://github.com/JustRegularLuna/rpp-backup/) pour les sprites de Pokéball, Pokédex et Carte
- [Polished Crystal](https://github.com/Rangi42/polishedcrystal) pour certains sprites de génération 2
- [The Cryptodex](https://lostpokedex.weebly.com/) et [Pokémon Red and Blue/Unseen Graphics](https://tcrf.net/Pok%C3%A9mon_Red_and_Blue/Unseen_Graphics) pour leur magnifique travail de préservation des contenus coupés
- Alolan Marowak - Dave.K
- Nurse Joy Battle Sprite - ZuperZACH
- Officer Jenny Battle Sprite - Karlos

# Original Shin's Credits / Special Thanks
* Jojobear13's wife, for copywriting and voicework
* The Pret team for the pokered and pokeyellow disassemblies and all the code comments that came with them
* MoriyaFaith's pokejp project for green version assets and code referencing
* Dracrius' pocketrgb-en project for finding corrections to jp-build inaccuracies
* GLSWV for correcting the metric conversions of height and weight data
* SPazzzi95 for documenting localization changes
* Rangi for the tool Polished Map and the jp-style town map from Red/Blue Star
* Exp bar coded by Danny-E33
* The Pokemon Prism team for improved RNG used in this project's previous versions
* Patrik Rak for the new xor-shift RNG code
* Move deleter/relearner coded by TheFakeMateo/RegularLuna for Pokemon Red++
* SteppoBlazer for: fixed unused song and spaceworld old man back sprite
* Poketto for the spaceworld-style Trainer Red back sprite
* easyaspi314 for optimizations to the gamma shader and wavy-line animation bugfix
* devolov for the bag-sorting feature
* CreamElDudJafar for GB Printer backporting
* Gambler Keegen for Alt Trainer Move consulting and curation
* powderpup for box covers using Sugimori cardass art

The following folks for their great tutorials, glitch videos, and explanations across the internet
* TheFakeMateo/RegularLuna
* Crystal_
* ChickasaurusGL
* v0id19

The following folks for bugfix collaboration and playtesting
* kadetPirx
* JOBOalthor1992
* krazsen
* kmalove
* zycain
* jastolze007
* MStern
* TSinnohTrainer
* Chirutalis
* coltongit
* wisp92
* ViWalls
* FaintAttack

The shinpokered repository was branched from pret/pokered at [merge pull request #185 committed on Jul 2, 2018](https://github.com/pret/pokered/tree/c8599831992c91e521cf1d467ccae3d9498e42ef)

# Legal Mumbo Jumbo
Shin (真) Pokémon is an unofficial, non-commercial community patch made by fans and is unaffiliated with Nintendo/Creatures Inc./GAME FREAK inc.
© 2025 Pokémon. © 1995–2025 Nintendo/Creatures Inc./GAME FREAK inc.
Pokémon, Pokémon character names, and Game Boy are trademarks of Nintendo.

The Shin Pokemon project is an educational endeavor. Its source code has been made fully viewable in edification of learning assembly programming, forensically documenting bugs in the original Red and Blue games, and showcasing solutions for fixing them. Members of the Shin Pokemon team make no claim of ownership over assets and code that did not originate internally. Its members also encourage people to utilize the project project to grow their own programming skills, make further technical advancements, and to enrich the community patch subculture.

The Shin Pokemon Project is open-source only in the colloquial sense, not in legal meaning, and has no open-source license. There are specific works of original, self-contained, non-derivative programming code libraries within the Shin Pokemon project over which its members jointly hold all applicable intellectual property rights. These works include, but are not limited to, the code library that implements the built-in gamma shader and the code library that implements enhanced colorization of background layer tiles. All rights are reserved.

The Shin Pokemon team does not believe in granting formal permissions or licences for its original code libraries. Instead, it expects that people adhere to a few simple historical guidelines common in the fan community. Don't be uncool by:

- Plagiarizing code, because nobody likes a liar
- Not giving proper credit or giving ambiguous/low-information credit
- Copying original code and putting it into a closed-source project
- Selling original code in any form for money, barter, favors, or putting it behind a paywall

The team is not interested in playing Internet Police. This is all done for free as a hobby and for stress-relief. Be cool.