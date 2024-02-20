## Enumeration
DNS enumeration is the process of retrieving all DNS records, nameservers, etc. of an organization/network.
#### Nmap
DNS query can be performed using the -sL (and optionally --DNS-Servers) <br>
`nmap -sL <target(s)> --DNS-Servers <server(s)>`

#### nslookup
Nslookup is a versatile tool for making DNS queries. <br>
A Records: `nslookup <host> <nameserver (optional)>` <br>
Zone Transfer: `nslookup -query=AXFR <domain> <nameserver>` <br>

#### dig
dig (domain information groper) is a tool used to query DNS name servers. <br>
NS Records: `dig @<nameserver> +short <domain>` <br>
Zone Transfer: `dig axfr @<nameserver> <domain>` <br>