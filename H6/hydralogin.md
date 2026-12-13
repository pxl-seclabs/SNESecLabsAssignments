# Enumeration

In this lab, you will use Hydra to brute-force the login page of a website.
Before starting this lab, ensure that your Kali Linux is connected to NAT instead of a LAN segment.

## Enumeration

1. The web server is running Apache on a TCP port between 8800 and 8900. Find the correct port and access the website.
2. Then, use basic enumeration techniques to find a username for the Hydra brute-force password attack.

## Exploitation: Bruteforce login

- Use Hydra to brute-force the website login. Use the following passwordlist: [Hydra List](https://raw.githubusercontent.com/pxl-seclabs/SNESecLabsAssignments/refs/heads/main/H6/hydralist1.txt). 
- Open the browser developer tools and inspect the login form's POST request. Use the values from this request to configure the correct parameters for your Hydra attack.

If needed, review the Security Essentials course material for instructions on how to use Hydra.