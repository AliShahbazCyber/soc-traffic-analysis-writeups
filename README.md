# SOC Traffic Analysis Write-ups

Practice write-ups from the traffic analysis exercises on
[malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/), run by Brad Duncan (Unit 42).

I'm a cybersecurity student going for a SOC role, and reading pcaps is the skill I wanted to drill.
So I pick an exercise, open it in Wireshark, work out what actually happened, and write it up like
a handover report. Then I try to write a Snort rule that would have caught it.

## What's in here

One folder per exercise. Each report covers:

- a short summary of what happened
- a timeline
- the affected host (IP, MAC, hostname, user)
- IOCs, defanged
- a Snort rule
- my own notes on what tipped me off

## What's not in here

No pcaps, no malware samples, no zip files. Those stay on my VM. Each write-up links back to the
original exercise, so if you want the capture, go get it from Brad's site.

I also don't open the answer PDFs until I've finished my own analysis. Otherwise there's no point
doing it.

All IOCs are defanged (`hxxp://`, `example[.]com`).

## Credit

The pcaps and the exercises are Brad Duncan's work. Everything here is just my analysis of them.

## Write-ups

| # | Exercise | Date | Threat | Techniques |
|---|----------|------|--------|------------|
| 01 | in progress | | | |

## Setup

Kali 2026.2 in VirtualBox (4 GB RAM, 2 CPUs), Wireshark 4.6.6, 7-Zip 26.01.
Nothing is ever executed, it's all static analysis of the capture file.

## About me

Ali Shahbaz, BEng (Hons) Cybersecurity at Edinburgh Napier.
Looking for SOC / blue team work.
