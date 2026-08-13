<p align="center">
  <img src="assets/logo.svg" alt="META Scripts" height="56">
</p>

<h1 align="center">META Craft</h1>

<p align="center"><i>Shared, persistent crafting queues per station — FiveM ESX Legacy</i></p>

<p align="center">
  <a href="https://metamoh.tebex.io"><b>🛒 Buy</b></a> ·
  <a href="https://metamoh.fr/script-rp/"><b>🌐 Store</b></a> ·
  <a href="https://discord.gg/KQ5k594AGQ"><b>💬 Support Discord</b></a> ·
  <a href="https://www.youtube.com/@MetaScripts-esx"><b>▶️ Video demo</b></a>
</p>

<p align="center"><a href="README.md">🇫🇷 Français</a> · 🇬🇧 <b>English</b></p>

---

One **shared, persistent production queue** per bench. Players stack their orders, the station crafts one at a time, and production keeps running even after the player disconnects.

![META Craft](assets/craft-1.jpg)
*The bench: recipes on the left, the shared order queue on the right. Green orders are ready to collect.*

## What it does

- **One shared FIFO queue per station** — not an individual menu. Employees see each other's orders and split the work.
- **SQL persistence**: server restart or disconnect, production survives. A cook queues 10 burgers, logs off, a colleague collects them.
- **Collected at the bench** by any authorised player, with a server-side distance check.
- **Unlimited stations and recipes**, ox_target zones or native marker + [E], your choice.
- **Society-funded recipes** (esx_addonaccount), refunded on cancel.
- **7 UI themes**, configurable per station.

![META Craft](assets/craft-2.jpg)
*Orders fill the free slots; the station crafts one at a time, in order.*

## Requirements

ESX Legacy · ox_lib · oxmysql — *optional:* ox_target, ox_inventory, esx_addonaccount

## Installation

1. Drop the resource folder into `resources/`
2. Add `ensure <resource>` to your `server.cfg`, after its dependencies
3. Import the SQL file if there is one — tables are also created automatically on start
4. Open `config.lua`: it is the only file you need to edit

A full install guide **in English and French** ships with the resource.

## Support

A dedicated channel on the **[Meta Scripts Discord](https://discord.gg/KQ5k594AGQ)**, with a ticket system for installation issues.

For anything else (pre-sale questions, invoices, partnerships): **[metamoh@outlook.fr](mailto:metamoh@outlook.fr)**.

---

> **This repository contains no code.** It is a product sheet you can read before buying.
> The resource is delivered through **Tebex** and the official **Cfx.re Asset Escrow**,
> straight to your keymaster account.

<p align="center">
  <a href="https://metamoh.tebex.io">🛒 Buy</a> ·
  <a href="https://metamoh.fr/script-rp/">🌐 Store</a> ·
  <a href="https://discord.gg/KQ5k594AGQ">💬 Support Discord</a> ·
  <a href="https://github.com/Meta-Scripts/meta-scripts">All resources</a> ·
  <a href="mailto:metamoh@outlook.fr">metamoh@outlook.fr</a>
</p>
