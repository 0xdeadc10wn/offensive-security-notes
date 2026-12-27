# IIS and Windows Web Application Enumeration

## Objective

Identify the web server and application, discover exposed functionality, understand authentication boundaries, and locate relevant application configuration without assuming that every Windows web service uses IIS.

## 1. Fingerprint the web service

From Kali/Linux:

~~~bash
nmap -Pn -sV -p80,443 --script http-title,http-headers,http-methods,http-server-header TARGET
whatweb http://TARGET
~~~

For HTTPS, inspect the certificate and redirect behaviour. Record the server header and title, but treat both as hints because headers can be customised or removed.

## 2. Content and virtual-host discovery

Use a suitable wordlist and keep the scan scoped to the target:

~~~bash
ffuf -u http://TARGET/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt
~~~

If a hostname is suspected, test virtual hosts with an appropriate Host header:

~~~bash
ffuf -u http://TARGET/ -H 'Host: FUZZ.example.local' -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs BASELINE_SIZE
~~~

Measure the baseline response before filtering by size. A 200 status is not automatically an interesting resource; inspect the body, redirect and authentication behaviour.

Investigate:
- Login and administration routes.
- Static files and source maps.
- Backup, old and temporary files.
- Upload and import functionality.
- API endpoints and documentation.
- Default pages and deployment artefacts.
- Different virtual hosts and application roots.

## 3. Common IIS locations

Common defaults and configuration locations include:

| Location | Purpose |
|---|---|
| C:\inetpub\wwwroot | Common default IIS web root; sites can use other paths |
| %WINDIR%\System32\inetsrv\config\applicationHost.config | Main IIS site/application configuration |
| %WINDIR%\System32\inetsrv\config\administration.config | IIS management configuration |
| Application directory\web.config | ASP.NET application configuration |
| %WINDIR%\System32\inetsrv\appcmd.exe | IIS command-line administration tool |

IIS does not require every site to live in C:\inetpub\wwwroot. Use site bindings and physical paths from the configuration to identify the actual content root.

## 4. Windows-side IIS enumeration

From an authorised Windows shell:

~~~cmd
%WINDIR%\System32\inetsrv\appcmd.exe list sites
%WINDIR%\System32\inetsrv\appcmd.exe list apps
%WINDIR%\System32\inetsrv\appcmd.exe list apppools
~~~

Inspect relevant configuration files with appropriate permissions. Look for:
- Site bindings, hostnames and physical paths.
- Application pool identity.
- Authentication settings.
- Connection strings.
- Custom modules and handlers.
- Upload paths and temporary directories.
- Secrets accidentally stored in plaintext or weakly protected configuration.

A connection string may contain a database username but use integrated authentication rather than a stored password. Interpret the full configuration.

## 5. Authentication and application testing

Map the login flow before testing credentials:
- Identify whether authentication is Windows, Forms, Basic, custom or federated.
- Capture requests and responses in Burp Suite.
- Check session-cookie flags and session invalidation.
- Test access control between anonymous, authenticated and administrative routes.
- Check whether file upload validates extension, content, storage path and execution permissions.
- Inspect server-side input handling for injection flaws.

Do not equate a file being uploaded with code execution. Determine where it is stored, whether it is retrievable, and whether the server processes it.

## 6. Follow-up decisions

| Finding | Next step |
|---|---|
| IIS version identified | Research the exact build and installed components |
| Multiple site bindings | Enumerate each hostname/application separately |
| web.config discovered | Inspect connection strings, credentials and application settings |
| Writable upload feature | Determine file validation, storage and execution behaviour |
| Database connection string | Identify the database service and validate access within scope |
| Admin interface | Map authentication, roles and exposed management functionality |

## References

- [Microsoft IIS configuration reference](https://learn.microsoft.com/en-us/iis/configuration/)
- [Microsoft IIS configuration files](https://learn.microsoft.com/en-us/iis/get-started/planning-your-iis-architecture/introduction-to-applicationhostconfig)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [ffuf documentation](https://github.com/ffuf/ffuf)
