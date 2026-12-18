# Horizon Med Diagnostics Kft. – Címzési terv

A dokumentum a **Horizon Med Diagnostics Kft.** három budapesti telephelyének egységes IPv4- és (az MDF-en futó) IPv6-címzési, átjáró-, szerver- és DHCP-kiosztását tartalmazza.

## 1. Címzési alapelvek
- **Belső tartomány:** `horizonmed.local`
- **Telephelykódok:** `10` = MDF (X. kerület), `11` = IDF-1 (XI. kerület), `13` = IDF-2 (XIII. kerület)
- **IPv4-séma:** `10.<telephely>.<VLAN>.0/24` (ahol indokolt: `/23`)
- **IPv6-séma (pilot):** `2001:db8:10:<VLAN>::/64` – kizárólag az **MDF (X. kerület)** dual-stack VLAN-jain
- **Átjáró-konvenció:** `.1` (IPv4), `::1` (IPv6)
- **WAN / VPN:** pont-közötti `/30` címek az `ISP` és a peremrouterek között; Site-to-Site IPsec VPN az IPv4 belső tartományok között (`VLAN 99` kivételével)

## 2. VLAN- és alhálózati táblázat

| Szint | Telephely | VLAN | Funkció | IPv4 alhálózat | Maszk | Gateway (IPv4) | IPv6 prefix (pilot) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| MDF | X. ker (HQ) | 10 | Vezetőség & Admin | `10.10.10.0/24` | `255.255.255.0` | `10.10.10.1` | `2001:db8:10:10::/64` |
| MDF | X. ker (HQ) | 20 | IT & Menedzsment | `10.10.20.0/24` | `255.255.255.0` | `10.10.20.1` | `2001:db8:10:20::/64` |
| MDF | X. ker (HQ) | 30 | Orvosi gépek (IoMT / PACS) | `10.10.30.0/24` | `255.255.255.0` | `10.10.30.1` | `2001:db8:10:30::/64` |
| MDF | X. ker (HQ) | 40 | CCTV & Beléptetés | `10.10.40.0/24` | `255.255.255.0` | `10.10.40.1` | `2001:db8:10:40::/64` |
| MDF | X. ker (HQ) | 50 | Belső szerverek | `10.10.50.0/24` | `255.255.255.0` | `10.10.50.1` | `2001:db8:10:50::/64` |
| MDF | X. ker (HQ) | 60 | DMZ (Betegportál) | `10.10.60.0/24` | `255.255.255.0` | `10.10.60.1` | `2001:db8:10:60::/64` |
| IDF-1 | XI. ker | 10 | Rendelők & Recepció | `10.11.10.0/24` | `255.255.255.0` | `10.11.10.1` | – |
| IDF-1 | XI. ker | 20 | Call center / Panasz | `10.11.20.0/23` | `255.255.254.0` | `10.11.20.1` | – |
| IDF-1 | XI. ker | 25 | VoIP | `10.11.25.0/24` | `255.255.255.0` | `10.11.25.1` | – |
| IDF-1 | XI. ker | 99 | Páciens Wi-Fi | `10.11.98.0/23` | `255.255.254.0` | `10.11.98.1` | – |
| IDF-2 | XIII. ker | 10 | Vérvétel & Labor-PC | `10.13.10.0/24` | `255.255.255.0` | `10.13.10.1` | – |
| IDF-2 | XIII. ker | 35 | Mintakezelő / IoMT | `10.13.35.0/24` | `255.255.255.0` | `10.13.35.1` | – |
| IDF-2 | XIII. ker | 99 | Páciens Wi-Fi | `10.13.98.0/23` | `255.255.254.0` | `10.13.98.1` | – |

## 3. WAN / ISP és VPN peer címek

| Kapcsolat | Alhálózat | ISP oldal | Telephelyi oldal | Megjegyzés |
| :--- | :--- | :--- | :--- | :--- |
| ISP ↔ MDF (X. ker) | `203.0.113.0/30` | `203.0.113.1` | `203.0.113.2` | Hub VPN-végpont (`R1-HQ` / `FW1`) |
| ISP ↔ IDF-1 (XI. ker) | `203.0.113.4/30` | `203.0.113.5` | `203.0.113.6` | Spoke 1 VPN-végpont (`R3-XI`) |
| ISP ↔ IDF-2 (XIII. ker) | `203.0.113.8/30` | `203.0.113.9` | `203.0.113.10` | Spoke 2 VPN-végpont (`R4-XIII`) |

## 4. Fix (statikus) címek – MDF

| Eszköz / Szerep | VLAN | IPv4-cím | IPv6-cím (pilot) | Megjegyzés |
| :--- | :--- | :--- | :--- | :--- |
| `SRV-CORE` | 50 | `10.10.50.10` | `2001:db8:10:50::10` | AD/DNS (VM), PT-ben DNS/TFTP/FTP |
| `SRV-BACKUP` | 50 | `10.10.50.20` | `2001:db8:10:50::20` | Mentés és config-archiválás |
| `SRV-WEB` | 60 | `10.10.60.10` | `2001:db8:10:60::10` | DMZ betegportál (statikus NAT) |
| `SW-CORE1` / `SW-CORE2` | 20 | `.2` / `.3` | `::2` / `::3` | Menedzsment (SSH) |
| `WLC` | 20 | `10.10.20.10` | `2001:db8:10:20::10` | Vezeték nélküli vezérlő |

## 5. Helyi DHCP-kiosztási szabályok

- **Kizárt tartományok:** `.1` (gateway), `.2–.30` (hálózati eszközök, nyomtatók, szerverek, fix IoMT)
- **Belső DNS (`VLAN 10`, `20`, `25`, `35`):** `10.10.50.10` (`horizonmed.local`)
- **Páciens Wi-Fi (`VLAN 99`):** külön pool (`10.11.98.0/23` és `10.13.98.0/23`), nincs belső AD-DNS, nincs VPN-forgalom
- **IDF-1 (`R3-XI`) scope-ok:** `VLAN 10` (`/24`), `VLAN 20` (`/23`), `VLAN 25` (`/24`), `VLAN 99` (`/23`)
- **IDF-2 (`R4-XIII`) scope-ok:** `VLAN 10` (`/24`), `VLAN 35` (`/24`), `VLAN 99` (`/23`)

## 6. NAT / ACL megjegyzések

- **NAT exempt (VPN):** `10.10.0.0/16` ↔ `10.11.0.0/16` és `10.13.0.0/16` (`VLAN 99` kivételével)
- **Kimenő PAT:** `VLAN 99` és a VPN-en kívüli internetes forgalom a WAN-interfészen
- **IPv6 ACL (MDF):** `VLAN 20` (IT) menedzsment és a `VLAN 30` / `VLAN 60` közötti forgalom szűrése
