# Voleur Writeup - by Thammanant Thamtaranon

**Voleur** is a **Medium**-difficulty Windows machine hosted on Hack The Box.

---

## Reconnaissance

We began the engagement with a full TCP port scan using Nmap to identify open services and fingerprint the underlying operating system.

![Nmap_Scan.png](Nmap_Scan.png)

The scan identified a Windows Active Directory Domain Controller for the `voleur.htb` domain, with the following notable open ports:
* **53/tcp:** domain (Simple DNS Plus)
* **88/tcp:** kerberos-sec (Microsoft Windows Kerberos)
* **135/tcp:** msrpc (Microsoft Windows RPC)
* **139/tcp:** netbios-ssn
* **389/tcp & 3268/tcp:** ldap / Global Catalog
* **445/tcp:** microsoft-ds (SMB)
* **464/tcp:** kpasswd5
* **593/tcp:** ncacn_http (RPC over HTTP)
* **636/tcp & 3269/tcp:** LDAPS (tcpwrapped)
* **2222/tcp:** ssh (OpenSSH 8.2p1 Ubuntu)
* **5985/tcp:** http (Microsoft HTTPAPI httpd 2.0, WinRM)

- The SSH service on port 2222 runs on Ubuntu Linux rather than Windows, which suggests a Linux component such as WSL running alongside the Domain Controller.
- We generated a hosts file with NetExec and added the resulting `voleur.htb` and `dc.voleur.htb` entries to our `/etc/hosts` file.
  ![Host.png](Host.png)
- For this box, we were provided with the credentials `ryan.naylor : HollowOct31Nyt`.

---

## Scanning & Enumeration
- The enumeration output showed that NTLM authentication is disabled on the domain (`NTLM:False`), so all authentication must be performed over Kerberos. Because Kerberos is time-sensitive, we first synchronised our machine clock with the target.
  ![Set_Clock.png](Set_Clock.png)
- We then generated a `krb5.conf` file, which is the Kerberos configuration file that tells our tools the realm (domain) name and which KDC (the Domain Controller) to contact when requesting tickets.
  ![KRB5_Config.png](KRB5_Config.png)
- After that, we requested a TGT for the user `ryan.naylor`.
  ![Get_TGT.png](Get_TGT.png)
- Next, we enumerated the SMB shares using `ryan.naylor`'s credentials and found that we have read permission on the `IT` share.
  ![SMB_Ryan.png](SMB_Ryan.png)
- With the ticket, we accessed the `IT` share. The `--realm` flag tells smbclient which Kerberos realm (the `voleur.htb` domain) to authenticate against, so it uses our Kerberos ticket instead of NTLM. Inside the `IT` share, within the `First-Line Support` folder, we found the file `Access_Review.xlsx`, which we downloaded to our machine.
  ![IT.png](IT.png)
- Attempting to open it, we found that the file is password-protected.
  ![XLSX1.png](XLSX1.png)
- So we used `office2john` to convert the file into a hash and cracked it.
  ![XLSX2.png](XLSX2.png)
- With the password, we opened the spreadsheet and found many credentials inside. Note that the account for `Todd.Wolfe` has been deleted.
  ![XLSX3.png](XLSX3.png)
- With so many credentials and potential paths, we ran BloodHound for a clearer view.
  ![Bloodhound.png](Bloodhound.png)
- The BloodHound relationship shows that `svc_ldap` has `WriteSPN` over `svc_winrm` and is also a member of the `Restore_Users` group. With this, the path is clear: first we will perform targeted Kerberoasting to gain access to `svc_winrm`, then we will use `svc_ldap` to restore the `Todd.Wolfe` account.
  ![Relationship.png](Relationship.png)

---

## Exploitation
- With the plan in mind, we start by requesting the TGT for `svc_ldap` (we could also use `kinit` as shown above).
  ![SVC_LDAP_TGT.png](SVC_LDAP_TGT.png)
- We then perform a targeted Kerberoasting attack on `svc_winrm`. Because `svc_ldap` has `WriteSPN` over `svc_winrm`, we first assign the account a fake SPN (Service Principal Name), then request a service ticket for it.
  - When we request a service ticket (TGS) for an account that has an SPN, the KDC encrypts part of that ticket with a key derived from the service account's password. Since any authenticated user can request such a ticket, we can take it offline and crack it to recover the account's plaintext password.
  ![Kerberoasting.png](Kerberoasting.png)
- Now that we have the hash, we cracked it and recovered the password for `svc_winrm`.
  ![SVC_WinRM_Password.png](SVC_WinRM_Password.png)
- With the password, we authenticated over WinRM and captured the user flag.
  ![SVC_WinRM.png](SVC_WinRM.png)

---

## Privilege Escalation
- Following the plan, now that we are in as `svc_winrm`, our next goal is to restore the deleted `Todd.wolfe` account. Reading and restoring deleted objects requires membership of the `Restore_Users` group, which `svc_winrm` is not part of but `svc_ldap` is, so we first switch to `svc_ldap` by uploading `RunasCs.exe`. RunasCs runs a command as another user given that user's credentials, similar to `su` in Linux or the built-in `runas` on Windows.
  ![RunasCS.png](RunasCS.png)
- We then ran `RunasCs.exe` with the `svc_ldap` credentials to connect back to our machine and caught the reverse shell as `svc_ldap`.
  ![SVC_LDAP.png](SVC_LDAP.png)
- As `svc_ldap`, we queried the Active Directory Recycle Bin for deleted user objects and found the GUID of the deleted `Todd.wolfe` account, which had been removed from the Second-Line Support Technicians OU.
  ![Recycle_Bin.png](Recycle_Bin.png)
- We then restored the user account using its GUID.
  ![Restored.png](Restored.png)
- Using the password for `Todd.wolfe` disclosed earlier in the access review, we ran `RunasCs.exe` again as `Todd.wolfe` and caught the reverse shell.
  ![Todd.png](Todd.png)
- As `Todd.wolfe` is a member of Second-Line Support, he has access to his archived profile under the `IT` share's `Second-Line Support\Archived Users` folder. Inside it we found a credential saved by the Windows Credential Manager, stored as an encrypted blob.
  - The Windows Credential Manager stores saved credentials as encrypted blobs. These blobs are encrypted with DPAPI, so the blob alone is not enough to recover the credential.
  - Decryption requires the user's DPAPI master key, which is stored separately under `AppData\Roaming\Microsoft\Protect\<user-SID>\` and is unlocked using the user's password.
  ![Credential_BLOB.png](Credential_BLOB.png)
  - We located the corresponding DPAPI master key (`08949382-134f-4c63-b93c-ce52efc0aa88`) under the `Protect\<SID>\` directory.
  ![Master_Key.png](Master_Key.png)
- Using `impacket-dpapi`, we decrypted the master key with Todd Wolfe's password, then used the recovered key to decrypt the blob. This revealed a stored credential for `jeremy.combs`.
  ![Decrypted.png](Decrypted.png)
- As a member of Third-Line Support, `jeremy.combs` has access to the Third-Line Support folder, so we authenticated over WinRM as `jeremy.combs` and browsed it. Inside we found an SSH private key belonging to an unknown user, a note about a part-configured WSL setup, and a `Backups` folder that we could not open.
  ![ID_RSA.png](ID_RSA.png)
- So we decoded the private key and read the readable text portion, which showed that this SSH private key belongs to `svc_backup`.
  ![Key_Owner.png](Key_Owner.png)
- With the SSH private key, we authenticated over SSH to the Linux (WSL) instance on port 2222 as `svc_backup`.
  ![SVC_Backup.png](SVC_Backup.png)
- Within the WSL session, we navigated to the `Backups` folder we could not open earlier. Inside it we found:
  - `ntds.dit`, the Active Directory database file, which stores every domain object along with all account password hashes.
  - the `SECURITY` hive, a registry hive that stores LSA secrets such as service account passwords and cached credentials.
  - the `SYSTEM` hive, a registry hive that contains the boot key needed to decrypt the hashes inside `ntds.dit`.
  - With these files, we can dump the credentials for the entire domain.
  ![AD_Credentials.png](AD_Credentials.png)
- We then downloaded these files to our machine over SCP and used `impacket-secretsdump` to dump the whole domain's credentials.
  ![Hashes.png](Hashes.png)
- With the `Administrator` hash, we used `impacket-psexec` to gain a SYSTEM shell on the machine and captured the root flag.
  ![NT_AUTHORITY.png](NT_AUTHORITY.png)
