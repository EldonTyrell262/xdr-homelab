# XDR-Home-Lab: Endpoint-Sicherheit mit Wazuh und Sophos XDR

Ein Lernprojekt, in dem ich eine kleine Unternehmensumgebung unter Hyper-V aufbaue und mit zwei XDR-Lösungen absichere: dauerhaft mit **Wazuh** (Open Source) und später für 30 Tage mit **Sophos XDR** (Testversion, geplant). Ziel ist, Sicherheitsvorfälle zu erkennen, zu analysieren und nachvollziehbar zu bearbeiten.

## Was dieses Projekt zeigen soll

Was davon bereits umgesetzt ist, steht unter [Stand](#stand) und [Fortschritt](#fortschritt).

- Aufbau einer XDR/SIEM-Plattform und Verteilung von Agenten auf Windows und Linux
- Erkennung typischer Angriffsmuster mit harmlosen, reproduzierbaren Testszenarien
- Eigene Erkennungsregeln, zugeordnet zu MITRE ATT&CK
- Automatisierung mit PowerShell (Agentenbericht über die Wazuh-API, Testszenarien)
- Bearbeitung von Vorfällen nach einem festen Ablauf (Playbook)
- Vergleich einer Open-Source-Lösung mit einer kommerziellen XDR-Plattform
- Ticketsystem Zammad: Alarme werden automatisch zu Tickets für die Bearbeitung im IT-Support
- Netzwerk: segmentiertes Netz mit VLANs, Firewall (OPNsense) als Router, Firewall-Regeln und VPN; Routing & Switching in Cisco Packet Tracer

## Aufbau

| VM | System | Ressourcen | Rolle |
| --- | --- | --- | --- |
| `wazuh01` | Red Hat Enterprise Linux 10 | 4 vCPU, 8 GB RAM | Wazuh-Server, Indexer, Dashboard (Wazuh 4.14) |
| `client01` | Windows 11 Pro Education | 2 vCPU, 4 GB RAM, 64 GB | Arbeitsplatz mit Wazuh-Agent, Sysmon, später Sophos-Agent |
| `zammad01` | Ubuntu Server 26.04 | 2 vCPU, 6 GB RAM, 40 GB | Ticketsystem Zammad (in Vorbereitung) |
| `DC01` | Windows Server 2025 | 2 vCPU, bis 4 GB RAM, 60 GB | Domänencontroller `lab.local`, siehe [m365-intune-lab](https://github.com/EldonTyrell262/m365-intune-lab/blob/main/docs/06-domaene-und-gpo-softwareverteilung.md); noch ohne Wazuh-Agent |

Die VMs hängen am internen Switch `LabSwitch` (10.10.10.0/24) mit NAT über den Host. Details: [docs/01-architektur.md](docs/01-architektur.md)

## Stand

Wazuh 4.14 läuft auf `wazuh01`. Der Windows-11-Client `client01` ist mit Agent und Sysmon angebunden; die erste CIS-Konfigurationsprüfung ergab 24 % (114 von 482 Prüfungen bestanden). Testszenario T1 (EICAR) wurde erkannt (Regel 62123, Stufe 12), T2 (Brute Force) über die eigene Korrelationsregel 100110 (Stufe 12). T3 (kodierte PowerShell) erkannte bereits die Standardregel 92057 (Stufe 12) – die eigene Regel 100100 griff nicht, das wird noch untersucht.

![Wazuh-Dashboard nach der Installation](docs/img/01-dashboard.png)

## Zeitplan

Stand: 23.12.2026. Der ursprüngliche Plan bis 18.12.2026 wurde zugunsten von Domäne, PXE und Intune verschoben.

| Zeitraum | Ziel | Status |
| --- | --- | --- |
| 19.–20.11.2026 | Projektgerüst, `wazuh01` mit RHEL 10, Wazuh 4.14 installiert, Fehleranalyse dokumentiert | erledigt |
| 20.–21.11.2026 | Windows-11-VM `client01`, Wazuh-Agent und Sysmon, Testszenarien T1–T3 | erledigt (21.11.) |
| ab 26.11.2026 | Ticketsystem Zammad: VM `zammad01` mit Ubuntu Server angelegt; Installation und Einrichtung (Gruppen, SLAs, Textbausteine, Wissensdatenbank) offen | in Arbeit |
| 12./13.12.2026 | Windows-Domäne `lab.local` mit `DC01`, `client01` aufgenommen (dokumentiert in [m365-intune-lab](https://github.com/EldonTyrell262/m365-intune-lab)) | erledigt |
| 2027 | Netzwerk: Firewall OPNsense, VLANs, Routing, Firewall-Regeln, WireGuard-VPN; Routing & Switching in Cisco Packet Tracer | geplant (verschoben) |
| 2027 | Anbindung Wazuh → Zammad, Tests mit automatischer Ticketerstellung; Sophos XDR (30 Tage) starten | geplant (verschoben) |
| 2027 | Vergleich Wazuh/Sophos XDR, Fazit; Dokumentation abschließen: Architekturdiagramm, Ergebnisse, „Was ich gelernt habe“ | geplant (verschoben) |

## Inhalt

| Ordner | Inhalt |
| --- | --- |
| [docs/](docs/) | Schritt-für-Schritt-Dokumentation |
| [config/](config/) | Konfigurationsausschnitte für Wazuh-Agent und Sysmon |
| [rules/](rules/) | Eigene Wazuh-Erkennungsregeln |
| [scripts/](scripts/) | PowerShell-Skripte für Bericht und Testszenarien |
| [playbooks/](playbooks/) | Ablauf zur Bearbeitung von Sicherheitsvorfällen |
| [integrations/](integrations/) | Anbindung Wazuh → Zammad |

## Fortschritt

- [x] 1. Hyper-V-Netz und VMs anlegen – `wazuh01` und `client01` laufen ([docs/01-architektur.md](docs/01-architektur.md))
- [x] 2. Wazuh installieren ([docs/02-wazuh-installation.md](docs/02-wazuh-installation.md))
- [x] 3. Agenten und Sysmon einrichten ([docs/03-agenten.md](docs/03-agenten.md))
- [x] 4. Testszenarien durchführen und dokumentieren ([docs/04-testszenarien.md](docs/04-testszenarien.md))
- [ ] 5. Eigene Regeln testen ([rules/local_rules.xml](rules/local_rules.xml))
- [ ] 6. Sophos XDR 30 Tage testen ([docs/05-sophos-xdr.md](docs/05-sophos-xdr.md))
- [ ] 7. Vergleich und Fazit ([docs/06-vergleich.md](docs/06-vergleich.md))
- [ ] 8. Ticketsystem Zammad aufbauen und an Wazuh anbinden ([docs/07-ticketsystem.md](docs/07-ticketsystem.md)) – VM und Skript vorbereitet, Installation und Test offen
- [ ] 9. Netzwerk mit VLANs, Firewall, Routing und VPN ([docs/09-netzwerk.md](docs/09-netzwerk.md))

## Sicherheitshinweis

Alle Testszenarien sind harmlos (zum Beispiel die EICAR-Testdatei) und laufen ausschließlich in einer isolierten Laborumgebung. Es wird keine echte Schadsoftware verwendet. Zugangsdaten, IP-Adressen außerhalb des Labors und Screenshots mit persönlichen Daten gehören nicht in dieses Repository.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
