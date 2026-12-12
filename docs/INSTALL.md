# Installing nf-itemme

## Before you start

- A FiveM server (FXServer) for GTA V
- [ox_inventory](https://github.com/overextended/ox_inventory)
- Any resource that registers a `/me` command (for example **nf-3dme**)

Start every required resource **before** `nf-itemme` in `server.cfg`.

## Steps

1. Download your copy after purchase and unzip it.
2. Put the `nf-itemme` folder into your server's `resources` folder. Do not rename it.
3. Add it to `server.cfg`, after its requirements:

   ```cfg
   ensure nf-itemme
   ```
4. Adjust `config.lua` if needed, restart the server and reconnect.

## If something does not work

- Check the server console for errors while the resource starts.
- Press **F8** in game and look for red lines.
- Make sure the folder name is exactly `nf-itemme` and the requirements are running.

[Back to the overview](../README.md)
