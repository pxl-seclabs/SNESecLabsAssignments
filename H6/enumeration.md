# Enumeration

In this lab, you will perform basic web enumeration on two websites using Gobuster, web configuration files, and source code inspection.

## Lab Description

The lab environment contains two websites.

### Website 1

Access the first website using the DNS name provided by the challenge. You can find four flags by using basic web enumeration techniques:

- **Flag 1 hint:** Check the website's crawler guidance for paths that search engines are asked not to crawl.
- **Flag 2 hint:** Locate and open the hidden login page discovered previous enumeration.
- **Flag 3 hint:** Inspect the source code to find development credentials.
- **Flag 4 hint:** Use Gobuster with `common.txt` to find a hidden file that is not available through the website menu.

### Website 2
- Look for a webserver that is running between ports 8000 and 8100 using nmap
- **Flag 1 hint:** Use gobuster to enumerate the website with the following wordlist: [Daniel Miessler - Raft Small](https://github.com/danielmiessler/SecLists/blob/master/Discovery/Web-Content/raft-small-words-lowercase.txt)
- **Flag 2 hint:** Inspect the source code of the hidden page
