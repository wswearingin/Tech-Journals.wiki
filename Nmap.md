### Description
[Manual](https://linux.die.net/man/1/nmap)<br>

Nmap is a network scanning utility that can be used during reconnaissance to discover hosts and services.<br>

### Syntax:
`nmap [ <Scan Type> ...] [ <Options> ] { <target specification> } `

### Examples:
Scan range of hosts:<br>
`nmap 10.0.0.1-10`

Collect version info:<br>
`nmap -sV 10.0.0.1`

Scan range of TCP ports and include OS/version, traceroute, and run scripts:<br>
`nmap -A 10.0.0.1 -p 1-150`

### Cheatsheet:
![image](https://github.com/wswearingin/Tech-Journals/assets/113275031/e530a7ba-38e2-4608-9397-e67ae7c0eaa7)<br>
[Source](https://cdn.comparitech.com/wp-content/uploads/2019/06/Nmap-Cheat-Sheet-1.webp)
