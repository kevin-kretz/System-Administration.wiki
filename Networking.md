## Default gateway
If not found in the local network, the gateway to the external internet. (Your router's IP)

## Subnet mask
Determines the size and IP ranges within the network. `255.255.255.0` (`/24`) is standard.

## DNS
Usually pointed at your domain controller, to use it's DNS services. If on home network, point to router to use it's DNS settings. You can also configure to use public DNS such as Google `8.8.8.8` or Cloudflare `1.1.1.1`, however, these will not be able to resolve DNS for local network computers and servers.