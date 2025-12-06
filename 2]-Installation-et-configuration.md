# Installation
3 choix s'offrent à vous pour télécharger la rom.
## Romstation
Vous pouvez la télécharger directement sur [Romstation](https://www.romstation.fr/games/gbc/pokemon-version-violette-r91199)

## Version pré-patchée
- Vous pouvez télécharger directement la rom pré-patchée sur mon [Discord](https://discord.gg/ZatqJRXzCm)
- Dans **#infos-générales**, réagissez avec le badge <img width="20" height="20" alt="321f53d23aaed0465f1288b5b3deeeeb" src="https://github.com/user-attachments/assets/69bceea8-28ae-4c40-bec0-66a5e046a181" /> pour voir tout ce qui concerne **Pokémon Version Violette**
- La dernière version sera toujours dispo dans **#mises-à-jour**

## Patcher soi-même
- Vous avez besoin d'une rom de **Pokemon Blue US**

*File/ROM SHA-1: D7037C83E1AE5B39BDE3C30787637BA1D4C48CE2*
- Téléchargez la dernière version du patch :

https://github.com/DaftHunk/pokemon_version_violette/releases/
- Appliquez le patch sur la rom via :

https://www.marcrobledo.com/RomPatcher.js/
- Téléchargez la rom patchée et renommez-là de :

**Pokemon Blue (patched).gb** 
en 
**Pokemon_Version_Violette.gbc**

# Emulation
## Emulateurs conseillés
- **PC** : [BGB (win64)](https://bgb.bircd.org/downloads.html) est le meilleurs d'entre tous, mGBA marche bien aussi
- **Android** : [GBC.emu](https://github.com/Rakashazi/emu-ex-plus-alpha/releases/download/Pre-release/GbcEmu.zip) excellent et gratuit
- **iOS** : [Delta emulator](https://apps.apple.com/us/app/delta-game-emulator/id1048524688) 
- **PSP** : [MasterBoy](https://www.gamebrew.org/wiki/MasterBoy_PSP) mais avec quelques soucis ou [RetroArch 1.10.0](https://buildbot.libretro.com/stable/1.10.0/playstation/psp/RetroArch.7z) (Cette version spécifiquement !) : core Gambatte mais ne gère pas le fast forward
- **R36S** : il faut changer de coeur GBA (paramètres RetroArch) pour pouvoir sauvegarder
## Emulateurs déconseillés
- Goomba, Visual Boy Advance, and VBA-M
## Configuration BGB
**Ajouter l'avance rapide** : Clic droit -> Options -> Joypad -> cochez "configure extra buttons" -> "configure keyboard/game controller" selon que vous jouez au clavier ou à la manette -> "fast forward"
## Configuration GBC.emu
- Dans **Options** -> **Video**, désactivez "Image Interpolation" et activez "Saturated GBG Colors"
- En jeu, activez les Gamma dans les options supplémentaires

# Messages d'erreur dans le menu principal
Des tests sont effectués au lancement du jeu pour voir si votre émulateur possède bien toutes les caractéristiques requises pour faire tourner le jeu de manière optimale. 
Si vous voyez ces messages, vous n'aurez pas nécessairement de problème mais des petits soucis peuvent arriver et je ne pourrai rien y faire malheureusement.

# Cable Link
Toutes les fonctionnalités de duel et d'échange ont été conservées, il suffit d'être en lan pour échanger et faire des duels entre vous comme à l'époque ! 

## Logiciel de lan
Pour mettre en place une lan, il faut un logiciel le simulant sur internet. Certains d'entre vous connaissent surement **Hamachi** mais je le déconseille maintenant.
Il existe d'autres alternatives comme :
- [Zerotier](https://accounts.zerotier.com/realms/zerotier/protocol/openid-connect/auth?client_id=zt-central&redirect_uri=https%3A%2F%2Fmy.zerotier.com%2Fauth%2Fcallback&response_type=code&scope=openid+profile+email+offline_access&state=26feb68912d14c69828966a488a00d63&code_challenge=glrenD1zX0M-TtKJNz9BMwlw2FVcJUamJDAWi6dY9u0&code_challenge_method=S256&response_mode=query) : gratuit jusqu'à 10 utilisateurs et très stable
- [Radmin VPN](https://www.radmin-vpn.com/) : gratuit aussi mais seulement pour Windows

## Configuration BGB
- En jeu sur BGB, faites **Clic-droit** -> **Link** -> **Listen** -> **OK** 
- Pendant ce temps l'autre joueur doit faire :  **Clic-droit** -> **Link** -> **Connect** -> **OK** 
- Normalement vous devriez être connecté avec succès et pourrez utiliser le **Club Link**