# 9. Netzwerk: Routing, Switching, Firewall und VPN

## Ziel

Das Labornetz wird wie ein kleines Unternehmens- oder Schulnetz aufgebaut: getrennte Netzsegmente (VLANs), eine Firewall als Router dazwischen, feste Regeln, welches Segment mit welchem sprechen darf, und ein VPN-Zugang von außen. Ergänzend werden Routing und Switching in Cisco Packet Tracer geübt.

Abgedeckte Themen: LAN, WAN, WLAN, VPN, Firewall, Switches und Router, Netzwerkarchitektur, Routing und Switching.

## Zielarchitektur

```mermaid
flowchart LR
    I((Internet)) --- H[Host NBY1Y7<br/>LabNat]
    H --- S1[LabSwitch<br/>10.10.10.0/24<br/>Server-Netz]
    S1 --- W[wazuh01<br/>10.10.10.10]
    S1 --- Z[zammad01<br/>10.10.10.20]
    S1 ---|WAN 10.10.10.254| F[fw01<br/>OPNsense]
    F ---|Trunk 802.1Q| S2[LabSegmente<br/>privater Switch]
    S2 --- V20[VLAN 20 Clients<br/>10.10.20.0/24<br/>client01]
    S2 --- V30[VLAN 30 Gäste/Schüler<br/>10.10.30.0/24]
    VPN[WireGuard-Client<br/>Host] -. VPN 10.10.99.0/24 .-> F
```

| Netz | VLAN | Adressbereich | Gateway | Zweck |
| --- | --- | --- | --- | --- |
| Server-Netz | – | 10.10.10.0/24 | 10.10.10.1 (Host/NAT) | `wazuh01`, `zammad01`, WAN-Seite der Firewall |
| Clients | 20 | 10.10.20.0/24 | 10.10.20.1 (`fw01`) | `client01` und weitere Arbeitsplätze |
| Gäste/Schüler | 30 | 10.10.30.0/24 | 10.10.30.1 (`fw01`) | Gerät ohne Zugriff auf Server und Clients |
| VPN | – | 10.10.99.0/24 | 10.10.99.1 (`fw01`) | Fernzugriff per WireGuard |

## Schritt 1: Firewall-VM `fw01` mit OPNsense

- OPNsense (Open Source, FreeBSD-basiert) als Generation-2-VM, 2 vCPU, 2 GB RAM, 20 GB; Secure Boot ausschalten.
- Zwei Netzwerkkarten: `WAN` an `LabSwitch` (feste IP 10.10.10.254, Gateway 10.10.10.1), `LAN` an einen neuen privaten Switch `LabSegmente`.

```powershell
New-VMSwitch -SwitchName "LabSegmente" -SwitchType Private
Add-VMNetworkAdapter -VMName fw01 -SwitchName "LabSegmente" -Name "Trunk"
Set-VMNetworkAdapterVlan -VMName fw01 -VMNetworkAdapterName "Trunk" -Trunk -AllowedVlanIdList "20,30" -NativeVlanId 0
```

- In OPNsense unter **Interfaces → Other Types → VLAN** die VLANs 20 und 30 auf der Trunk-Schnittstelle anlegen, IP-Adressen 10.10.20.1/24 und 10.10.30.1/24 vergeben, DHCP je VLAN aktivieren.

## Schritt 2: `client01` in VLAN 20

```powershell
Connect-VMNetworkAdapter -VMName client01 -SwitchName "LabSegmente"
Set-VMNetworkAdapterVlan -VMName client01 -Access -VlanId 20
```

`client01` bekommt seine Adresse jetzt per DHCP von `fw01` (10.10.20.x).

## Schritt 3: Routing zwischen den Netzen

Damit `wazuh01` die echte Client-Adresse sieht, wird zwischen Client- und Server-Netz **nicht** per NAT übersetzt, sondern geroutet:

- OPNsense: **Firewall → NAT → Outbound** auf „Hybrid“; Regel „kein NAT“ für Ziel 10.10.10.0/24.
- Rückweg auf `wazuh01` (statische Route):

```bash
sudo nmcli connection modify eth0 +ipv4.routes "10.10.20.0/24 10.10.10.254"
sudo nmcli connection up eth0
ip route
```

- Den Wazuh-Agenten auf `client01` auf 10.10.10.10 belassen; die Verbindung läuft jetzt über die Firewall.

## Schritt 4: Firewall-Regeln

| Von | Nach | Erlaubt | Begründung |
| --- | --- | --- | --- |
| VLAN 20 Clients | `wazuh01` | TCP 1514, 1515 | Wazuh-Agent |
| VLAN 20 Clients | Internet | HTTP/HTTPS, DNS | normale Nutzung |
| VLAN 30 Gäste | Internet | HTTP/HTTPS, DNS | nur Internet |
| VLAN 30 Gäste | Server- und Client-Netz | **nichts** | Trennung wie im Schul-WLAN |
| VPN | Server-Netz | SSH 22, HTTPS 443 | Administration aus der Ferne |

Test: Von einem Gerät in VLAN 30 darf `wazuh01` nicht erreichbar sein; im Firewall-Protokoll von OPNsense erscheint die Blockierung. Optional werden die Firewall-Logs per Syslog an Wazuh geschickt.

## Schritt 5: VPN mit WireGuard

- OPNsense: **VPN → WireGuard**, Instanz mit Tunnelnetz 10.10.99.0/24, Port 51820/UDP.
- Auf dem Host den WireGuard-Client einrichten und eine Verbindung zum Tunnel aufbauen.
- Test: Über den Tunnel erreicht der Host das Wazuh-Dashboard, ohne direkte Route ins Server-Netz.

## Schritt 6: Routing und Switching in Cisco Packet Tracer

Ergänzend zum Hyper-V-Labor, weil sich echte Cisco-Befehle und WLAN dort besser üben lassen (Packet Tracer 8.2.2 ist installiert):

1. Zwei Switches, ein Router: VLAN 20 und 30, **Trunk (802.1Q)** zwischen den Switches, **Inter-VLAN-Routing** per „Router-on-a-Stick“.
2. Zwei Router mit **statischem Routing**, danach dasselbe mit **OSPF**.
3. **Spanning Tree** beobachten: redundante Verbindung zwischen zwei Switches, blockierten Port finden.
4. **WLAN**: Access Point mit WPA2, getrenntes Gäste-WLAN im VLAN 30.
5. **DHCP** auf dem Router je VLAN, Prüfung mit `show ip interface brief`, `show vlan brief`, `show ip route`.

Die `.pkt`-Dateien und Screenshots kommen in `netzwerk/packet-tracer/`.

## Prüfliste

- [ ] `fw01` läuft, WAN erreicht das Internet
- [ ] VLAN 20 und 30 mit DHCP
- [ ] `client01` in VLAN 20, Wazuh-Agent weiter **active**
- [ ] Statische Route auf `wazuh01`, Agent-Adresse ist 10.10.20.x
- [ ] Firewall-Regeln getestet, Blockierung aus VLAN 30 im Protokoll sichtbar
- [ ] WireGuard-Zugang vom Host
- [ ] Packet-Tracer-Übungen 1–5 dokumentiert

## Notizen

_Hier eigene Beobachtungen, Probleme und Lösungen festhalten._
