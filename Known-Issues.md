**I can't connect to the server with the modpack (Possible error message: You are not logged into your Minecraft account.....)**

Unfortunately we are aware of this issue and have not been able to find a fix for it, currently the only way to stop this is by disabling IPv6 in your Network Settings:
- Search for Network Connections (can be found in Control Panel\Network and Internet\Network Connections)
- Then right click your active connection and select properties
- Then uncheck the box next to 'internet protocol version 6 (TCP/IPv6)'

This should have zero impact on anything else you do on your device so can remain unchecked.


![Screenshot (586)](https://github.com/user-attachments/assets/7f54ccbe-a052-4fef-aff2-a6f99dfe495f)


- /sit sometimes places the player a few pixels too low.

- Editing Signs - Unable to edit signs that have used the colour codes, needs to be broken and placed again.

- A couple of item recipes aren't working in Zawa Essentials, has been reported to dev.

- For those that add the mods manually you may notice a visual glitch with certain models (shadows on them) to fix go to your forge-client.toml and make this setting true instead of false.

    #EXPERIMENTAL: Enable the Forge block rendering pipeline - fixes the lighting of custom models.
    experimentalForgeLightPipelineEnabled = true

- If untrusted player tries to break placed head it turns into a steve head but only for them (visual glitch) relog fixes it.

- We experienced a bit of a fog white out during testing, this made seeing in the Nether and the End very difficult. To help with this we have added a 'NoFog' mod to the modpack. If you prefer to have the fog or if there are any issues with shaders or anything you can disable the mod in Curseforge by clicking the modpack then contents and click the button under active _(picture is showing the old modpack and is just for showing how to disable a mod)_.

**This can only be done for client side mods.**

<img width="650" height="345" alt="Screenshot (649)" src="https://github.com/user-attachments/assets/b43f5d70-d32d-4485-b6f2-72b2f20b8ea5" />




