# Updating Tailscale
1. Obtain the MD5 hash for the latest amd64 static binary package from the Tailscale [repository](https://pkgs.tailscale.com/stable/#static).
2. Update entities in [tailscale.plg](https://github.com/dkaser/unraid-tailscale/blob/main/plugin/tailscale.plg):
   - tsPKG
   - tsMD5
   - version 