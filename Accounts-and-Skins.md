# 👤 Accounts and Wardrobe

Onyx supports three kinds of accounts. You can add as many as you like and switch between them from the account menu in the top-right corner.

| | Microsoft | Ely.by | Offline |
|---|:-:|:-:|:-:|
| Needs a bought copy of Minecraft | ✅ | | |
| Official servers that need a licence (Hypixel and others) | ✅ | | |
| Servers that allow non-licensed players | ✅ | ✅ | ✅ |
| Singleplayer and LAN | ✅ | ✅ | ✅ |
| Skins in game | Your official skin | Your Ely.by skin | From the Onyx skin library |

## Microsoft

1. Open the account menu and choose **Add Microsoft Account**.
2. Sign in to your Microsoft account in the window that opens.
3. Your username and skin load automatically.

The account must own **Minecraft: Java Edition** and have an Xbox profile. See [Troubleshooting](Troubleshooting#account-problems) if sign-in fails.

## Ely.by

[Ely.by](https://ely.by) is a free account service with its own skins and capes.

1. Choose **Add Ely.by Account** and sign in with your Ely.by login.
2. On launch, Onyx loads the Ely.by skin engine (authlib-injector) for you. It works on vanilla and on every mod loader, no mod needed.

You can change your Ely.by skin in the [Wardrobe](#-wardrobe) or on the Ely.by website.

## Offline

Choose **Add Offline Account** and type a nickname: 3 to 16 characters, Latin letters, digits and `_`. Offline accounts work in singleplayer, on LAN and on servers that allow non-licensed players.

## Where your sign-in is stored

Sign-in tokens are kept in the **macOS Keychain** or the **Linux keyring**, never in plain files. Removing an account also removes its skins from Onyx.

---

## 👕 Wardrobe

The **Wardrobe** replaces the old **Skins** section. Your library is on one side and your character is on a 3D stage on the other: drag to turn it, double-click to reset the view. Every change saves right away.

<img src="https://raw.githubusercontent.com/deeppacketdev-hub/onyx-launcher/main/screenshots/macos/skins.webp" width="820" alt="Skins in the Wardrobe" />

### Skins

Click **Add** to add a skin by nickname, UUID or PNG file, then click a skin to wear it. **Arms** switches between **Classic** and **Slim**.

| Account | Where the skin changes |
|---|---|
| **Microsoft** | In your official Minecraft profile, so every player sees it. On a server, rejoin to show the new skin |
| **Ely.by** | In your Ely.by profile |
| **Offline** | In Onyx. See [Offline skins in game](#offline-skins-in-game) |

Capes from your Microsoft account are in **Accessories > Capes**. The one you pick is switched on in your Minecraft profile.

### Accessories and looks

<img src="https://raw.githubusercontent.com/deeppacketdev-hub/onyx-launcher/main/screenshots/macos/wardrobe.webp" width="820" alt="Trying on a set in the Wardrobe" />

- **Accessories** has tabs for **Looks**, **Head**, **Clothing**, **Back**, **Capes** and **Badges**.
- In **Looks**, click a set to try it on, then **Wear all** to put it on. **None** takes everything off.
- Accessories belong to your Onyx account, the same one you use for [Friends](Friends-and-Multiplayer). Sign in once to use them.
- In game they are shown by our mod, [Onyx Facets](https://github.com/deeppacketdev-hub/onyx-facets-releases). Onyx installs it for you.

### Offline skins in game

Offline skins are shown in game through the **CustomSkinLoader** mod. Onyx adds it for you to **Fabric** and **Forge** instances (setting: **Download skin mod automatically**, on by default).

> [!IMPORTANT]
> Vanilla instances can't show custom skins for offline accounts. Use a Fabric or Forge instance.

> [!TIP]
> Some skins are drawn upside down on purpose. They only stand on their head for the nicknames **Dinnerbone** or **Grumm**.

---

**Next:** [🌍 Servers](Servers)
