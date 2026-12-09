# Network PCAP Analysis - 2020-12-03 Traffic Analysis Quiz

## Incident Overview
Investigasi lalu lintas jaringan dari sampel `2020-12-03-traffic-analysis-quiz.pcap` untuk mengidentifikasi aktivitas komunikasi Command & Control (C2) malware serta host yang terdampak.

## Victim & Attacker Details
- **Victim IP:** `10.12.1.101`
- **Victim MAC Address:** `10:c5:95:2b:13:05` (Lenovo)
- **Victim Hostname & User:** `DESKTOP-NATURAL` / `MRNATURAL` (Domain: `fabulous.dale`)
- **Attacker / C2 IP:** `206[.]189[.]56[.]140` (Port: `443` / TCP)
- **Suspicious Domain:** `wendi4kcash[.]top`
- **Initial C2 Connection:** `2020-12-01 23:44:12 UTC` (Packet #2300 / Time: `199.26s`)

## Technical Findings
1. **DNS Resolution & C2 Beaconing:** Host korban melakukan kueri DNS berulang setiap ~5 menit (300 detik) ke domain mencurigakan `wendi4kcash[.]top` yang teresolusi ke alamat IP `206[.]189[.]56[.]140`.
2. **Traffic Volume & Encrypted C2 Channel:** Berdasarkan statistik IPv4 Conversations, komunikasi antara `10.12.1.101` dan `206[.]189[.]56[.]140` mencatat volume transfer terbesar (3 MB / 3.338 paket) melalui port `443` (HTTPS/TLS).
3. **TCP 3-Way Handshake:** Terkonfirmasi koneksi TCP penuh (`SYN` → `SYN, ACK`) antara `10.12.1.101` dan `206[.]189[.]56[.]140` pada port `443` yang berulang secara periodik sebagai aktivitas C2 beaconing.

## Wireshark Evidence
![DNS C2 Resolution](./dns-evidence.png)
![TCP Handshake & Beaconing](./tcp-handshake.png)
