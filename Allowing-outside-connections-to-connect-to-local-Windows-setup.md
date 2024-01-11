_The following info is for those with BedrockConnect instances made using the YouTube tutorial on hosting a local instance (https://www.youtube.com/watch?v=AW5X7-qnvLk), and are interested in setting it so connections outside of your network are able to connect to it._

_The info below is a general run-down of how this setup would work. You may need to perform your own research on certain steps as it is dependent on your type of router. (such as for port forwarding or NAT loopback)_

How to make your instance public:

- Port forward ports 53 and 19132 on your router/network
- Referencing back to the original video, when reaching the prompt "Which IP should be used for the DNS records:" when launching BedrockConnect, enter your PUBLIC IP address (https://whatismyipaddress.com/) instead of a local/internal IPv4 address

Once both the above steps are done and the DNS software + BedrockConnect is running, and if all steps were followed correctly, your friends or any outside connections should then be able to set their game console's DNS to your public IP address, and connect through the usual method.

If you are also planning to use this for your own personal use inside the same network (if your game console and BedrockConnect setup is on the same network), keep reading below.

### Making it so local/LAN devices can still connect

If your router supports NAT loopback (devices on LAN can access another machine on the LAN via the external IP address), then it shouldn't be an issue, and you should be able to connect as usual. If you try connecting to your BedrockConnect instance using the DNS method, and with the public IP address set in the previous step stated before, and it works, then most likely NAT loopback is enabled and you're good to go.

If you aren't able to connect from a device on the same network, but your friends outside of your network are able to, NAT loopback might not be enabled or possible on your router. In which case you have a couple of options:

- If you're on Xbox/PS, try connecting through LAN instead of the DNS method (While in the Minecraft menu, go to the "Friends" tab, and the server-list server should be showing under LAN servers and available to join)
- Google to see if it's possible to enable NAT loopback on your router

**The two solutions below may be more advanced**

- Or, if you have a second Windows machine laying around, you can try hosting a second BedrockConnect setup on that device. Have one BedrockConnect setup use the public IP address that your friends will use during the "Which IP should be used for the DNS records:" step, and the other uses your internal IP address that you can use on your network.
- Or, if all options above aren't possible, you can try the following (experimental) solution (Might not work 100% consistently): 

  Regenerate the ```bc_dns.conf``` during the BedrockConnect launch step, using the local/internal IP address, copy and paste this file to a different location (to avoid it being overwritten), and open the file in a text editor. For each domain in this file, duplicate the line, but set it to your public IP address. 

  Example (For the example, 3.3.3.3 is internal, and 99.99.99.99 is external):
  
  Before:
  ```
  <?xml version="1.0" encoding="utf-8"?>
  <DNSMasqConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <DNSMasqEntries>
      <DNSMasqHost name="hivebedrock.network" a="3.3.3.3" />
      <DNSMasqHost name="mco.mineplex.com" a="3.3.3.3" />
      <DNSMasqHost name="play.mineplex.com" a="3.3.3.3" />
      <DNSMasqHost name="play.inpvp.net" a="3.3.3.3" />
      <DNSMasqHost name="mco.lbsg.net" a="3.3.3.3" />
      <DNSMasqHost name="play.lbsg.net" a="3.3.3.3" />
      <DNSMasqHost name="mco.cubecraft.net" a="3.3.3.3" />
      <DNSMasqHost name="play.galaxite.net" a="3.3.3.3" />
    </DNSMasqEntries>
  </DNSMasqConfig>
  ```
  
  After:
  ```
   <?xml version="1.0" encoding="utf-8"?>
    <DNSMasqConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <DNSMasqEntries>
        <DNSMasqHost name="hivebedrock.network" a="3.3.3.3" />
        <DNSMasqHost name="hivebedrock.network" a="99.99.99.99" />
        <DNSMasqHost name="mco.mineplex.com" a="3.3.3.3" />
        <DNSMasqHost name="mco.mineplex.com" a="99.99.99.99" />
        <DNSMasqHost name="play.mineplex.com" a="3.3.3.3" />
        <DNSMasqHost name="play.mineplex.com" a="99.99.99.99" />
        <DNSMasqHost name="play.inpvp.net" a="3.3.3.3" />
        <DNSMasqHost name="play.inpvp.net" a="99.99.99.99" />
        <DNSMasqHost name="mco.lbsg.net" a="3.3.3.3" />
        <DNSMasqHost name="mco.lbsg.net" a="99.99.99.99" />
        <DNSMasqHost name="play.lbsg.net" a="3.3.3.3" />
        <DNSMasqHost name="play.lbsg.net" a="99.99.99.99" />
        <DNSMasqHost name="mco.cubecraft.net" a="3.3.3.3" />
        <DNSMasqHost name="mco.cubecraft.net" a="99.99.99.99" />
        <DNSMasqHost name="play.galaxite.net" a="3.3.3.3" />
        <DNSMasqHost name="play.galaxite.net" a="99.99.99.99" />
      </DNSMasqEntries>
    </DNSMasqConfig>
  ```
  
  Once that is done for all the domains, save the file, and load that file into mod0Umleitung when clicking "Load Ruleset". Ideally, this should serve both IP addresses, and the game console will try both. I've tried this on Nintendo Switch, and it appears to work, but I cannot guarantee it works on everything.
