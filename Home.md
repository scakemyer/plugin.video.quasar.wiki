# If you are opening a new issue please follow these guidelines:

## State your platform, exact version of plugin, and exact version of Kodi / Openelec/ etcetera.
## Please try a clean install of both Kodi and the addon wherever possible to confirm the error first. State you've done this.
## Provide a log.
## If your issue is too vague and doesn't include this information, it will be closed without comment.

# Common questions and problems:

### What to do if Quasar/Kodi times out before your torrent can start playing?
Sometimes a torrent won't get going fast enough to start playing before the non configurable timeout from Kodi kicks in.

Make sure to set 'Background handling of torrents' in Quasar settings (General Tab).  This will allow you to start the torrent, and if it times out, let the torrent continue to download, and for you to then play the torrent from the 
'Torrents' Quasar menu option.  For the moment, you will have to manage that torrent manually.  Upgrades are planned to this process.

### I want to try out the fantastic Web UI for Quasar but I don't know how to access it?

Use a browser to go to: `http://<Kodi hostname or IP>:65251/web/`

### Kodi Library adds a weird show that I didn't add, and ignores the other shows that I really did add

If you set library path to be X:\Files\

Then quasar saves to X:\Files\Shows
                     X:\Files\Movies

So set your library accordingly, if you point it to X:\Files\ only, it will pick up Shows incorrectly as something else and ignore what's below.  The correct source setting is, for TV shows - X:\Files\Shows  , for Movie Library, X:\Files\Movies.


### Files hang around after I'm done watching and I don't want them to do so

The 'background handling of torrents' option is a little confusing in combination with the 'keep files' option, 
if you don't have the space and don't want to manually manage the files, disable the 'background handling of torrents' option.


