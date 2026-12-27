# FTP Enumeration

## Objective

Determine whether FTP exposes anonymous access, useful files, writable locations or credentials. FTP may be hosted by Windows IIS or a third-party service; identify the actual implementation before drawing conclusions.

## 1. Confirm the service

From Kali/Linux:

~~~bash
nmap -Pn -p21 -sC -sV TARGET
~~~

Record the banner, version, supported authentication behaviour and whether the server advertises explicit or implicit TLS. Do not send credentials over an unencrypted connection unless the authorised lab specifically requires it.

## 2. Test anonymous access

~~~bash
ftp TARGET
~~~

At the prompt, try the service's documented anonymous login, commonly:

~~~text
Name: anonymous
Password: anonymous
~~~

Some servers accept an empty password. The exact behaviour is server-dependent.

After login:

~~~text
pwd
ls -la
cd directory
ls -la
get interesting-file
binary
quit
~~~

For a directory listing or download issue, check passive versus active FTP behaviour and whether the data connection is allowed by the network path.

## 3. Download and inspect files

Use a local working directory and retain the original filename:

~~~bash
mkdir -p ftp-files
cd ftp-files
ftp TARGET
~~~

Inside FTP, use get for individual files. For batch retrieval, understand the server's directory layout first and avoid collecting unrelated data.

After download:

~~~bash
file interesting-file
sha256sum interesting-file
strings -a interesting-file | less
~~~

For text, XML, INI, scripts and backups, inspect the content with a suitable parser or text viewer. Search for credential-related fields only in relevant files.

## 4. Test write access carefully

A successful anonymous login does not imply upload permission. If the lab allows a write test, upload a harmless uniquely named text file to a clearly appropriate test location and remove it afterwards.

Record:
- Which directory accepted the upload.
- Whether the file can be read back.
- Whether the file is web-accessible or consumed by another service.
- Which identity and permissions appear to apply.

Never overwrite existing files or upload an executable merely to test write access.

## 5. Follow-up paths

| Finding | Next investigation |
|---|---|
| Anonymous access | Enumerate directories and file metadata |
| Configuration or backup files | Identify the associated application and inspect relevant settings |
| Usernames or passwords | Validate cautiously against in-scope services |
| Web content or scripts | Correlate with discovered HTTP/IIS services |
| Writable directory | Determine whether another process uses the directory and whether the write is security-relevant |
| TLS support | Check certificate and configuration; do not assume credentials were protected in previous sessions |

## Common mistakes

- Assuming the FTP server is IIS just because the target is Windows.
- Forgetting FTP uses separate control and data connections.
- Treating login success as proof of read or write permissions.
- Downloading large directory trees before understanding their relevance.
- Publishing recovered credentials in notes.

## References

- [Nmap FTP scripts](https://nmap.org/nsedoc/categories/ftp.html)
- [RFC 959 - File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959)
- [Microsoft IIS FTP](https://learn.microsoft.com/en-us/iis/publish/using-the-ftp-service/)
