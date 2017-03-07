## # HOW TO CONFIGURE QUASAR AND WINDOWS FOR A VPN SETUP *ADVANCED* SPLIT-TUNNEL

### You will require:  
* OpenVPN client from [OpenVPN site](https://openvpn.net/index.php/open-source/downloads.html)  
* A VPN subscription and your .ovpn file from your VPN provider - you may have to contact support for this  
* Kodi installed and a working Quasar installation that is tested working.  

### Here's an overview of what we're going to do:  
1. Install the OpenVPN client and disable IPV6 on the adapter created
2. Configure the OpenVPN client to connect to your provider using the .ovpn config file you obtained from your provider  
3. Modify the .ovpn file so that OpenVPN does not route traffic over the tunnel by default  
4. Configure Quasar's outgoing and listen interfaces to point to the VPN tunnel by GUID  
5. Test Quasar and our tunnel by adding a magnet link from ipmagnet torrent test tracker and comparing the IP's we get  

### Install OpenVPN client and configure .ovpn:
Download the [OpenVPN client](https://openvpn.net/index.php/open-source/downloads.html)
and install it using the defaults when prompted.

Before going any further, **disable IPV6 on the adapter that OpenVPN created**. You do this by opening Network and Sharing center, and selecting 'Change adapter settings' on the left.  Then select the adapter that says 'TAP-Windows Adapter V9' (which you can rename if you like) right-click and select 'Properties'.  Then uncheck the 'IPV6' item.  Press OK to exit.  
![](https://cloud.githubusercontent.com/assets/6239498/23679358/89ccf842-033c-11e7-82f0-a4bebf1d3528.png)
![](https://cloud.githubusercontent.com/assets/6239498/23679353/89cab280-033c-11e7-9e29-181fafafdb7d.png)


Run the OpenVPN GUI from the shortcut created. 
In the taskbar by the clock, right click the OpenVPN client icon and select 'Import file' then point it to your .ovpn file you received from your paid VPN provider.  If you don't have it, contact their support, not us.

This will result in your .ovpn file being imported into C:/users/YOURUSER/OpenVPN/config  (or you could just copy it there yourself).
To stop OpenVPN from routing all traffic through the tunnel, add this to your .ovpn file after the config options.

   route 0.0.0.0 192.0.0.0 net_gateway  
   route 64.0.0.0 192.0.0.0 net_gateway  
   route 128.0.0.0 192.0.0.0 net_gateway  
   route 192.0.0.0 192.0.0.0 net_gateway  
![ovpn edits](https://cloud.githubusercontent.com/assets/6239498/23679365/89ef494c-033c-11e7-9b81-b807903f493e.png)  

Now, right click the OpenVPN icon in the taskbar by the clock, and select 'Connect'.  
A window should pop up for a few moments, and your icon should turn green signifying successful connection.  

Once you are connected, you're ready to configure Quasar.  But we need the GUID identifier for our VPN tunnel adapter.  
An easy way to get this is to right click the OpenVPN icon in the taskbar and select 'Show Status' to bring up the status window. Then find the GUID, select it, and right-click copy.  

![](https://cloud.githubusercontent.com/assets/6239498/23679350/89b7f370-033c-11e7-85be-632468a016c4.png)
![](https://cloud.githubusercontent.com/assets/6239498/23679356/89cba9ec-033c-11e7-8b9a-fadf4a362038.png)

### Configure Quasar to only use the VPN adapter for our torrents:  

Go into Quasar settings, and paste our GUID into 'Listen interfaces' and 'Outgoing interfaces'.  Press OK, then close Kodi and re-launch.
![](https://cloud.githubusercontent.com/assets/6239498/23679354/89cabd7a-033c-11e7-9fb5-531e4955f239.png)

### Testing Quasar using the Tunnel

Go to the Quasar Web UI at http://(your hostname):65251/web/  
Open up a second window to [http://ipmagnet.services.cbcdn.com](http://ipmagnet.services.cbcdn.com)  (Any other similar service can be used, there are others available if you google)  
Right click and copy the 'magnet link', then switch to the Quasar Web UI, select 'Add Torrent' and paste in the magnet link.  

![](https://cloud.githubusercontent.com/assets/6239498/23679357/89cb285a-033c-11e7-872d-26e154111db9.png)

If the IP of your Quasar connection as reported by ipMagnet differs from the IP reported on the ipmagnet page for your browser, you know you've successfully created a split tunnel.  












