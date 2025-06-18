
***



## _**If BedrockConnect is not working, try following tips listed on this page**_

### _- [General Issues](https://github.com/Pugmatt/BedrockConnect/wiki/Troubleshooting#general-issues)_
### _- 📟 [DNS Method Issues](https://github.com/Pugmatt/BedrockConnect/wiki/Troubleshooting#-dns-method-issues)_
### _- 👥 ["Add Friend" Method Issues](https://github.com/Pugmatt/BedrockConnect/wiki/Troubleshooting#-add-friend-method-issues)_



***


# General issues
- [I'm able to get on the BedrockConnect serverlist, but retrieving a "Can't connect to world"/"Unable to connect to world" when joining a server](#im-able-to-get-on-the-bedrockconnect-serverlist-but-retrieving-a-cant-connect-to-worldunable-to-connect-to-world-when-joining-a-server)
- [I'm having lag issues or getting disconnected when on or trying to connect to the BedrockConnect serverlist](#im-having-lag-issues-or-getting-disconnected-when-on-or-trying-to-connect-to-the-bedrockconnect-serverlist)
- [When on a beta version of Minecraft, I cannot connect.](#when-on-a-beta-version-of-minecraft-i-cannot-connect)
- [I can't start BedrockConnect on a Linux server that is also running the offical Minecraft Bedrock Server](#i-cant-start-bedrockconnect-on-a-linux-server-that-is-also-running-the-offical-minecraft-bedrock-server)
- [Will I get banned for using this tool?](#will-i-get-banned-for-using-this-tool)

### I'm able to get on the BedrockConnect serverlist, but retrieving a "Can't connect to world"/"Unable to connect to world" when joining a server
- Check if the server you're trying to join is on Java Edition. If so, you will need Geyser/GeyserConnect to join that server: https://www.youtube.com/watch?v=B_oPHl5gz_c
- Check if the server you're trying to connect to is actually online or port forwarded correctly.

### I'm having lag issues or getting disconnected when on or trying to connect to the BedrockConnect serverlist

If you're experiencing lag, or getting disconnected from the server often, the BedrockConnect serverlist server might be under heavy traffic at the time or is having trouble because of your location. In this case, you can try connecting to one of the other serverlist servers hosted by the community: https://github.com/Pugmatt/BedrockConnect#publicly-available-bedrockconnect-instances

If you're still experiencing issues, you can try hosting a local instance of BedrockConnect:

PC: https://www.youtube.com/watch?v=AW5X7-qnvLk

Android (PS4/PS5/Xbox Only): https://www.youtube.com/watch?v=ND_VFaAXC8M

iPhone (PS4/PS5/Xbox Only): https://www.youtube.com/watch?v=y2X_hhrsSAk

### When on a beta/preview version of Minecraft, I cannot connect.

Beta and Preview versions are currently not supported. The library BedrockConnect uses for protocol does not actively support beta versions, as these versions are prone to change quickly before the Protocol code can be updated. To ensure things stay stable, we only release updates for release versions.


### I can't start BedrockConnect on a Linux server that is also running the official Minecraft Bedrock Server

For BedrockConnect to work correctly with any consoles, it needs to run on the default UDP/IP ports of the Bedrock Server, which are 19132 for IPv4 and 19133 for IPv6.

Since around August 2019 (Server version 1.14.32.1), the Minecraft Bedrock Server software opens these ports, even though the `server.properties` file configures different ports.

This conflict prevents either Server (Bedrock Server or BedrockConnect) that is started later to not work at all.

This is not an error of BedrockConnect but from the Minecraft Bedrock Server, that is bug-tracked at [Mojang's Jira](https://bugs.mojang.com/browse/BDS-3989). Watch that issue to get updates on what happens there.

While this bug is unresolved, there is NO way to run BedrockConnect on any server that has an actively running instance of the Minecraft Bedrock Server.


### Will I get banned for using this tool?

This is an unofficial tool used to bypass an unsupported feature on Microsoft/Mojang's end. Use this tool at your own risk. Hundreds of thousands of players have used this service, and there haven't been any reported scenarios about anyone getting banned or systems getting bricked. That being said, nothing is guaranteed about what companies are going to do in the future, and we don't have this kind of knowledge. So use at your own risk and own discretion.

# 📟 DNS Method issues

**_NOTE: If you are currently using the DNS method and can't get it working, we also have the ["Add Friend" method](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#add-friend-method)_**
Or if you'd prefer to continue using the DNS method, read on:

- [Joining the Featured Servers still directs to the actual servers and not the serverlist...](#joining-the-featured-servers-still-directs-to-the-actual-servers-and-not-the-serverlist)
- [It shows "Coming Soon" in the servers tab](#it-shows-coming-soon-in-the-servers-tab)
- [The internet on my console is not working at all now...](#the-internet-on-my-console-is-not-working-at-all-now)
- [I'm having connection issues on PS4/PS5](https://github.com/Pugmatt/BedrockConnect/wiki/Troubleshooting#im-having-connection-issues-on-ps4ps5)
- [I'm having issues on the Hive connecting to other regions](#im-having-issues-on-the-hive-connecting-to-other-regions)
- [Will I get banned for using this tool?](#will-i-get-banned-for-using-this-tool)

### Joining the Featured Servers still directs to the actual servers and not the serverlist...

- Make sure you are not connecting to "CubeCraft" in order to enter the serverlist. The redirection for this server was recently removed from the DNS, so you will need to try connecting to one of the other featured servers in order to connect.
- Check if your current connected network still has the DNS settings set to the BedrockConnect IP
- Check if the DNS is 100% correct
- Try reloading the featured server list a couple of times, as Minecraft itself can glitch when trying to load the featured server list. In Minecraft, hit B until your back to the main screen, then go back to servers. This will reload the featured servers tab.
- Restart your game console
- You might have IPv6 enabled on your network, which can cause issues on Xbox and possibly other game consoles, as they don't support custom IPv6 DNS's to be set. You have two options:
  * Disable IPv6 on your router, if possible. Here's a tutorial by jbob3mm that shows how to disable this: https://www.youtube.com/watch?v=3FhBEI55__s
  * Set the DNS directly in your router settings, using 2001:19f0:4009:4126:5400:00ff:fe22:0d52 as the primary, and 2001:4860:4860::8888 as the secondary (or any other popular DNS that supports IPv6 for the secondary)
- Your network might be blocking the DNS. In which case, you can try setting the DNS directly in your router's settings. Where to set this would depend on what brand of router you have. (e.g. Netgear, TP-Link, etc) You can try googling "_[your router brand here]_ router how to set dns in router settings"

If you're still having issues, you can also try one of the other hosted BedrockConnect instances: https://github.com/Pugmatt/BedrockConnect#publicly-available-bedrockconnect-instances

### It shows "Coming Soon" in the servers tab

This is a Minecraft game bug, usually on the Switch version.

You can try the following to fix it:

- Signing out of your Microsoft account ingame, and signing back in.
- You can also try reloading the "Servers" tab by hitting B (when in the "Servers" tab) until you're back to the main screen, then go back to servers, and try that a couple of times until it hopefully works.
- Restarting the game

### The internet on my console is not working at all now...

If the internet on the device appears to not be connecting at all, try changing your secondary DNS to another public DNS, such as one of the following:
- 1.1.1.1
- 1.0.0.1
- 8.8.4.4
- 8.8.8.8

### I'm having connection issues on PS4/PS5

The main DNS 104.238.130.180 seems to have trouble on PS4/PS5. In this case, you can try setting the primary DNS address to 45.55.68.52, or one of the other serverlist servers hosted by the community: https://github.com/Pugmatt/BedrockConnect#publicly-available-bedrockconnect-instances

### I'm having issues on the Hive connecting to other regions

You may notice that when joining the Hive through BedrockConnect, it will connect you to a server region of the Hive that is not your own. Unfortunately, we can't do anything really about it initially connecting to the different region, due to how the connection to the server works for featured servers on BedrockConnect (Grabs the IP address from the featured server's IP domain on the BedrockConnect host server's end) But, there are solutions to connect to the other regions:

- (Only available on some BedrockConnect DNS instances) When in the Hive hub, closely behind where you spawn you should see a "Region Selector". From here you can select the region you want to connect to
  - If you would like to have the above solution working on your self-hosted instance, please follow [this guide from the wiki](https://github.com/Pugmatt/BedrockConnect/wiki/Other-Guides#fix-region-selector-on-the-hive-on-self-hosted-instance)
- Or, while on the BedrockConnect serverlist, you can add the specific region version of the Hive to your server list. The following should work as of writing this:
  - hivebedrock.us (U.S.)
  - sg.hivebedrock.network (Asia)
  - fr.hivebedrock.network (Europe)

# 👥 "Add Friend" Method issues

### Bot is online and doesn't appear full, but hasn't added me in 5+ minutes
The bot may be under heavy load and taking longer than usual to communicate with Microsoft's servers. If the issue persists, try an another bot gamer tag like BCMain1 or any others listed under the [community-hosted instances](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#community-hosted-instances), or use the [DNS method](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#dns-method) instead.

### Bot appears to be removing my follow or rejecting my friend request
If this occurs, this means the bot is currently rate limited byMicrosoft's servers for an extended period of time due to too many friend adds for one day. Unfortunately there isn't really a fix for this and the rate limit can last a few hours, so if this occurs then try an another bot gamer tag like BCMain1 or any others listed under the [community-hosted instances](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#community-hosted-instances), or use the [DNS method](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#dns-method) instead.

### "Join" option does not appear to be showing in Friend's menu
The friend menu in Minecraft can be a bit buggy, and the 'Join' button may not show immediately. If it does not show after having the Friends menu open after a few minutes, try going back to the Minecraft main menu and then back to 'Play' a few times to see if it shows up under the friends list. If issue still persists, the bot may be experiencing temporary issues connecting to Microsoft's servers. (In which case you can try another bot gamer tag like BCMain1 or any others listed under the [community-hosted instances](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#community-hosted-instances), or use the [DNS method](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#dns-method) instead)

### Bot appears to be offline
The bot may be experiencing issues connecting to Microsoft's servers at the moment. Even if the bot shows as offline under the 'Friends' menu, try selecting the profile under the 'Friends' menu and see if there's a 'Join Game' button on the full profile page. (Sometimes it can appear there even if the bot is incorrectly labeled offline) If the bot is not joinable and the issue persist, try an another bot gamer tag like BCMain1 or any others listed under the [community-hosted instances](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#community-hosted-instances), or use the [DNS method](https://github.com/Pugmatt/BedrockConnect?tab=readme-ov-file#dns-method) instead.
