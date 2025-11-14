# ❗ Connection Issues
I can't connect to the Hub with the modpack

Possible error message: "You are not logged into your Minecraft account…"

Unfortunately, this is a known issue. If you are using our Modpack, follow these steps:

- Fix (Modpack Users)

- After the modpack is installed, click the three dots next to the Play button.

- Select Profile Options.

- Scroll down to Additional Arguments.

- Add the following line exactly as shown: `-Djava.net.preferIPv4Stack=true` (The leading dash must be included.)

- Click Done, then try launching the modpack again.
<img width="463" height="548" alt="Screenshot (657)" src="https://github.com/user-attachments/assets/8938d719-85a3-43a7-a274-bafc79aba491" />

### Fix (Manual Install Users)

If you installed mods manually:

- Open the installation/profile in your launcher.

- Click More Options.

- Under JVM Arguments, add: `-Djava.net.preferIPv4Stack=true` (The leading dash must be included.)

<img width="576" height="686" alt="image" src="https://github.com/user-attachments/assets/fdca4e2d-6c43-45f7-9f8a-811d148e9bee" />


# 🐛 Other Known Issues

`/sit` places the player slightly too low. A minor visual bug — purely cosmetic.

### Editing Signs

- Signs that contain colour codes cannot be edited.
- You must break and replace the sign to edit it.

### Shadow Glitch (Manual Install Only)

Some players may see shadow artifacts on models.

Fix:
Edit your forge-client.toml file and change this setting:

`#EXPERIMENTAL: Enable the Forge block rendering pipeline - fixes the lighting of custom models.
experimentalForgeLightPipelineEnabled = true`

### Breaking Heads as an Untrusted Player

If an untrusted player tries to break a placed head, it may appear as a Steve head for them only.
This is visual only — relogging fixes it.

### /menu in Resource World / Nether

The `/menu` command does not function in these worlds because claiming is disabled there.
It links to claimblock info, which only works in the Overworld.

### Fog Visual Issue (Whiteout Effect)

During testing we encountered extreme fog effects, especially in the Nether & End.
To address this, we included the NoFog mod in the modpack.

If you prefer the fog, or have issues with shaders:

You can disable NoFog:

- Open CurseForge

- Click the modpack → Contents

- Click the toggle under Active (should become greyed out)

- Only the following are safe to disable (client-side only mods):
NoFog, Sound Physics Remastered, Ambient Environment, EntityCulling, NotEnoughAnimations, Presence Footsteps


### 🧾 Netted Mob Data Issue

We have identified the cause of occasional data loss when using nets to capture mobs.
This is due to a bug in the server software we are required to use.
The developers have been notified, but there is currently no ETA for a fix.

Until then, please take extra care when using nets.

Recommended Temporary Workarounds

✔ Use Shift-Click: Shift-clicking when capturing or moving netted mobs appears to greatly reduce data loss.

✔ Use Capture Cages (Recommended): Capture Cages will soon be available in the Server Item Shop, and we strongly recommend using these instead of nets for now.

## ⚠️ If You Choose to Use Nets

To help staff restore your mob if data is lost:

- Take a screenshot of the mob details shown when hovering over the net
(e.g., variant, gender, etc.).

- Keep the screenshot — staff will need it for verification.

- Report the issue to staff.

- Staff will collect the broken net and provide a replacement mob.

We sincerely apologize for the inconvenience and appreciate your patience while we wait for the official fix.


