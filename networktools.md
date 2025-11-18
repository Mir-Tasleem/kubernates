# Network Tools

> Ping
> 
>>Checks connectivity between your system and a remote host using ICMP (Internet Control Message Protocol) echo requests.

Linux:
``` 
ping <ip>
ping -c m <ip>  # m is number of packets
```

Windows:
```declarative
ping <ip>
ping -n m <ip>  # m is number of packets
```
>Traceroute
> 
>>Shows the path packets take to reach a destination.
>
>>How it works:
>>> 1. Sends packets with increasing TTL (Time-To-Live).
>>> 2. Each router along the path decrements TTL and sends back an ICMP “Time Exceeded” message.
>>> 3. Helps trace the route and delay per hop.

Linux:
``` 
traceroute <ip>
```

Windows:
```
tracert <ip>
```

>nsLookUp/dig
> 
>>1. nsLookUp is a command-line tool that queries DNS servers to retrieve information about a domain name or IP address.
>>
>>2. dig is a command-line tool that queries DNS servers to retrieve information about a domain name or IP address.

Linux:
``` 
nslookup <dns>
dig <dns>
```

Windows:
```
nslookup -type=recordType <dns> # recordType is A, AAAA, CNAME, MX, NS, SOA, PTR, SRV, CAA, ALIAS
```
Query a specific DNS server
```
nslookup google.com 8.8.8.8
```
>netstat
> 
>> Displays network connections, routing tables, interface statistics, and listening ports.

```
netstat -tulnp     # Show listening ports with process names
netstat -an        # Show all connections
```

>telnet/nc
> >Test port connectivity (TCP/UDP).

Linux:
``` 
telnet <ip> <port>
nc -zv <ip> <port>
```

> ip / ipconfig
> >Show or configure network interfaces, routes, and IP addresses.






## DNS
### Important DNS Records

| Record Type       | Full Form                             | What It Does                                                                      | Example                                              | Importance / Use Case                                                              |
| ----------------- | ------------------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **A**             | Address Record                        | Maps a domain name → **IPv4 address**                                             | `example.com → 93.184.216.34`                        | Basic DNS mapping. Needed for browsers to reach your website.                      |
| **AAAA**          | IPv6 Address Record                   | Maps domain name → **IPv6 address**                                               | `example.com → 2606:2800:220:1:248:1893:25c8:1946`   | Used when server supports IPv6.                                                    |
| **CNAME**         | Canonical Name Record                 | Creates an **alias** from one name to another                                     | `www.example.com → example.com`                      | Helpful when multiple domains point to the same target. Simplifies DNS management. |
| **MX**            | Mail Exchange Record                  | Specifies **mail servers** that handle emails for the domain                      | `example.com → mail.example.com (priority 10)`       | Used by mail systems (SMTP) to deliver emails to the correct mail server.          |
| **TXT**           | Text Record                           | Stores arbitrary **text data**                                                    | `v=spf1 include:_spf.google.com ~all`                | Used for domain verification, SPF, DKIM, DMARC, Google Workspace, etc.             |
| **NS**            | Name Server Record                    | Lists **authoritative name servers** for the domain                               | `example.com → ns1.example.net, ns2.example.net`     | Determines which DNS servers are responsible for that domain.                      |
| **SOA**           | Start of Authority                    | Contains admin info for the domain: primary NS, contact email, TTL, serial number |                                                      | Defines the start of the zone and controls zone transfer/update rules.             |
| **PTR**           | Pointer Record                        | Maps **IP → domain name** (reverse lookup)                                        | `93.184.216.34 → example.com`                        | Used in reverse DNS lookups (important for mail servers to avoid spam flagging).   |
| **SRV**           | Service Locator Record                | Defines location (hostname + port) of a specific service                          | `_sip._tcp.example.com → sipserver.example.com:5060` | Used by services like SIP, LDAP, XMPP for auto-discovery.                          |
| **CAA**           | Certification Authority Authorization | Specifies which **CAs can issue SSL/TLS certificates** for your domain            | `example.com → 0 issue "letsencrypt.org"`            | Improves SSL certificate security.                                                 |
| **ALIAS / ANAME** | Alias Record (non-standard)           | Similar to CNAME but can be used at **root domain level** (`@`)                   | `example.com → www.example.com`                      | Cloud providers use this to allow aliasing of root domains.                        |

**FILES**

> /etc/hosts/   ----- ip to dns mapping
> 
> /etc/resolv.conf ----- dns server configuration
> 
Linux 
```
cat /etc/hosts
cat /etc/resolv.conf
```
Windows powershell
```
Get-Content C:\Windows\System32\drivers\etc\hosts
Get-DnsClientServerAddress
```
or
```
ipconfig /all
```
