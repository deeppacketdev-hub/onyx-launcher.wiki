# 🤝 Friends and Multiplayer

**Onyx Friends (beta)** lets you see which friends are online, what they are playing and join their singleplayer worlds with one click. No port forwarding, no server, no extra software.

## Turning it on

Friends is off by default.

1. Open **Settings** and turn on **Onyx Friends**.
2. **Friends** appears in the sidebar.
3. Create an Onyx Friends account with **Register** (username and password), or **Log In** if you already have one.

The Onyx Friends account is separate from your Minecraft account.

## Adding friends

1. Open **Friends** and click **Add Friend**.
2. Search for your friend's Onyx Friends username and click **Send Request**.
3. Your friend accepts it under **Requests**.

Don't want to be seen? Switch to **Invisible**.

## Hosting a world

1. Start a singleplayer world.
2. Press **Esc** and choose **Open to LAN**.
3. Onyx notices it automatically and your friends get a **Join World** button.

## Joining a friend

1. Click **Join World** next to your friend.
2. Pick the instance to play with. Onyx launches the game and puts you into the world.

If your game is already running, the world appears under **Multiplayer > LAN worlds**.

> [!IMPORTANT]
> You and your friend need the **same Minecraft version**. If the versions differ, Onyx warns you and offers **Join anyway**, which only works if the server side allows it (for example with ViaVersion).

## How the connection works

Onyx tries the fastest route first and falls back if it doesn't work:

| Route | When it is used |
|---|---|
| **Local Network (LAN)** | You are on the same network |
| **Direct (UPnP)** / **Direct P2P** | Your router allows a direct connection |
| **Server Relay** | Nothing else works, traffic goes through the Onyx server |

The relay always works but can be slower. Turning on **UPnP** in your router usually gives you a direct connection.

Friends works between macOS and Linux players too.

## Problems?

See [Troubleshooting > Friends](Troubleshooting#friends-and-multiplayer).

---

**Next:** [🗺️ Worlds and Screenshots](Worlds-and-Screenshots)
