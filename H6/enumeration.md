# Enumeration

In this lab, you will perform basic web enumeration on two websites using Gobuster, web configuration files, and source code inspection.

## Lab Description

The lab environment contains two websites.

### Website 1

Access the first website using the DNS name provided by the challenge. You can find four flags by using basic web enumeration techniques:

- **Flag 1 hint:** Check the website's crawler guidance for paths that search engines are asked not to crawl.
- **Flag 2 hint:** Locate and open the hidden login page discovered previous enumeration.
- **Flag 3 hint:** Inspect the source code to find development credentials.
- **Flag 4 hint:** Use Gobuster with `common.txt` to find a hidden file that is not available through the website menu. Ensure to include html as extension

### Website 2
- Use Nmap to scan the website's public IP address for a web server listening on a port between 8000 and 8100. Do not scan the DNS name.
- **Flag 1 hint:** Use Gobuster to enumerate the website with the [Daniel Miessler Raft Small wordlist](https://github.com/danielmiessler/SecLists/blob/master/Discovery/Web-Content/raft-small-words-lowercase.txt). Include `.html` as a file extension.
- **Flag 2 hint:** Inspect the source code of the hidden page.
