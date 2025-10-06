**I can't connect to the Hub with the modpack (Possible error message: You are not logged into your Minecraft account.....)**

Unfortunately we are aware of this issue, if you are using our Modpack please do the following:
- Once the modpack is installed click the 3 dots next to the 'play' button.
- Then select 'Profile Options' and scroll down to 'Additional Arguments' and enter the following in that section:

  **-Djava.net.preferIPv4Stack=true** (must include the - at the start)
- Click Done then you should be good to Play!
<img width="463" height="548" alt="Screenshot (657)" src="https://github.com/user-attachments/assets/8938d719-85a3-43a7-a274-bafc79aba491" />


**For those that add the mods manually you will need to do this.**
- Just click the "more options" drop down when creating or editing the the installation/profile.
- Then add the following as shown in the picture **-Djava.net.preferIPv4Stack=true** (must include the - at the start)

<img width="576" height="686" alt="image" src="https://github.com/user-attachments/assets/fdca4e2d-6c43-45f7-9f8a-811d148e9bee" />


**Other Known Issues**
- /sit sometimes places the player a few pixels too low.

- Editing Signs - Unable to edit signs that have used the colour codes, needs to be broken and placed again.

- A couple of item recipes aren't working in Zawa Essentials, has been reported to dev.

- For those that add the mods manually you may notice a visual glitch with certain models (shadows on them) to fix go to your forge-client.toml and make this setting true instead of false.

    #EXPERIMENTAL: Enable the Forge block rendering pipeline - fixes the lighting of custom models.
    experimentalForgeLightPipelineEnabled = true

- If untrusted player tries to break placed head it turns into a steve head but only for them (visual glitch) relog fixes it.
- /menu doesn't work in Resource and Nether as claims are disabled (it links to it to show your claimblocks).
- Chest shops are currently disabled due to a issue that caused the server to crash. We wil try to fix or we may need to replace.
- Vote Party is currently not working, working on it. Voting still works.

- We experienced a bit of a fog white out during testing, this made seeing in the Nether and the End very difficult. To help with this we have added a 'NoFog' mod to the modpack. If you prefer to have the fog or if there are any issues with shaders or anything you can disable the mod in Curseforge by clicking the modpack then contents and click the button under active _(picture is showing the old modpack and is just for showing how to disable a mod)_.

**This can only be done for client side only mods.(i.e: NoFog, Sound Physics Remastered, Ambient Environment, EntityCulling, NotEnoughAnimations, Presence Footsteps**

<img width="650" height="345" alt="Screenshot (649)" src="https://github.com/user-attachments/assets/b43f5d70-d32d-4485-b6f2-72b2f20b8ea5" />

# **NETTED MOB DATA ISSUE**

We have identified the cause of the issue where netted mobs occasionally lose their data. Unfortunately, this is due to a bug in the server software we are required to use. The developers have been informed, but there is currently no timeline for a fix.

In the meantime, please take extra caution when handling nets and potentially other items (although we have not yet received reports of issues with other items):
- Use shift-click whenever possible to reduce the risk of data loss.
- Capture Cages will soon be available in the Server Item Shop, and we strongly recommend using these instead of nets for now.

If you choose to use a net going forward:
- Take a screenshot of the mob details (the information shown when you hover over the net: variant, gender, etc.).
- Keep this screenshot, as it will be required for Staff to replace the mob if its data is wiped.
- Report the issue to Staff, who will collect the “broken” net and provide a replacement mob.

We apologize for the inconvenience and appreciate your patience while we await an official fix from the developers.

Thank you for your understanding.




