<p align="center">
  <img src="assets/logo.svg" alt="META Scripts" height="56">
</p>

<h1 align="center">META Craft</h1>

<p align="center"><i>File de fabrication partagée et persistante par station — FiveM ESX Legacy</i></p>

<p align="center">
  <a href="https://metamoh.tebex.io"><b>🛒 Acheter</b></a> ·
  <a href="https://metamoh.fr/script-rp/"><b>🌐 La boutique</b></a> ·
  <a href="https://discord.gg/KQ5k594AGQ"><b>💬 Discord support</b></a> ·
  <a href="https://www.youtube.com/@MetaScripts-esx"><b>▶️ Démo vidéo</b></a>
</p>

<p align="center">🇫🇷 <b>Français</b> · <a href="README.en.md">🇬🇧 English</a></p>

---

Une file de production **partagée et persistante** par établi. Les joueurs empilent leurs commandes, la station fabrique un ordre à la fois, et la production continue même quand le joueur se déconnecte.

![META Craft](assets/craft-1.jpg)
*Le plan de travail : fiches techniques à gauche, file d'ordres commune à droite. Les ordres verts sont prêts à être récupérés.*

## Ce que ça fait

- **Une file partagée par station**, en FIFO — pas un menu individuel. Les employés voient les ordres des autres et se répartissent le travail.
- **Persistance SQL** : restart serveur ou déconnexion, la production survit. Un cuisinier lance 10 burgers, se déconnecte, un collègue les récupère.
- **Récupération à l'établi** par n'importe quel joueur autorisé, avec vérification de distance côté serveur.
- **Stations et recettes illimitées**, interaction ox_target ou marker natif + [E], au choix.
- **Recettes financées par la société** (esx_addonaccount), remboursées à l'annulation.
- **7 thèmes d'interface**, réglables station par station.

![META Craft](assets/craft-2.jpg)
*Les commandes s'empilent dans les emplacements libres ; la station en fabrique une à la fois.*

## Prérequis

ESX Legacy · ox_lib · oxmysql — *facultatif :* ox_target, ox_inventory, esx_addonaccount

## Installation

1. Dépose le dossier de la ressource dans `resources/`
2. Ajoute `ensure <ressource>` dans ton `server.cfg`, après ses dépendances
3. Importe le SQL s'il y en a un — les tables sont aussi créées automatiquement au démarrage
4. Ouvre `config.lua` : c'est le seul fichier à éditer

Guide d'installation complet **en français et en anglais** livré avec la ressource.

## Support

Un salon dédié sur le **[Discord Meta Scripts](https://discord.gg/KQ5k594AGQ)**, avec un système de tickets pour les problèmes d'installation.

Pour toute autre demande (question avant achat, facture, partenariat) : **[metamoh@outlook.fr](mailto:metamoh@outlook.fr)**.

---

> **Ce dépôt ne contient pas de code.** Il sert de fiche produit consultable avant l'achat.
> La ressource est livrée par **Tebex** et l'**Asset Escrow officiel Cfx.re**, directement sur
> ton compte keymaster.

<p align="center">
  <a href="https://metamoh.tebex.io">🛒 Acheter</a> ·
  <a href="https://metamoh.fr/script-rp/">🌐 La boutique</a> ·
  <a href="https://discord.gg/KQ5k594AGQ">💬 Discord support</a> ·
  <a href="https://github.com/Meta-Scripts/meta-scripts">Toutes les ressources</a> ·
  <a href="mailto:metamoh@outlook.fr">metamoh@outlook.fr</a>
</p>
