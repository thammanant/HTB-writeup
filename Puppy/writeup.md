# Puppy Writeup - by Thammanant Thamtaranon

**Puppy** is a **Medium**-difficulty Windows machine hosted on Hack The Box.

---

## Reconnaissance

We began the engagement with a full TCP port scan using Nmap to identify open services and fingerprint the underlying operating system.

![Nmap_Scan1.png](Nmap_Scan1.png)
![Nmap_Scan2.png](Nmap_Scan2.png)

The scan identified a Windows Active Directory Domain Controller for the `PUPPY.HTB` domain, with the following notable open ports:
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

- We added `puppy.htb` to the `/etc/hosts` file.
- For this box, we were provided with the credentials `levi.james : KingofAkron2025!`.

---

## Scanning & Enumeration
- Using the provided credentials, we authenticated to SMB and enumerated the available shares. The `DEV` share stood out, although our account did not have read access to it at this stage.
  ![SMB_Levi1.png](SMB_Levi1.png)
- We then ran BloodHound against the domain to map potential privilege-escalation paths.
  ![Bloodhound.png](Bloodhound.png)
- Reviewing the collected data, we found that `levi.james` is a member of the HR group, which holds `GenericWrite` permissions over the Developers group.
  ![GenericWrite.png](GenericWrite.png)

---

## Exploitation
- Leveraging this `GenericWrite` permission, we added `levi.james` to the Developers group.
  ![AddGroupMember.png](AddGroupMember.png)
- With the new group membership in place, we re-enumerated the shares using the same credentials and confirmed that our account now had read access to the `DEV` share.
  ![SMB_Levi2.png](SMB_Levi2.png)
- Authenticating to the `DEV` share, we found the KeePassXC installer (`KeePassXC-2.7.9-Win64.msi`), an empty `Projects` folder, and a KeePass database file (`recovery.kdbx`).
  ![DEV.png](DEV.png)
- We downloaded `recovery.kdbx` to our machine and attempted to open it, but the database was password-protected.
  ![KeePass1.png](KeePass1.png)
- We therefore used `keepass2john` to extract the password hash and recovered the master password using John the Ripper.
  ![KeePass2.png](KeePass2.png)
- With the master password recovered, we opened `recovery.kdbx` and found several stored credentials.
  ![KeePass3.png](KeePass3.png)
- Spraying these usernames and passwords against SMB, we confirmed that the credentials for `ant.edwards` were valid.
  ![Ant_Password.png](Ant_Password.png)
- Returning to BloodHound, we found that `ant.edwards` is a member of the Senior Devs group, which holds `GenericAll` permissions over the user `adam.silver`.
  ![GenericAll.png](GenericAll.png)
- Leveraging this `GenericAll` permission, we reset `adam.silver`'s password and attempted to authenticate over WinRM, which returned an error.
  ![Error.png](Error.png)
- The error indicated an authorization failure rather than an invalid-password failure. Since the password reset itself had completed successfully, this suggested that the account was disabled rather than the credentials being incorrect. We checked `adam.silver`'s `userAccountControl` attribute and confirmed that the `ACCOUNTDISABLE` flag was set. We then cleared this flag by setting `userAccountControl` to `512`, which represents a normal, enabled account.
  ![Enable_Account.png](Enable_Account.png)
- With the account enabled, we successfully authenticated over WinRM as `adam.silver` and retrieved the user flag.
  ![Adam.png](Adam.png)

---

## Privilege Escalation
- Further enumeration revealed a `C:\Backups` directory containing an archive named `site-backup-2024-12-30.zip`.
  ![Backups.png](Backups.png)
- After downloading and extracting the archive, we recovered credentials for `steph.cooper` from the `nms-auth-config.xml.bak` file.
  ![Steph_Password1.png](Steph_Password1.png)
- We verified these credentials against SMB and confirmed they were valid.
  ![Steph_Password2.png](Steph_Password2.png)
- We then authenticated over WinRM as `steph.cooper`.
  ![Steph.png](Steph.png)
- Enumerating `steph.cooper`'s `AppData` directory, we found a credential saved by the Windows Credential Manager, stored as a single encrypted blob (`C8D69EBE9A43E9DEBF6B5FBD48B521B9`) under `AppData\Roaming\Microsoft\Credentials\`.
  - The Windows Credential Manager stores saved credentials, such as those for network shares, websites, and RDP, as encrypted blobs.
  - These blobs are encrypted using DPAPI (the Data Protection API), so the blob alone is not enough to recover the credential.
  - Decryption requires the user's DPAPI master key, which is stored separately under `AppData\Roaming\Microsoft\Protect\<user-SID>\` and is itself unlocked using the user's password.
  ![Stored_Cred_BLOB.png](Stored_Cred_BLOB.png)
- We located the corresponding DPAPI master key (`556a2412-1275-4ccf-b721-e6a0b4f90407`) in the `Protect\<SID>\` directory.
  ![Master_Key.png](Master_Key.png)
- We downloaded both files to our machine and used `impacket-dpapi`. We first ran the `masterkey` module to decrypt the master key with `steph.cooper`'s password and SID, then ran the `credential` module to decrypt the blob with the recovered key. This revealed the credentials for `steph.cooper_adm`, an administrative account.
  ![Decrypted.png](Decrypted.png)
- Using these credentials, we authenticated over WinRM as `steph.cooper_adm` and retrieved the root flag from the Administrator's Desktop.
  ![Steph_ADM.png](Steph_ADM.png)
