## Common questions and problems

### What to do if Quasar/Kodi times out before your torrent can start playing?
Sometimes a torrent won't get going fast enough to start playing before the timeout kicks in. You can increase that timeout in the settings, at the bottom of the "General" tab, with the "Initial buffering timeout (seconds)" setting. The default value is 300 seconds (5 minutes) and can be increased up to 900 seconds (15 minutes).

You can now choose to keep downloading when Quasar asks you, or enable "Do not ask to keep downloading" in Quasar settings (General tab). This will allow you to start the torrent, and if it times out, let the torrent continue to download, and for you to then play the torrent from the "Torrents" Quasar menu later on.

### I want to try out the fantastic Web UI for Quasar but I don't know how to access it?

Use a browser to go to:
```
http://<Kodi hostname or IP>:65251/web/
```

### Kodi Library adds a weird show that I didn't add, and ignores the other shows that I really did add

If you set library path to be `X:\Files\`

Then Quasar saves strm files to `X:\Files\Movies` and `X:\Files\Shows`

So set your library accordingly, if you point it to `X:\Files\` only, it will pick up Shows incorrectly as something else and ignore what's below. The correct source setting is, for TV shows - `X:\Files\Shows`, for Movie Library, `X:\Files\Movies`.


### Files hang around after I'm done watching and I don't want them to do so

The "Do not ask to keep downloading" option can be a little confusing in combination with the "Keep files after playback/download stops" option. If you don't have the space and don't want to manually manage the files, keep the "Do not ask to keep downloading" option disabled and answer "No" whenever Quasar asks you. You can also use the "Move finished downloads to separate folders" to move downloaded files to a bigger drive (locally mounted by the OS only) once seeding is also finished.

