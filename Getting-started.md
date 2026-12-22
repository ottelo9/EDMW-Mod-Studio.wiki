1. Download and open [the latest EDMW.Mod.Studio.exe](https://github.com/ottelo9/EDMW-Mod-Studio/releases/latest), or open `dist/EDMW Mod Studio.exe` after a local source build.

   The version is shown at the bottom left of the start page. When a newer one is available, **Update to …** appears there. Click it to download the update and restart Mod Studio; nothing is downloaded without your confirmation. Versions up to 1.5.0 do not have this function and must be replaced by hand once.

2. Open **Settings** on the start page or with the small button in the top-right toolbar. Click the path shown there to change the EDMW installation folder.
3. Choose a terrain type and paint directly on the map canvas.
4. Use the left rail to adjust the brush or generate random land. Terrain, resources, and player starts are arranged as full-width sections in the right inspector, with Elevation and Ramps side by side at the bottom.
5. Save the editable project from **File > Save**.
6. Select **Export over LAN** to install the map on this computer and send it to every receiving designer found on the network.
7. Follow the small status popup; other players choose **Accept** or **Deny** in their own designers.

Use **Hide map preview** in the top bar before exporting to replace the terrain preview with a large, angled red **Redacted** notice.

Choose **Export over LAN** in the Map Designer to install the current map locally and send it to every receiving designer found on the local network. A small themed popup shows **You (this computer)** and each recipient's waiting, accepted, denied, or failed status. Each recipient reviews the map preview and chooses **Accept** to install it or **Deny** to leave their game unchanged. Installed maps appear in Home's installed maps list and can be uninstalled there. LAN export honors **Hide map preview** and installs locally even when no other designers are found. Use **Export to friends** to send the same reviewed map package online.

Map delivery works while the designer is open on any workspace, independently of LAN collaboration. It requires no Host/Join session. **Settings > Receive maps over LAN** controls receiving. Map transfers use TCP **42821** by default, configurable in Settings, with discovery on UDP **42822**. Configure the sender's game folder in Settings before exporting.
