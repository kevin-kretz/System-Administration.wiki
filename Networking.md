## Default gateway
If not found in the local network, the gateway to the external internet. (Your router's IP)

## Subnet mask
Determines the size and IP ranges within the network. `255.255.255.0` (`/24`) is standard.

## DNS
Resolves hostnames and FQDN's to an IP address. (e.g. www.google.com gets resolved to whatever server's IP is hosting their website). This makes it easier for humas to understand, rather than having to remember the exact IP for every website we want to visit, we can remmeber a simple URL. This also works in local networks as well. Rather than remembering the IP for your entire network, if you know the host name is DomainController01.arpa, it will resolve this to its IP address `192.168.0.x`

Usually pointed at your domain controller, to use it's DNS services. If on home network, point to router to use it's DNS settings. You can also configure to use public DNS such as Google `8.8.8.8` or Cloudflare `1.1.1.1`, however, these will not be able to resolve DNS for local network computers and servers.