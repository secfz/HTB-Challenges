# Hack The Box — Secure Server

**Category:** Secure Coding  
**Difficulty:** Easy  
**Target:** `154.57.x.x`

## Challenge Description

Bobby created a supposedly secure web server, but the application contains multiple vulnerabilities. The task is not simply to exploit the server: we must identify the flaws, patch the application through the provided SMB share, and then pass the remote checker.

## Port Enumeration

The challenge provides three ports:

```text
00 - 33840
01 - 33636
02 - 34637
```

I first checked the ports with Nmap:

```bash
nmap -Pn -sV -p 33840,33636,34637 154.57.x.x
```

The important services were:

- `33636/tcp`: SMB file share
- `34637/tcp`: HTTP web application
- `33840/tcp`: challenge checker

The web application was available at:

```text
http://154.57.x.x:34637/
```

## Downloading and Inspecting the Source

The challenge archive was password protected. I extracted it with:

```bash
unzip -P hackthebox -o a12c73a0-*.zip -d secure_server
```

The archive contained a PHP application, configuration files, and an exploit script:

```text
secure_server/challenge/app/index.php
secure_server/challenge/app/about-us.php
secure_server/challenge/app/our-projects.php
secure_server/challenge/projects/orion
secure_server/challenge/projects/ares
secure_server/challenge/projects/ceres
secure_server/exploit.py
```

The included exploit script immediately showed the intended attack chain:

```python
payload = 'whoami'
php_payload = f"<?php system('{payload}') ?>"

headers = {
    'User-Agent': php_payload
}

get(f'http://{IP}/', headers=headers)
r = get(f'http://{IP}/our-projects.php?project=../../../../var/log/nginx/access.log', data={'cmd': 'whoami'})
```

This indicated two vulnerabilities:

1. The `project` parameter allowed arbitrary path traversal and local file inclusion.
2. PHP code could be injected into the Nginx access log through the `User-Agent` header and executed when the log was included.

## Source Code Analysis

The vulnerable part of `our-projects.php` was:

```php
$project = "orion";

$allProjects = ["orion", "ares", "ceres"];

if (isset($_GET["project"])) {
    $project = strtolower($_GET["project"]);
}
```

Later, the value was used directly in an include statement:

```php
<?php include "../projects/" . $project; ?>
```

Because there was no validation, this request could escape the projects directory:

```text
/our-projects.php?project=../../../../var/log/nginx/access.log
```

The application would then include the Nginx access log as PHP. If the log contained PHP code, that code would execute.

## Exploiting the Original Application

For example, I could inject PHP through the `User-Agent` header:

```bash
curl -H "User-Agent: <?php system('id'); ?>" \
     http://154.57.x.x:34637/
```

Then I could include the access log through the vulnerable parameter:

```bash
curl "http://154.57.x.x:34637/our-projects.php?project=../../../../var/log/nginx/access.log"
```

The important lesson is that the log poisoning alone is not enough. It becomes code execution because the application later treats the log file as PHP through the path traversal vulnerability.

## Accessing the SMB Share

The challenge explicitly provides an SMB share for editing the remote application. I enumerated it anonymously:

```bash
smbclient -p 33636 -N -L //154.57.x.x
```

The `app` share was available. I listed its contents with:

```bash
smbclient -p 33636 -N //154.57.x.x/app -c 'ls'
```

To download the vulnerable file locally:

```bash
smbclient -p 33636 -N //154.57.x.x/app \
    -c 'get our-projects.php /tmp/our-projects.php'
```

## Fixing the Vulnerability

The application is intentionally designed to load project files dynamically, so simply replacing the include with a hardcoded `switch` statement would break the intended functionality.

The correct approach is:

- Allow only a single filename, not a path.
- Reject path separators and unexpected characters.
- Resolve the final path with `realpath()`.
- Confirm that the resolved path remains inside the projects directory.
- Include only the validated path.

The patched input validation was:

```php
if (isset($_GET["project"])) {
    $requestedProject = strtolower($_GET["project"]);

    if ($requestedProject !== basename($requestedProject)
        || !preg_match('/^[a-z0-9_-]+$/', $requestedProject)) {
        $project = "orion";
    } else {
        $project = $requestedProject;
    }
}
```

The include was changed to use a validated canonical path:

```php
$projectFile = realpath(__DIR__ . "/../projects/" . $project);
$projectsRoot = realpath(__DIR__ . "/../projects");

if ($projectFile !== false
    && strpos($projectFile, $projectsRoot . DIRECTORY_SEPARATOR) === 0
    && is_file($projectFile)) {
    include $projectFile;
}
```

This preserves the dynamic project functionality. The checker can still create a new project file and load it, but a request such as `../../../../var/log/nginx/access.log` can no longer escape the projects directory.

## Uploading the Patch

I uploaded the fixed file back to the SMB share:

```bash
smbclient -p 33636 -N //154.57.x.x/app \
    -c 'put /tmp/our-projects.php our-projects.php'
```

## Running the Checker

The checker was available on port `33840`:

```bash
nc 154.57.x.x 33840
```

The final checker output confirmed that the normal functionality still worked, including dynamically loading Orion, Ares, Ceres, and a randomly generated project:

```text
[+] All pages are dynamic

======== TESTING SECURITY ========
[*] Checking Vulnerability 1
[*] Checking Vulnerability 2
[+] Vulnerabilities removed

Congratulations, you have successfully completed the challenge!
Flag: HTB{p4tcH3d_tH3_fL4wS!!!}
```

## Flag

```text
HTB{p4tcH3d_tH3_fL4wS!!!}
```
