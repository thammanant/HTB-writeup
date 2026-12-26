# Puppy Writeup - by Thammanant Thamtaranon

**Puppy** is a **Medium**-difficulty Windows machine hosted on Hack The Box.

---

## Reconnaissance

We began the engagement with a full TCP port scan using Nmap to identify open services and fingerprint the underlying operating system.

![Nmap_Scan1.png](Nmap_Scan1.png)
![Nmap_Scan2.png](Nmap_Scan2.png)

The scan revealed a Windows Active Directory Domain Controller for the `PUPPY.HTB` domain. The notable open ports were:
* **53/tcp:** domain (Simple DNS Plus)
* **88/tcp:** kerberos-sec (Microsoft Windows Kerberos)
* **111/tcp:** rpcbind
* **135/tcp:** msrpc (Microsoft Windows RPC)
* **139/tcp:** netbios-ssn
* **389/tcp & 3268/tcp:** ldap / Global Catalog
* **445/tcp:** microsoft-ds (SMB)
* **464/tcp:** kpasswd5
* **593/tcp:** ncacn_http (RPC over HTTP)
* **636/tcp & 3269/tcp:** LDAPS (tcpwrapped)
* **2049/tcp:** nlockmgr (NFS lock manager)
* **3260/tcp:** iscsi
* **5985/tcp:** http (Microsoft HTTPAPI httpd 2.0, WinRM)

- We added `puppy.htb` to our `/etc/hosts` file.
- Note that for this box we were given the credentials `levi.james : KingofAkron2025!`.

---

## Scanning & Enumeration
- Using the given credentials, we authenticated to SMB and enumerated the shares. The one that stands out is the `DEV` share, but at this point we have no read access to it.
  ![SMB_Levi1.png](SMB_Levi1.png)
- We then ran BloodHound against the domain to map out possible attack paths.
  ![Bloodhound.png](Bloodhound.png)
- Reviewing the relationship mapping, we found that `levi.james` is a member of the HR group, which has `GenericWrite` over the Developers group.
  ![GenericWrite.png](GenericWrite.png)

---

## Exploitation
- Abusing that `GenericWrite`, we added `levi.james` to the Developers group.
  ![AddGroupMember.png](AddGroupMember.png)
- After adding `levi.james` to the Developers group, we re-enumerated the shares with the same credentials and now had read access to `DEV`.
  ![SMB_Levi2.png](SMB_Levi2.png)
- Connecting to the `DEV` share, we found the KeePassXC installer (`KeePassXC-2.7.9-Win64.msi`), an empty `Projects` folder, and a KeePass database file (`recovery.kdbx`).
  ![DEV.png](DEV.png)
- We downloaded `recovery.kdbx` to our machine and tried to open it, but it is password-protected.
  ![KeePass1.png](KeePass1.png)
- So we used `keepass2john` to extract the hash and cracked it with John the Ripper, recovering the master password.
  ![KeePass2.png](KeePass2.png)
- With the master password, we opened `recovery.kdbx` and found several stored credentials.
  ![KeePass3.png](KeePass3.png)
- Spraying these usernames and passwords against SMB, we found that the credentials for `ant.edwards` were valid.
  ![Ant_Password.png](Ant_Password.png)
- Back in BloodHound, we found that `ant.edwards` is a member of the Senior Devs group, which has `GenericAll` over the user `adam.silver`.
  ![GenericAll.png](GenericAll.png)
- With that `GenericAll`, we reset `adam.silver`'s password and tried to WinRM in, but hit an error.
  ![Error.png](Error.png)
- The error was an authorization failure, not a bad-password failure. Since the password reset itself had returned success, this pointed to the account being disabled rather than the credentials being wrong. We checked `adam.silver`'s `userAccountControl` and found the `ACCOUNTDISABLE` flag set, so we cleared it by setting `userAccountControl` to `512` (a normal, enabled account).
  ![Enable_Account.png](Enable_Account.png)
- With the account enabled, we successfully connected over WinRM as `adam.silver` and captured the user flag.
  ![Adam.png](Adam.png)

---

## Privilege Escalation
- Enumerating further, we found a `C:\Backups` directory containing a zip file (`site-backup-2024-12-30.zip`).
  ![Backups.png](Backups.png)
- After downloading and extracting the zip, we found credentials for `steph.cooper` inside `nms-auth-config.xml.bak`.
  ![Steph_Password1.png](Steph_Password1.png)
- We verified these credentials against SMB and confirmed they were valid.
  ![Steph_Password2.png](Steph_Password2.png)
- We then connected over WinRM as `steph.cooper`.
  ![Steph.png](Steph.png)
- Enumerating `steph.cooper`'s `AppData`, we found a credential saved by the Windows Credential Manager, stored as a single encrypted blob (`C8D69EBE9A43E9DEBF6B5FBD48B521B9`) under `AppData\Roaming\Microsoft\Credentials\`.
  - The Windows Credential Manager stores saved credentials (for network shares, websites, RDP, and so on) as encrypted blobs.
  - These blobs are encrypted with DPAPI (the Data Protection API), so the blob by itself isn't enough.
  - Decrypting it requires the user's DPAPI master key, which is kept separately under `AppData\Roaming\Microsoft\Protect\<user-SID>\` and is itself unlocked using the user's password.
  ![Stored_Cred_BLOB.png](Stored_Cred_BLOB.png)
- We located the corresponding DPAPI master key (`556a2412-1275-4ccf-b721-e6a0b4f90407`) under the `Protect\<SID>\` directory.
  ![Master_Key.png](Master_Key.png)
- We downloaded both files to our machine and used `impacket-dpapi`: first `masterkey` to decrypt the master key with `steph.cooper`'s password and SID, then `credential` to decrypt the blob with the recovered key. This revealed the credentials for `steph.cooper_adm`, an administrative account.
  ![Decrypted.png](Decrypted.png)
- Using those credentials, we connected over WinRM as `steph.cooper_adm` and captured the root flag from the Administrator's Desktop.
  ![Steph_ADM.png](Steph_ADM.png)
