# Nmap Challenge
The challenge host runs several services, all on ports between 2000 and 2100.

## Lab Description
- Run an nmap port scan on ports 2000-2100 only.
- To identify the services running on these unusual ports, run a version scan on the open ports only.
- Connect to each service to retrieve its flag.

Use the `--stats-every 10s` option to display scan progress every 10 seconds.

When a service requires credentials, enter the following:
> username: admin
> password: PXLSNESecEssentials!

### Usefull commands

**list FTP files on ftp server**
```bash
curl --user username ftp://x.x.x.x:xxxx
```

**download a certain file on a ftp server**
```bash
curl --user username ftp://x.x.x.x:xxxx/nameoffile.txt -o nameoffile.txt
```

**list all share on a SMB fileserver**
```bash
smbclient -L //x.x.x.x -p xxxx -U admin
```

**Mount an SMB fileshare**
```bash
smbclient //x.x.x.x/nameofshare -p xxxx -U admin
```
