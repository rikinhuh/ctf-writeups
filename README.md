# CTF writeups

Step-by-step walkthroughs of the boot-to-root machines I've solved, published on
[Medium](https://medium.com/@rikinhuh). Each one goes from recon to root: scanning, enumeration,
getting a foothold, then privilege escalation.

| Machine | Platform | Path to root | Writeup |
|---|---|---|---|
| **DC: 1** | VulnHub | netdiscover + Nmap → Drupal → Metasploit (`msfconsole`) → SUID `find` → root | [Read](https://medium.com/@rikinhuh/dc-1-4cd2d7e7c341) |
| **DC: 2** | VulnHub | WordPress → WPScan + CeWL wordlist → SSH → escape a restricted shell with `vi` → `sudo git` → root | [Read](https://medium.com/@rikinhuh/dc-2-vulnhub-walkthrough-by-rikin-e1ec74d3cbe2) |
| **symfonos: 1** | VulnHub | SMB shares (`smbclient`) → WordPress + `searchsploit` → SMTP → reverse shell → SUID binary → root | [Read](https://medium.com/@rikinhuh/symfonos-1-vulnhub-walkthrough-by-rikin-78224e35d04c) |
| **GoldenEye: 1** | VulnHub | Nmap → encoded credentials in `terminal.js` → Hydra on POP3 → reading mail → Moodle → `searchsploit` → reverse shell | [Read](https://medium.com/@rikinhuh/goldeneye-1-vulnhub-walkthrough-56bdd1601672) |
| **Mr Robot** | TryHackMe | `robots.txt` + gobuster → WordPress → WPScan + Hydra → PHP reverse shell → SUID binary → root | [Read](https://medium.com/@rikinhuh/mr-robot-ctf-f08d4d1c9a17) |

## How I work a box

1. **Find it and scan it:** `netdiscover`, then a full `nmap` scan with service versions.
2. **Enumerate everything:** web (directory brute-forcing, CMS scanners like WPScan), SMB, mail
   services, page source and `robots.txt`.
3. **Foothold:** a public exploit (`searchsploit`, Metasploit), or credentials from a wordlist or a leak.
4. **Stabilise the shell:** a Python PTY, or a netcat reverse shell.
5. **Escalate privileges:** SUID binaries, sudo rights, escaping restricted shells, GTFOBins.
6. **Write it up** so someone else can follow it.

## Coming next

AI / LLM security labs and writeups (Gandalf, Crucible, Gray Swan Arena). See
[ai-security-journey](https://github.com/rikinhuh/ai-security-journey).

---

All machines were solved in intentionally vulnerable lab environments (VulnHub, TryHackMe).
