# SOC Traffic Analysis Write-ups

I built this repo to practise reading real malicious traffic and writing it up the way a SOC
analyst would. Every exercise comes from [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/),
published by **Brad Duncan** (Unit 42, Palo Alto Networks).

I work through each capture myself in Wireshark, then write a short incident report: what
happened, when it happened, which host was affected, what the indicators are, and a Snort rule
to catch it next time.

---

## What is *not* in this repository

- **No packet captures.** No `.pcap` / `.pcapng` files are stored or redistributed here.
- **No malware samples.** No executables, archives or droppers of any kind.
- **No answer keys.** Every write-up is my own analysis, written before reading any published answers.

All source material stays on a dedicated analysis VM. Each write-up links to the original exercise
on malware-traffic-analysis.net, so download it from there.

Every indicator in this repository is **defanged** (`hxxp://`, `example[.]com`) so that nothing is
accidentally clickable or resolvable.

---

## Credit

All packet captures and exercises are the work of **Brad Duncan**, published at
malware-traffic-analysis.net. This repository contains only my own analysis and detection logic.

---

## Write-ups

| # | Exercise | Date | Threat | Key techniques |
|---|----------|------|--------|----------------|
| 01 | _in progress_ | | | |

---

## Report structure

Every write-up follows the same format:

1. **Executive summary**: what happened, in three sentences
2. **Timeline**: timestamped sequence of events
3. **Affected host**: IP, MAC, hostname, user account
4. **Indicators of compromise**: defanged domains, URLs, IPs, file hashes
5. **Detection**: a Snort rule written against the observed traffic
6. **Analyst notes**: what gave it away, and what I would check next

---

## Analysis environment

| Component | Version |
|---|---|
| Kali Linux | 2026.2 (VirtualBox, 4 GB RAM, 2 vCPU) |
| Wireshark | 4.6.6 |
| 7-Zip | 26.01 (p7zip-full) |

Samples are never executed. All analysis is static inspection of the capture inside the VM.

---

## Author

**Ali Shahbaz**, BEng (Hons) Cybersecurity, Edinburgh Napier University

Focus: SOC / blue-team work. Network traffic analysis, detection engineering, and incident
documentation.
