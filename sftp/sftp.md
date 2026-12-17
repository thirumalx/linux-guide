# SFTP

`SFTP, `which stands for Secure File Transfer Protocol, is a separate protocol built into SSH that implements file transfer over a secure connection.

Establish an SFTP session 

```bash
sftp thirumal@server_ip_or_hostname
```

If its running on custom port

```bash
sftp -oPort=custom_port thirumal@server_ip_or_hostname
```

To trraverse, use normal linux command like `cd, pwd,..`. for local directory prefix with `l`

```bash
sftp lpwd
```

List the contents of the current directory on the local machine

```bash
lls
```

### Transferring Files with SFTP

Download files from our remote host

```bash
get remoteFile
```

Download with different name

```bash
get remoteFile localFile
```

Download directory
```bash
get -r someDirectory
```

Maintain the appropriate permissions and access times 

```bash
get -Pr someDirectory
```

#### Transferring Local Files to the Remote System

Transferring files to the remote system 

```bash
put localFile
```

Transfer directory

```bash
put -r localDirectory
```

