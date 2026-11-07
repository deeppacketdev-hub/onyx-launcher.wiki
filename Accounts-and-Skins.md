# 👤 Accounts and Skins

Onyx supports three kinds of accounts. You can add as many as you like and switch between them from the account menu in the top-right corner.

| | Microsoft | Ely.by | Offline |
|---|:-:|:-:|:-:|
| Needs a bought copy of Minecraft | ✅ | | |
| Official servers that need a licence (Hypixel and others) | ✅ | | |
| Servers that allow non-licensed players | ✅ | ✅ | ✅ |
| Singleplayer and LAN | ✅ | ✅ | ✅ |
| Skins in game | Your official skin | Set on ely.by | From the Onyx skin library |

## Microsoft

1. Open the account menu and choose **Add Microsoft Account**.
2. Sign in to your Microsoft account in the window that opens.
3. Your username and skin load automatically.

The account must own **Minecraft: Java Edition** and have an Xbox profile. See [Troubleshooting](Troubleshooting#account-problems) if sign-in fails.

## Ely.by

[Ely.by](https://ely.by) is a free account service with its own skins and capes.

1. Choose **Add Ely.by Account** and sign in with your Ely.by login.
2. On launch, Onyx loads the Ely.by skin engine (authlib-injector) for you. It works on vanilla and on every mod loader, no mod needed.

Ely.by skins are set on the Ely.by website: use **Skin Catalog** or **Open Ely.by Cabinet** in Onyx.

## Offline

Choose **Add Offline Account** and type a nickname: 3 to 16 characters, Latin letters, digits and `_`. Offline accounts work in singleplayer, on LAN and on servers that allow non-licensed players.

## Where your sign-in is stored

Sign-in tokens are kept in the **macOS Keychain** or the **Linux keyring**, never in plain files. Removing an account also removes its skins from Onyx.

---

## 🎨 Skins

<img src="https://raw.githubusercontent.com/deeppacketdev-hub/onyx-launcher/main/screenshots/macos/skins.webp" width="820" alt="Skin browser" />

The **Skins** section lets you:

- **Browse** a large collection of skins and preview each one in **3D**.
- **Search** by nickname, UUID or keyword.
- **Download skin** to save it to **My Library**.
- **Import Skin** from a PNG file, or drag a PNG onto the window.
- **Fetch my skin** to grab the skin bound to a licensed nickname.
- **Apply Skin** to your active offline account, or **Reset skin** to go back to the default.

### Offline skins in game

Offline skins are shown in game through the **CustomSkinLoader** mod. Onyx adds it for you to **Fabric** and **Forge** instances (setting: **Download skin mod automatically**, on by default).

> [!IMPORTANT]
> Vanilla instances can't show custom skins for offline accounts. Use a Fabric or Forge instance.

> [!TIP]
> Some skins are drawn upside down on purpose. They only stand on their head for the nicknames **Dinnerbone** or **Grumm**.

---

**Next:** [🌍 Servers](Servers)
