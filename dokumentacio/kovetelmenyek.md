7. A hálózati követelmények listája, mindegyiknél jelölve, hogy kész, folyamatban vagy nincs elkezdve:
- legalább három telephely – **folyamatban** (MDF X. ker, IDF-1 XI. ker, IDF-2 XIII. ker megtervezve, a topológiában még nincs véglegesítve)
- legalább egy telephelyen több VLAN – **folyamatban** (VLAN- és címzési terv megvan, switch-konfigok még hiányoznak)
- redundáns kapcsolatok a második és a harmadik rétegben – **nincs elkezdve** (EtherChannel/STP és L3/router tartalék tervezve, még nincs beállítva)
- IPv4- és IPv6-címzés – **folyamatban** (IPv4 séma és MDF dual-stack pilot megtervezve, eszközökön még nincs kiosztva)
- vezeték nélküli hálózat – **nincs elkezdve** (WLC/AP és VLAN 99 elkülönítés tervezve, még nincs konfigurálva)
- statikus és dinamikus forgalomirányítás – **nincs elkezdve** (alap útvonalak tervezve, dinamikus routing még nincs eldöntve/beállítva)
- statikus és dinamikus címfordítás – **nincs elkezdve** (PAT/NAT és VPN-kivétel tervezve, még nincs konfigurálva)
- WAN-kapcsolatok a telephelyek között – **nincs elkezdve** (köztes ISP-s hub-and-spoke terv megvan, még nincs bekötve)
- VPN-kapcsolat – **nincs elkezdve** (Site-to-Site IPsec terv megvan, még nincs beállítva)
- biztonsági beállítások a forgalomirányítókon – **nincs elkezdve**
- hardveres tűzfal – **nincs elkezdve**
```[cite: 3]

### Gyors teendő, ha most akartok rajta haladni
1. Töltsd fel ezt a listát a repóba (`dokumentacio/kovetelmenyek.md` vagy a fő dokumentumba).
2. A **Packet Tracer** fájlban először csak a **3 telephely alapját** (MDF, IDF-1, IDF-2 + ISP) és 1-2 VLAN-t rakjatok össze – attól rögtön átmegy több sor is „nincs elkezdve”-ből „folyamatban”-ba.

Ha a csapatból valaki más viszi a szerver/VM részt, érdemes oda is külön „folyamatban / nincs elkezdve” jelölést tenni, hogy ne keveredjen a hálózati állapottal.
