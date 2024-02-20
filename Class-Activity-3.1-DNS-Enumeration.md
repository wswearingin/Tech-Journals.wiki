### Description
For this lab we explored the basics of DNS enumeration, creating [two](https://github.com/wswearingin/Tech-Journals/blob/master/SEC-335/week3/dns-resolver.sh) [scripts](https://github.com/wswearingin/Tech-Journals/blob/master/SEC-335/week3/portscanner2.sh), used Nmap to enumerate DNS servers and names, and used dig to perform a zone transfer using the zonetransfer.me server.

The first script, portscanner2.sh, was a modification of portscanner.sh. The new version takes a /24 net id and scans it for hosts with the specified TCP port open.

The second script, dns-resolver.sh, uses nslookup to resolve the DNS names of hosts on the specified network.

### Tools Used
Nmap - Used the -sL and --DNS-Servers options to enumerate hostnames of hosts in the specified range. <br>
dig - Used dig to enumerate nameservers on a given domain, and also attempted a zone transfer against the zonetransfer.me nameservers. <br>
nslookup - Used to find the A record of a given host.