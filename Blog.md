# My Journey
Since as of today, 31/05/2025, I will be documenting here more subtle changes that won't change the readme file.

## ->31/05/2025
Some important changes have been made. Due to the power shortage that happened the 28/04/2025 in Spain, and me not being fully prepared, my setup suffered damages, and I lost one drive (no data was lost). This event made me rethink how I run my homelab, and several changes were made:
  * Changed the OS of my primary server from Ubuntu to Proxmox, boosting my Containerization and VM capabilities.
  * Made a script that simulates a UPS, so I am able to automatically turn off safely everything. It is located here: `docs/Scripts/UPS`
  * Turned on AC recovery on both of the servers BIOSes, so no manual interaction is needed.

## 20/07/2025
Today I made some changes I had on my backlog.
  * Changed the draw.io diagram to reflect the changes made in the last entry and also the adding of the service booklore.
  * Although, maybe obvious, I hadn't mounted my samba share in my primary server, so using Jellyfin was as hassle as I had to duplicate the data. Now I can easily save data in my NAS and use it.

## 04/11/1015
This is my first entry since I started my year abroad in Germany. In order to prepare my homelab for it I've taken some measures:
* **Deep clean my servers and checked all connections**(usually I clean them every 3 months, allowing for an easy process)
* **Instructed my family**(If they restart the router they know that my UPS-ish script will turn the homelab off)
* **Prayed that nothing breaks** 

Preparations out of the way, for a couple of weeks I have been working on migrating from Tailscale to a Wireguard+ piHole||Adguard setup. Although I haven't finished that, while changing the config in my router I encountered some issues. Some of those changes made my router restart, making (with unlucky timing) my homelab turn off. In order to solve this issue I have added a [DEBUG_MODE] flag to my UPS script, bypassing the shutting down functionality.