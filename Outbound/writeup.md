# Outbound Writeup - by Thammanant Thamtaranon

**Outbound** is an **Easy**-difficulty Linux machine hosted on Hack The Box.

---

## Reconnaissance

We began the engagement with a full TCP port scan using Nmap to identify open services and fingerprint the underlying operating system.

![Nmap_Scan.png](Nmap_Scan.png)

The scan identified a Linux host running Ubuntu, with the following notable open ports:
* **22/tcp:** SSH (OpenSSH 9.6p1, Ubuntu)
* **80/tcp:** HTTP (nginx 1.24.0, Ubuntu)

- The HTTP service did not serve a page directly but redirected to `http://mail.outbound.htb/`, which revealed the mail virtual host. We added `outbound.htb` and `mail.outbound.htb` to our `/etc/hosts` file.
- Note that for this box, we were provided with the credentials `tyler : LhKL1o9Nm3X2`.

---

## Scanning & Enumeration
- Visiting port 80, we were taken to a Roundcube Webmail login page.
  ![Port80.png](Port80.png)
- Using the provided credentials, we authenticated to the webmail as `tyler`, landing on an empty inbox.
  ![Tyler_Roundcube.png](Tyler_Roundcube.png)
- Opening the About dialog, we identified the version as Roundcube Webmail 1.6.10.
  ![Roundcube_Version.png](Roundcube_Version.png)

---

## Exploitation
- Searching for known issues in that version, we found that Roundcube Webmail 1.6.10 is vulnerable to **CVE-2025-49113**.
  - **CVE-2025-49113** is a remote code execution vulnerability affecting Roundcube before 1.5.10 and 1.6.x before 1.6.11. The `_from` parameter in a URL is not validated in `program/actions/settings/upload.php`, which leads to PHP Object Deserialization. It can be triggered by any authenticated user, which suits us since we already hold Tyler's credentials.
  ![CVE1.png](CVE1.png)
- We downloaded a public proof of concept from [GitHub](https://github.com/hakaioffsec/CVE-2025-49113-exploit).
  ![PoC1.png](PoC1.png)
- Before attempting a shell, we first confirmed the target was genuinely vulnerable. We ran the exploit with Tyler's credentials and a harmless `wget` callback to our own HTTP server, requesting a `test.txt` that does not exist.
  ![PoC2_1.png](PoC2_1.png)
- Our Python HTTP server received the incoming request from the target. The server executed our command, which confirmed both code execution and that the host is vulnerable.
  ![PoC2_2.png](PoC2_2.png)
- We then changed the payload to a reverse shell and caught a session as `www-data`.
  ![www-data.png](www-data.png)
- Enumerating the web root, we found the database credentials in Roundcube's `config.inc.php`.
  ![DB_Password.png](DB_Password.png)
- We connected to the MySQL database and read the `users` table. Roundcube authenticates against the IMAP server rather than storing mail passwords locally, so the table held only usernames and a `client_hash` rather than credentials. It did, however, reveal two further accounts of interest, `mel` and `jacob`.
  ![Users.png](Users.png)
- As the users table held no usable password, we queried the `session` table instead, hoping to reuse a live session. We found one valid session.
  ![Session.png](Session.png)
- The session's `vars` field was Base64 encoded. Decoding it with CyberChef showed the session belonged to `jacob` and contained his IMAP password in encrypted form.
  ![Encrypted_Password.png](Encrypted_Password.png)
- Researching how to recover it, we found that Roundcube stores the session IMAP password encrypted with 3DES using the `des_key` from its configuration, and ships a helper, `./bin/decrypt.sh`, that runs the same decryption.
  ![Tool.png](Tool.png)
- We used the helper to decrypt the password.
  ![Password.png](Password.png)
- We tried the recovered password over SSH for both `mel` and `jacob`, but both were denied. This was Jacob's mail password, not his system password.
  ![SSH_Failed.png](SSH_Failed.png)
- Instead, we used it to authenticate to the webmail as `jacob`, which succeeded.
  ![Jacob_Roundcube.png](Jacob_Roundcube.png)
- Jacob's inbox held two emails. One, an "Important Update" from Tyler, stated that Jacob's password had been changed and disclosed the new one.
  ![Jacob_Password.png](Jacob_Password.png)
- Using that password, we authenticated over SSH as `jacob` and captured the user flag.
  ![Jacob.png](Jacob.png)

---

## Privilege Escalation
- Running `sudo -l` as `jacob`, we found we could run `/usr/bin/below *` as root without a password, with a few flags such as `--config`, `--debug` and `-d` explicitly excluded.
  ![SUDO.png](SUDO.png)
- `below` is a system resource monitor by Meta that records and displays live and historical cgroup, process and system resource usage. Running it as root opened its interactive viewer.
  ![Below.png](Below.png)
- We located below's source under `/opt/below` and read its `Cargo.toml`, which showed the version as 0.8.0.
  ![Below_Version.png](Below_Version.png)
- Searching for issues in that version, we found it is vulnerable to **CVE-2025-27591**.
  - **CVE-2025-27591** is a local privilege escalation in the below service prior to v0.9.0. It stems from below creating a world-writable directory at `/var/log/below`, which lets an unprivileged user mount a symlink attack to manipulate root-owned files such as `/etc/passwd` or `/etc/shadow`.
  ![CVE2.png](CVE2.png)
  - **Attack Logic:** because `/var/log/below` is world-writable and we can run below as root through our sudo rights, we can replace below's root-owned log file with a symlink to `/etc/passwd`. When below writes to that file as root, the write acts on `/etc/passwd` instead, letting us inject a new uid-0 user.
- Following the PoC, we:
  - prepared a malicious passwd entry defining a new user `evil` with uid and gid 0 (root),
  - removed below's existing `error_root.log` from `/var/log/below` and replaced it with a symlink pointing to `/etc/passwd`,
  - wrote our malicious entry to that path and triggered `below` as root via sudo so the change took effect in `/etc/passwd`,
  - then switched to the new account with `su evil`, which dropped us into a root shell with uid 0.
  ![PoC4.png](PoC4.png)
- With root access confirmed, we captured the root flag.
