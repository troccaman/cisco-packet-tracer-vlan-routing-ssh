# VLAN, Routing och SSH – Cisco Packet Tracer-labb

I den här labben har jag byggt en nätverkstopologi i Cisco Packet Tracer med två routrar, en switch och flera klienter. Topologin kopplar ihop Buffalo-sidan med Boston-sidan via en seriell WAN-länk mellan routrarna.

På Buffalo-sidan används en switch för klienterna i VLAN 10 och VLAN 20. Switchens management-IP är konfigurerad så att den går att nå via SSH. Router Buffalo fungerar som gateway för Buffalo-nätet och skickar trafik vidare mot Router Boston med hjälp av statisk routing.

Målet med labben var att få alla enheter att kunna nå varandra med ping och samtidigt öva på grundläggande nätverkskonfiguration. Labben gav även träning i VLAN, IP-adressering, default gateways, statisk routing, seriell WAN-länk, SSH och felsökning med hjälp av ping och kontrollkommandon.

---

## Topologi

### Enheter

| Enhet          | Funktion                                          |
| -------------- | ------------------------------------------------- |
| SwitchBuffalo  | Switch med VLAN och management-IP                 |
| Router Buffalo | Router mellan Buffalo LAN, Buffalo PC-nät och WAN |
| Router Boston  | Router mellan Boston LAN och WAN                  |
| VLAN10-PC      | Klient i VLAN 10                                  |
| VLAN20-PC      | Klient i VLAN 20                                  |
| Buffalo PC     | Klient direkt mot Router Buffalo Fa0/1            |
| Boston PC      | Klient direkt mot Router Boston Fa0/0             |

### Förenklad topologi

```mermaid
flowchart LR
    VLAN10["VLAN10-PC<br/>172.16.10.10/25<br/>GW: 172.16.10.126"]
    VLAN20["VLAN20-PC<br/>172.16.10.20/25<br/>GW: 172.16.10.126"]

    SW["SwitchBuffalo<br/>172.16.10.2"]

    RB["Router Buffalo<br/>Fa0/0: 172.16.10.126<br/>Fa0/1: 172.16.11.1<br/>S0/3/0: 172.16.10.194"]

    BUFFPC["Buffalo PC<br/>172.16.11.10"]

    RBO["Router Boston<br/>S0/3/0: 172.16.10.193<br/>Fa0/0: 172.16.10.190"]

    BOSTONPC["Boston PC<br/>172.16.10.130"]

    VLAN10 --> SW
    VLAN20 --> SW
    SW --> RB
    RB --> BUFFPC
    RB <-->|WAN| RBO
    RBO --> BOSTONPC
```

---

## IP-plan

| Enhet/interface       | IP-adress     | Mask            |
| --------------------- | ------------- | --------------- |
| SwitchBuffalo VLAN10  | 172.16.10.2   | 255.255.255.128 |
| VLAN10-PC             | 172.16.10.10  | 255.255.255.128 |
| VLAN20-PC             | 172.16.10.20  | 255.255.255.128 |
| Router Buffalo Fa0/0  | 172.16.10.126 | 255.255.255.128 |
| Router Buffalo Fa0/1  | 172.16.11.1   | 255.255.255.0   |
| Buffalo PC            | 172.16.11.10  | 255.255.255.0   |
| Router Buffalo S0/3/0 | 172.16.10.194 | 255.255.255.252 |
| Router Boston S0/3/0  | 172.16.10.193 | 255.255.255.252 |
| Router Boston Fa0/0   | 172.16.10.190 | 255.255.255.192 |
| Boston PC             | 172.16.10.130 | 255.255.255.192 |

---

## Default gateways

| Klient     | Gateway       |
| ---------- | ------------- |
| VLAN10-PC  | 172.16.10.126 |
| VLAN20-PC  | 172.16.10.126 |
| Buffalo PC | 172.16.11.1   |
| Boston PC  | 172.16.10.190 |

---

## Statiska routes

### Router Buffalo

```cisco
ip route 172.16.10.128 255.255.255.192 172.16.10.193
```

### Router Boston

```cisco
ip route 172.16.10.0 255.255.255.128 172.16.10.194
ip route 172.16.11.0 255.255.255.0 172.16.10.194
```

---

## SSH-test

SSH verifierades från klient mot switchens management-IP.

```text
ssh -l admin 172.16.10.2
```

Lösenord:

```text
cisco
```

---

## Autentisering

Följande autentiseringsuppgifter används i labbmiljön.

| Funktion         | Uppgift |
| ---------------- | ------- |
| Console password | class   |
| VTY password     | class   |
| SSH-användare    | admin   |
| SSH-lösenord     | cisco   |
| Enable secret    | cisco   |

---

## Verifiering

Följande tester genomfördes framgångsrikt.

### Från VLAN10-PC

```text
ping 172.16.10.2
ping 172.16.10.126
ping 172.16.10.194
ping 172.16.10.193
ping 172.16.10.190
ping 172.16.10.130
ping 172.16.11.1
ping 172.16.11.10
ping 172.16.10.20
```

### Från VLAN20-PC

```text
ping 172.16.10.2
ping 172.16.10.126
ping 172.16.10.194
ping 172.16.10.193
ping 172.16.10.190
ping 172.16.10.130
ping 172.16.11.1
ping 172.16.11.10
ping 172.16.10.10
```

### Från Buffalo PC

```text
ping 172.16.11.1
ping 172.16.10.126
ping 172.16.10.2
ping 172.16.10.194
ping 172.16.10.193
ping 172.16.10.190
ping 172.16.10.130
ping 172.16.10.10
ping 172.16.10.20
```

### Från Boston PC

```text
ping 172.16.10.190
ping 172.16.10.193
ping 172.16.10.194
ping 172.16.10.126
ping 172.16.10.2
ping 172.16.10.10
ping 172.16.10.20
ping 172.16.11.1
ping 172.16.11.10
```

---

## Kontrollkommandon

### Switch

```cisco
show vlan brief
show ip interface brief
show ip ssh
show running-config
```

### Routrar

```cisco
show ip interface brief
show ip route
show running-config
```

---

## Slutsats

Labben genomfördes framgångsrikt och samtliga enheter kunde kommunicera med varandra enligt den planerade topologin. VLAN, IP-adressering, statisk routing och SSH verifierades genom tester mellan klienter, switch och routrar.

Resultatet visar hur flera nät kan kopplas samman och administreras i Cisco Packet Tracer med hjälp av grundläggande nätverkskonfiguration och felsökning.

Följande funktioner verifierades:

- Kommunikation mellan VLAN10-PC och VLAN20-PC
- Kommunikation mellan Buffalo- och Boston-näten
- Kommunikation mellan samtliga klienter
- Kommunikation mellan samtliga routrar
- Kommunikation mellan klienter och switchens management-IP
- Statisk routing mellan Buffalo och Boston
- SSH-åtkomst till SwitchBuffalo

Samtliga pingtester genomfördes framgångsrikt utan paketförlust.

I den ursprungliga uppgiften användes trunk på switchport Fa0/24. Jag testade först den lösningen, men den fungerade inte tillsammans med den routerkonfiguration som användes i labben.

För att få nätverket att fungera korrekt sattes därför Fa0/24 som access-port i VLAN 10. Det blev en fungerande lösning där samtliga enheter kunde kommunicera med varandra.