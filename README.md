# Horizon Med Diagnostics Kft. – Vizsgaremek

Rövid, Packet Tracer-kompatibilis hálózati és rendszerarchitektúra-terv egy budapesti magán-egészségügyi diagnosztikai hálózathoz (~180–220 fő). A belső tartomány `horizonmed.local`, a telephelyek hub-and-spoke módon, egy köztes ISP-n keresztüli Site-to-Site IPsec VPN-nel kapcsolódnak, helyi DHCP-vel és teljes X. kerületi (MDF) IPv6 dual-stack pilottal.

## Cég leírása
A **Horizon Med Diagnostics Kft.** laborvizsgálatokkal, képalkotó diagnosztikával (MRI/CT/PACS), járóbeteg-ellátással, időpontfoglalással és telefonos panaszkezeléssel/ügyfélszolgálattal foglalkozik. A szegmentált VLAN-kiosztás, a tűzfal/ACL-szabályok és a VPN a betegadatok védelmét és az üzletmenet folytonosságát támogatják.

## Telephelyek
* **MDF – X. kerület (Kőbánya), HQ:** fő szerverpark, tűzfal, redundáns mag (EtherChannel/STP), helyi DHCP, teljes IPv6 dual-stack pilot (`VLAN 10, 20, 30, 40, 50, 60`).
* **IDF-1 – XI. kerület (Újbuda), Rendelő és Call Center:** tisztán IPv4, helyi DHCP, VoIP és elkülönített páciens Wi-Fi, IPsec VPN az MDF felé (`VLAN 10, 20, 25, 99`).
* **IDF-2 – XIII. kerület (Angyalföld), Laboratórium és Vérvétel:** tisztán IPv4, helyi DHCP, helyi IoMT és páciens Wi-Fi, IPsec VPN az MDF felé (`VLAN 10, 35, 99`).

## Csapattagok és szerepek
* **[Hegedüs András Ádám** – Hálózati architektúra, VLAN/IPv6-tervezés és Packet Tracer topológia
* **[Kardos Attila Miron]** – WAN/IPsec VPN, NAT/ACL és biztonsági szabályok

## Repó felépítése
* `README.md` – projektáttekintés, telephelyek, csapat és mappastruktúra.
* `halozat/cimzes/` – IPv4/IPv6 címzési terv és DHCP-kiosztások.
* `halozat/topologia/` – a `horizonmed.pkt` Packet Tracer fájl.
* `halozat/configok/` – mentett eszközkonfigurációk és minták.
* `szerverek/` – VM-es és szimulált szerverszolgáltatások leírása.
* `dokumentacio/` – követelménykövetés és műszaki jegyzetek.
* `teszteles/` – tesztterv és ellenőrzési eredmények.
