
# Windows Server 2025 – Oppsett, konfigurasjon og sikkerhet

## 1. Innledning

I dette prosjektet har jeg planlagt, konfigurert og testet et Windows Server 2025-miljø med Active Directory Domain Services (AD DS) og DNS. Målet har vært å opprette et fungerende domenenettverk der en Windows 11-klient kan kobles til domenet, autentisere domenebrukere og få tilgang til delte nettverksressurser basert på gruppemedlemskap.

Prosjektet er gjennomført på fysisk maskinvare. Jeg har brukt én stasjonær maskin med Windows Server 2025 som server og én bærbar maskin med Windows 11 som klient.

Under arbeidet har jeg også konfigurert sikkerhetsgrupper, fildeling, gruppepolicy og en egen passordpolicy for en testbruker. Jeg har gjennomført praktiske tester, undersøkt hendelser i Windows' sikkerhetslogg og kontrollert at løsningene fortsatt fungerte etter en kontrollert omstart av serveren.

Et viktig mål har vært å dokumentere både konfigurasjonen og arbeidsprosessen. Når det har oppstått feil, har jeg undersøkt mulige årsaker, gjennomført tester, rettet problemet og kontrollert resultatet på nytt.

## 2. Mål for prosjektet

Følgende mål ble lagt til grunn for arbeidet:

- Klargjøre en fysisk maskin med Windows Server 2025.
- Konfigurere serveren med fast IPv4-adresse.
- Installere og konfigurere Active Directory Domain Services og DNS.
- Opprette et nytt Active Directory-domene.
- Koble en Windows 11-klient til domenet.
- Opprette organisasjonsenheter, domenebrukere og sikkerhetsgrupper.
- Bruke AGDLP-prinsippet for tilgangsstyring.
- Opprette en delt mappe med kontrollert tilgang.
- Opprette og teste en gruppepolicy for brukersikkerhet.
- Opprette og teste en Fine-Grained Password Policy.
- Undersøke vellykkede og mislykkede pålogginger i sikkerhetsloggen.
- Gjennomføre systematisk feilsøking.
- Kontrollere at domenet og delte ressurser fungerer etter omstart.

Disse punktene beskriver målene jeg har arbeidet etter i prosjektet. De er ikke ment som en gjengivelse av en egen lærerutlevert kravspesifikasjon.

## 3. Planlegging og nettverkstopologi

### 3.1 Fysisk nettverkstopologi

Prosjektet er gjennomført på skolens nettverk. Den fysiske tilkoblingen er satt opp slik:

1. En Ethernet-kabel fra vegguttaket, som er tilkoblet skolens nettverk, går til ruteren.
2. Fra ruteren går det en Ethernet-kabel videre til en switch.
3. Fra switchen går én Ethernet-kabel til servermaskinen.
4. Fra switchen går én Ethernet-kabel til klientmaskinen.

SERVER01 og CLIENT01 er dermed koblet til samme lokale nettverk gjennom switchen.

### 3.2 Nettverksplan

Følgende adresser og navn ble valgt for prosjektet:

| Enhet eller innstilling | Planlagt verdi |
|---|---|
| Servernavn | SERVER01 |
| Klientens prosjektnavn | CLIENT01 |
| Faktisk klientnavn i Windows | ThomasSkole |
| Domenenavn | ad.lab |
| NetBIOS-navn | AD |
| Server-IP | 192.168.0.10 |
| Klient-IP ved test | 192.168.0.11 |
| Nettverksmaske | 255.255.255.0 |
| Standard gateway | 192.168.0.1 |
| DNS-server for klient | 192.168.0.10 |

Domenenavnet `ad.lab` og NetBIOS-navnet `AD` ble valgt av meg i forbindelse med prosjektet.

Ruteren hadde adressen `192.168.0.1`. DHCP-området på ruteren var oppgitt til `192.168.0.100–192.168.0.199`. Serveren fikk derfor en fast adresse på `192.168.0.10`, utenfor dette området.

Klienten hadde adressen `192.168.0.11` da nettverks- og domenetestene ble gjennomført. Jeg har ikke dokumentert at klientadressen ble satt manuelt som statisk, og omtaler den derfor som adressen klienten hadde under testene.

## 4. Klargjøring av Windows Server 2025

### 4.1 Operativsystem og maskinnavn

Servermaskinen hadde følgende utgangspunkt:

- Operativsystem: Windows Server 2025 Standard
- OS Build: 26100
- Opprinnelig maskinnavn: `WIN-06JG1A8Q114`
- Nytt maskinnavn: `SERVER01`
  ![Figur 1: Kontroll av servernavn, operativsystem og buildnummer på SERVER01. Skjermbildet viser at serveren kjører Windows Server 2025 Standard med buildnummer 26100.](bilder/01_SERVER01_Systeminformasjon_Windows_Server_2025.png)



For å gjøre serveren enklere å identifisere i nettverket endret jeg maskinnavnet med PowerShell:

```powershell
Rename-Computer -NewName "SERVER01"
```

Serveren ble startet på nytt for at navneendringen skulle tre i kraft.

Etter omstart kontrollerte jeg navnet med:

```powershell
hostname
```

Resultatet viste `SERVER01`.

### 4.2 Konfigurering av statisk IP-adresse

Serveren ble konfigurert med følgende nettverksinnstillinger:

| Innstilling | Verdi |
|---|---|
| IPv4-adresse | 192.168.0.10 |
| Nettverksmaske | 255.255.255.0 |
| Standard gateway | 192.168.0.1 |
| DHCP | Deaktivert |
| DNS i første oppsett | 192.168.0.1 |
![Figur 2: Kontroll av nettverkskonfigurasjonen på SERVER01. Skjermbildet viser statisk IPv4-adresse (192.168.0.10), standard gateway (192.168.0.1) og DNS-konfigurasjon.](bilder/02_SERVER01_Nettverkskonfigurasjon_IP_Gateway_DNS.png)

Den statiske IP-adressen ble satt med PowerShell:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "192.168.0.10" -PrefixLength 24 -DefaultGateway "192.168.0.1"
```

I det første nettverksoppsettet brukte serveren ruteren som DNS-server.

Etter at AD DS og DNS var installert og serveren var promotert til domenekontroller, ble serverens egen DNS-adresse satt til `127.0.0.1`. Dette gjør at serveren bruker sin egen DNS-tjeneste.

### 4.3 Feilsøking – Manglende internettilgang etter statisk IP

**Symptom**

Etter at serveren fikk statisk IP-adresse, viste Windows at den var tilkoblet nettverket. Likevel kunne jeg ikke åpne nettsider som YouTube.

**Hypotese**

Problemet kunne skyldes feil DNS-konfigurasjon.

**Tester**

Jeg gjennomførte følgende tester:

```powershell
ping 192.168.0.1
ping 1.1.1.1
nslookup youtube.com
```

Ping mot ruteren og `1.1.1.1` fungerte med 0 % pakketap. DNS-oppslaget mot `youtube.com` feilet.

**Funn**

Serveren hadde nettverkskontakt med ruteren og kunne nå en ekstern IP-adresse, men DNS-oppslag fungerte ikke. Windows viste DNS-adressen `fec0:0:0:ffff::1`.

**Løsning**

Jeg endret DNS-serveren i Windows sine nettverksinnstillinger til:

`192.168.0.1`

**Retest**

Etter endringen fungerte internettilgangen igjen, og serveren kunne åpne nettsider.

**Læringspunkt**

Denne feilen viste forskjellen mellom nettverkskommunikasjon via IP-adresser og DNS-oppslag. En maskin kan ha fungerende nettverksforbindelse, men likevel ikke kunne åpne nettsider dersom DNS-konfigurasjonen er feil.

## 5. Installasjon og konfigurering av Active Directory og DNS

### 5.1 Installasjon av serverroller

Jeg installerte serverrollene gjennom Server Manager:

`Manage → Add Roles and Features`

Jeg valgte Role-based or feature-based installation og installerte:

1. Active Directory Domain Services (AD DS)
2. DNS Server

Installasjonen ble gjennomført med standardvalgene der det var hensiktsmessig.

### 5.2 Opprettelse av nytt domene

Etter installasjonen åpnet jeg varslingene i Server Manager og valgte:

`Promote this server to a domain controller`

Jeg opprettet en ny forest med domenenavnet `ad.lab`.
![Figur 3: Kontroll av Active Directory-domenet på SERVER01. Resultatet bekrefter domenenavnet ad.lab, NetBIOS-navnet AD, domenefunksjonsnivået og at SERVER01.ad.lab er PDC Emulator.](bilder/03_SERVER01_Active_Directory_Domeneinformasjon.png)

Følgende valg ble gjort:

| Innstilling | Valg |
|---|---|
| Deployment Configuration | Add a new forest |
| Root domain name | ad.lab |
| NetBIOS name | AD |
| Forest functional level | Windows Server 2025 |
| Domain functional level | Windows Server 2025 |
| DNS Server | Aktivert |
| Global Catalog | Aktivert |
| Read Only Domain Controller | Deaktivert |
| DNS Delegation | Ikke opprettet |

Det ble opprettet et nytt domene, ikke lagt til en eksisterende forest.

DNS-delegeringsadvarselen som kom under oppsettet, var forventet i dette selvstendige labmiljøet. Jeg opprettet ikke DNS-delegering.

### 5.3 Lagringsplasseringer

Standardplasseringene ble beholdt:

| Komponent | Plassering |
|---|---|
| Active Directory-database | `C:\Windows\NTDS` |
| Loggfiler | `C:\Windows\NTDS` |
| SYSVOL | `C:\Windows\SYSVOL` |

Etter at konfigurasjonen var fullført, ble serveren startet på nytt.

### 5.4 Kontroll av Active Directory-tjenester

Etter installasjonen kontrollerte jeg at de nødvendige tjenestene kjørte:

```powershell
Get-Service DNS,NTDS,Netlogon,KDC,DFSR
```
![Figur 4: Kontroll av sentrale Active Directory- og DNS-tjenester på SERVER01. Alle fem tjenestene, DFSR, DNS, KDC, Netlogon og NTDS, har status Running.](bilder/04_SERVER01_Kontroll_AD_DNS_Tjenester.png)

Alle fem tjenestene hadde status `Running`:

- DNS
- NTDS
- Netlogon
- KDC
- DFSR

Dette viste at de sentrale tjenestene for DNS, Active Directory, Kerberos, Netlogon og SYSVOL-replikering var startet.

### 5.5 Diagnostikk av domenekontrolleren

Jeg kjørte følgende kommando:

```powershell
dcdiag /test:Advertising /test:Services /test:SysVolCheck /test:NetLogons
```
![Figur 5: Resultat fra DCDIAG på SERVER01. Testene Connectivity, Advertising, SysVolCheck, NetLogons og Services ble bestått.](bilder/05_SERVER01_DCDIAG_Domenekontroller_Test.png)

Alle de valgte testene bestod:

- Connectivity
- Advertising
- SysVolCheck
- NetLogons
- Services

Dette bekreftet at SERVER01 annonserte seg som domenekontroller, og at de kontrollerte tjenestene og SYSVOL var tilgjengelige.

### 5.6 Kontroll av DNS på SERVER01

Jeg kontrollerte hvilken DNS-server serveren brukte:

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

Resultatet viste:

```text
127.0.0.1
```

Dette betyr at serveren bruker sin egen DNS-tjeneste.

Deretter undersøkte jeg DNS-sonene:

```powershell
Get-DnsServerZone
```
![Figur 6: Oversikt over DNS-sonene på SERVER01. Domenesonen ad.lab og sonen _msdcs.ad.lab er primære DNS-soner integrert med Active Directory.](bilder/06_SERVER01_DNS_Soner_AD_Integrasjon.png)

De viktigste sonene som ble funnet, var:

- `ad.lab`
- `_msdcs.ad.lab`

Begge sonene var Active Directory-integrerte.

### 5.7 Testing av DNS-oppslag

Jeg testet om serverens domenenavn kunne slås opp:

```powershell
Resolve-DnsName SERVER01.ad.lab
```

Resultatet viste IPv4-adressen:

```text
192.168.0.10
```
![Figur 7: DNS-oppslag av SERVER01.ad.lab på SERVER01. Oppslaget returnerer riktig IPv4-adresse, 192.168.0.10, samt en lokal IPv6-adresse.](bilder/07_SERVER01_DNS_Oppslag_Servernavn.png)

Jeg testet også et SRV-oppslag for LDAP-tjenesten:

```powershell
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.ad.lab
```

Oppslaget fant `server01.ad.lab` på port `389`.
![Figur 8: Kontroll av LDAP SRV-post i DNS. Oppslaget viser at Active Directory-domenekontrolleren SERVER01.ad.lab er registrert på port 389, med IPv4-adressen 192.168.0.10.](bilder/08_SERVER01_DNS_LDAP_SRV_Post.png)

**Resultat**

Kontrollene viste at DNS-sonene og de nødvendige DNS-oppføringene for Active Directory fungerte.

## 6. Klargjøring og domenetilkobling av klienten

### 6.1 Klientmaskin

Klientmaskinen er en bærbar PC med Windows 11.

Det faktiske datamaskinnavnet i Windows er `ThomasSkole`. I prosjektdokumentasjonen bruker jeg navnet `CLIENT01` for å tydeliggjøre hvilken rolle maskinen har i løsningen.

### 6.2 Kontroll av klientens nettverksinnstillinger

Jeg brukte:

```powershell
ipconfig
```

Under testene hadde klienten følgende nettverksinnstillinger:

| Innstilling | Verdi |
|---|---|
| IPv4-adresse | 192.168.0.11 |
| Nettverksmaske | 255.255.255.0 |
| Standard gateway | 192.168.0.1 |
![Figur 9: Nettverkskonfigurasjon på CLIENT01. Klienten har IPv4-adressen 192.168.0.11, standard gateway 192.168.0.1 og bruker SERVER01 (192.168.0.10) som DNS-server.](bilder/09_CLIENT01_Nettverkskonfigurasjon_IP_Gateway_DNS.png)

Klienten var koblet til samme lokale nettverk som SERVER01.

### 6.3 Konfigurering av DNS på klienten

For at klienten skulle kunne finne Active Directory-domenet, måtte DNS peke til SERVER01.

Jeg brukte følgende kommando:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "192.168.0.10"
```

Deretter kontrollerte jeg innstillingen:

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

Resultatet viste at DNS-serveren var `192.168.0.10`.

### 6.4 Testing av nettverkskontakt og DNS

Jeg testet forbindelsen til serveren:

```powershell
ping 192.168.0.10
```

Resultatet var fire mottatte pakker og 0 % pakketap.
![Figur 10: Ping-test fra CLIENT01 til SERVER01 (192.168.0.10). Alle fire pakkene ble mottatt uten pakketap, med responstid på 0–1 ms.](bilder/10_CLIENT01_Ping_Server01_Nettverkstest.png)

Deretter testet jeg DNS-oppslaget:

```powershell
nslookup ad.lab
```

Resultatet viste at domenet `ad.lab` ble funnet på IP-adressen `192.168.0.10`.
![Figur 11: DNS-oppslag fra CLIENT01 mot domenet ad.lab. Klienten bruker SERVER01 (192.168.0.10) som DNS-server, og domenenavnet blir korrekt oppløst til 192.168.0.10.](bilder/11_CLIENT01_DNS_Oppslag_Domene_ad_lab.png)

### 6.5 Finne domenekontrolleren

Jeg brukte:

```powershell
nltest /dsgetdc:ad.lab
```

Kommandoen fant følgende domenekontroller:

```text
DC:          \\SERVER01.ad.lab
Address:     \\192.168.0.10
Dom Name:    ad.lab
Forest Name: ad.lab
```
![Figur 12: Kontroll med NLTEST fra CLIENT01. Klienten finner SERVER01.ad.lab på 192.168.0.10 som domenekontroller for ad.lab. Kommandoen fullføres uten feil.](bilder/12_CLIENT01_NLTEST_Finner_Domenekontroller.png)

Kommandoen ble fullført uten feil.

### 6.6 Innmelding av klienten i domenet

Etter at DNS og kommunikasjonen med domenekontrolleren var kontrollert, meldte jeg klientmaskinen inn i domenet `ad.lab`.

Dette ble gjort via Windows sine systemegenskaper:

`System Properties → Computer Name → Change → Member of Domain`

Jeg skrev inn domenenavnet:

`ad.lab`

Deretter brukte jeg domenets administratorkonto for å gjennomføre innmeldingen.

Windows bekreftet at klienten var blitt medlem av domenet. Klienten ble startet på nytt.

Etter omstart kontrollerte jeg domenetilhørigheten med PowerShell:

```powershell
(Get-CimInstance Win32_ComputerSystem).Domain
```

Resultatet viste:

```text
ad.lab
```
![Figur 14: Kontroll av domenemedlemskap på klientmaskinen. Resultatet viser at THOMASSKOLE er medlem av domenet ad.lab, og at PartOfDomain er True.](bilder/14_CLIENT01_Domenemedlemskap_Bekreftelse.png)

Jeg kontrollerte også den sikre domenekanalen med:

```powershell
nltest /sc_verify:ad.lab
```

Kontrollen viste `NERR_Success` for både domenekontrollerforbindelsen og verifiseringen av tillitsforholdet.
![Figur 13: Verifisering av den sikre domenekanalen fra CLIENT01 til ad.lab. NLTEST bekrefter kontakt med SERVER01.ad.lab, og både tilkoblingsstatus og tillitskontroll returnerer NERR_Success.](bilder/13_CLIENT01_NLTEST_Sikker_Domenekanal.png)

**Resultat**

Windows 11-klienten ble meldt inn i domenet `ad.lab`. Klienten kunne finne SERVER01 som domenekontroller, og den sikre domenekanalen fungerte.

## 7. Organisasjonsenheter, brukere og sikkerhetsgrupper

### 7.1 Opprettelse av organisasjonsenheter

For å organisere brukere, grupper og datamaskiner opprettet jeg egne organisasjonsenheter (OU-er) i Active Directory.

Følgende OU-er ble opprettet:

- `OU_Users`
- `OU_Groups`
- `OU_Computers`

De ble opprettet under domenet `ad.lab`.

Jeg opprettet også en egen OU kalt `OU_TestUsers` senere i prosjektet. Denne ble brukt til å teste gruppepolicy på en avgrenset bruker.
![Figur 15: Oversikt over organisasjonsenhetene i Active Directory-domenet ad.lab. OU-strukturen skiller mellom brukere, grupper, datamaskiner og testbrukere. Domain Controllers er standard-OU-en for domenekontrollere.](bilder/15_SERVER01_Active_Directory_OU_Struktur.png)

### 7.2 Opprettelse av domenebrukeren Bob Billy

Jeg opprettet en vanlig domenebruker med følgende informasjon:

| Innstilling | Verdi |
|---|---|
| Navn | Bob Billy |
| Brukernavn | bob.billy |
| UPN | bob.billy@ad.lab |
| Organisasjonsenhet | OU_Users |
| Kontostatus | Aktivert |

Brukeren ble opprettet med PowerShell ved hjelp av `New-ADUser`. Kontoen ble først opprettet deaktivert. Deretter satte jeg et passord med `Set-ADAccountPassword` og aktiverte kontoen med `Enable-ADAccount`.

Til slutt kontrollerte jeg kontoen med `Get-ADUser`.

Resultatet viste `Enabled = True`, som bekreftet at brukerkontoen var aktivert.
![Figur 16: Kontroll av brukerkontoen Bob Billy i Active Directory. Kontoen har brukernavnet bob.billy, ligger i OU_Users og er aktivert.](bilder/16_SERVER01_AD_Brukerkonto_Bob_Billy.png)

### 7.3 Opprettelse av sikkerhetsgrupper

For å organisere tilgangsstyringen opprettet jeg to sikkerhetsgrupper.

Den første gruppen var en global sikkerhetsgruppe:

`GG_Users`

Den ble opprettet med gruppetypen Global og kategorien Security.

Den andre gruppen var en domenelokal sikkerhetsgruppe:

`DL_Felles_Les`

Den ble opprettet med gruppetypen DomainLocal og kategorien Security.

Begge gruppene ble plassert i `OU_Groups`.
![Figur 18: Oversikt over sikkerhetsgruppene i Active Directory. GG_Users er en global sikkerhetsgruppe, mens DL_Felles_Les er en domenelokal sikkerhetsgruppe. Gruppene brukes til rollebasert tilgangsstyring etter AGDLP-prinsippet.](bilder/18_SERVER01_AD_Sikkerhetsgrupper_AGDLP.png)

### 7.4 Gruppemedlemskap og AGDLP

Bob Billy ble lagt til i den globale gruppen:

`GG_Users`
![Figur 19: Kontroll av medlemskap i den globale sikkerhetsgruppen GG_Users. Bob Billy (bob.billy) er registrert som medlem av gruppen.](bilder/19_SERVER01_AD_Medlemskap_GG_Users_Bob.png)

Deretter ble `GG_Users` lagt til som medlem av den domenelokale gruppen:

`DL_Felles_Les`
![Figur 20: Kontroll av medlemskap i den domenelokale sikkerhetsgruppen DL_Felles_Les. Den globale gruppen GG_Users er registrert som medlem, i tråd med AGDLP-prinsippet.](bilder/20_SERVER01_AD_Medlemskap_DL_Felles_Les.png)

Dette følger AGDLP-prinsippet:

- **A – Accounts:** Brukerkontoer.
- **G – Global groups:** Globale grupper.
- **DL – Domain Local groups:** Domenelokale grupper.
- **P – Permissions:** Rettigheter til ressurser.

I dette prosjektet ble strukturen:

`Bob Billy → GG_Users → DL_Felles_Les → tilgang til Felles`

brukt.

Fordelen med denne oppbygningen er at brukere legges i globale grupper, mens rettighetene til ressursene tildeles domenelokale grupper. Det gjør det enklere å administrere tilgang dersom flere brukere eller ressurser blir lagt til senere.

## 8. Fildeling og tilgangsstyring

### 8.1 Opprettelse av fellesmappe

På SERVER01 opprettet jeg en mappe med plasseringen:

`C:\Felles`
![Figur 21: Kontroll av fellesmappen på SERVER01. Mappen C:\Felles er opprettet lokalt på serveren og brukes som lagringsområde for nettverksdelingen Felles.](bilder/21_SERVER01_Fellesmappe_Lokal_Placering.png)

Mappen ble delt på nettverket med navnet:

`Felles`
![Figur 22: Kontroll av SMB-delingen Felles på SERVER01. Nettverksressursen Felles peker til den lokale mappen C:\Felles og er tilgjengelig via UNC-stien \\SERVER01\Felles.](bilder/22_SERVER01_SMB_Deling_Felles.png)

Nettverksstien fra klientmaskinen ble dermed:

`\\SERVER01\Felles`

### 8.2 NTFS-rettigheter

Den domenelokale gruppen `AD\DL_Felles_Les` ble tildelt lesetilgang på mappen.

Rettighetene ble satt med:

```powershell
icacls "C:\Felles" /grant "AD\DL_Felles_Les:(OI)(CI)RX"
```

Dette ga gruppen Read & Execute (RX). Flaggene `(OI)` og `(CI)` gjør at rettighetene arves av filer og undermapper.

Jeg kontrollerte resultatet med:

```powershell
icacls "C:\Felles"
```

Resultatet viste at `AD\DL_Felles_Les` hadde de planlagte leserettighetene.
![Figur 24: Kontroll av NTFS-tillatelsene på C:\Felles med ICACLS. Gruppen DL_Felles_Les har lesetilgang (RX), mens Administratorer og SYSTEM har full tilgang. Det vises også arvede tillatelser for BUILTIN\Users.](bilder/24_SERVER01_NTFS_Tillatelser_Felles.png)

### 8.3 Merknad om arvede NTFS-rettigheter

Ved kontroll av NTFS-rettighetene observerte jeg at den innebygde gruppen `BUILTIN\Users` også hadde arvet lesetilgang til `C:\Felles`.

Dette ble ikke endret under prosjektet. I dette labmiljøet ble det vurdert som akseptabelt fordi serveren kun brukes av meg og ikke har andre vanlige lokale brukere.

Jeg er likevel klar over at denne standardrettigheten kan gi andre lokale brukere lesetilgang dersom slike kontoer senere opprettes. Dette er derfor et punkt som bør vurderes på nytt dersom serveren tas i bruk av flere personer.

### 8.4 SMB-delingsrettigheter

Etter at NTFS-rettighetene var satt, opprettet jeg SMB-delingen med navnet `Felles`.

Administratorgruppen fikk full tilgang på delingsnivå.

Ved første forsøk på å åpne `\\SERVER01\Felles` fra klientmaskinen fikk Bob Billy beskjed om at han ikke hadde tillatelse.

Jeg undersøkte derfor både NTFS-rettighetene og SMB-delingsrettighetene.

NTFS-rettighetene ble kontrollert med:

```powershell
icacls "C:\Felles"
```

Deretter kontrollerte jeg SMB-rettighetene:

```powershell
Get-SmbShareAccess -Name "Felles"
```

Resultatet viste at bare `AD\Domain Admins` hadde tilgang til nettverksdelingen. `AD\DL_Felles_Les` manglet derfor nødvendig tilgang på SMB-nivå.

### 8.5 Feilsøking og løsning

Jeg la til lesetilgang for den domenelokale gruppen med:

```powershell
Grant-SmbShareAccess -Name "Felles" -AccountName "AD\DL_Felles_Les" -AccessRight Read -Force
```

Etterpå kontrollerte jeg SMB-rettighetene på nytt:

```powershell
Get-SmbShareAccess -Name "Felles"
```

Resultatet viste:

- `AD\Domain Admins` – Full
- `AD\DL_Felles_Les` – Read
- ![Figur 23: Kontroll av SMB-tillatelsene på delingen Felles. Domain Admins har full tilgang, mens den domenelokale sikkerhetsgruppen DL_Felles_Les har lesetilgang.](bilder/23_SERVER01_SMB_Tillatelser_Felles.png)

Dette viste at både NTFS-rettighetene og SMB-rettighetene nå var konfigurert for tilgangsgruppen.

### 8.6 Praktisk tilgangstest med Bob Billy

Fra CLIENT01 åpnet jeg:

`\\SERVER01\Felles`

Jeg brukte domenebrukeren `AD\bob.billy`.

**Resultat:** Bob Billy fikk tilgang til fellesmappen.
![Figur 25: Praktisk tilgangstest fra CLIENT01 med brukerkontoen Bob Billy. Brukeren får åpnet nettverksdelingen \\SERVER01\Felles med lesetilgang.](bilder/25_CLIENT01_Bob_Billy_Tilgang_Felles.png)

Dette bekreftet at gruppemedlemskapet og rettighetene fungerte sammen.

### 8.7 Opprettelse av testbrukeren Kari Kontroll

For å kontrollere at brukere uten riktig gruppemedlemskap ikke fikk tilgang, opprettet jeg en ekstra domenebruker:

| Innstilling | Verdi |
|---|---|
| Navn | Kari Kontroll |
| Brukernavn | kari.kontroll |
| UPN | kari.kontroll@ad.lab |
| Opprinnelig OU | OU_Users |

Kontoen ble opprettet deaktivert, fikk passord og ble deretter aktivert.

Jeg kontrollerte gruppemedlemskapet og bekreftet at Kari kun var medlem av standardgruppen `Domain Users`. Hun var ikke medlem av `GG_Users` eller `DL_Felles_Les`.

Jeg opprettet deretter `OU_TestUsers` og flyttet Kari dit:

`CN=Kari Kontroll,OU=OU_TestUsers,DC=ad,DC=lab`
![Figur 17: Kontroll av testbrukeren Kari Kontroll i Active Directory. Kontoen er aktivert og plassert i OU_TestUsers for testing av tilgangsstyring og gruppepolicy.](bilder/17_SERVER01_AD_Brukerkonto_Kari_Kontroll.png)

### 8.8 Praktisk tilgangstest med Kari Kontroll

Fra CLIENT01 forsøkte jeg å åpne den samme fellesmappen med domenebrukeren:

`AD\kari.kontroll`

**Resultat:** Windows nektet tilgang.
![Figur 26a: Første skjermbilde fra tilgangstesten med Kari Kontroll.](bilder/26_CLIENT01_Kari_Kontroll_Avvist_Felles.png)
![Figur 26b: Andre skjermbilde fra tilgangstesten med Kari Kontroll.](bilder/26_CLIENT01_Kari_Kontroll_Avvist_Felles.2.png)

For å kontrollere hvilken legitimasjon SMB-forbindelsen brukte, undersøkte jeg tilkoblingen med:

```powershell
Get-SmbConnection
```

Resultatet viste `AD\kari.kontroll` for SMB-tilkoblingen til `Felles`. Dette bekreftet at testen ble utført med riktig konto.

Under testingen oppstod det en utfordring med en eksisterende SMB-økt. Selv om jeg forsøkte å avslutte forbindelsen, viste Windows fortsatt en aktiv SMB-tilkobling. Jeg lukket åpne Utforsker-vinduer og startet til slutt klientmaskinen på nytt. Etter omstart var den gamle forbindelsen borte.

Jeg testet deretter med Bob Billy igjen, og han fikk tilgang.

**Konklusjon**

Tilgangstestene viste at tilgangsstyringen fungerte etter hensikten:

- Bob Billy fikk tilgang gjennom gruppemedlemskapet i AGDLP-strukturen.
- Kari Kontroll ble nektet tilgang fordi hun ikke var medlem av tilgangsgruppene.

Dette bekreftet at både gruppemedlemskap, NTFS-rettigheter og SMB-rettigheter hadde betydning for tilgangen til fellesmappen.

## 9. Gruppepolicy – Skjermsparer og sikker låsing

### 9.1 Opprettelse av test-OU

For å teste gruppepolicy uten å påvirke alle domenebrukerne opprettet jeg en egen OU:

`OU_TestUsers`

Kari Kontroll ble flyttet til denne OU-en.

### 9.2 Opprettelse og konfigurering av GPO

Jeg åpnet Group Policy Management på SERVER01 og opprettet en ny Group Policy Object med navnet:

`GPO_TestUsers_Security`

GPO-en ble koblet til `OU_TestUsers`.
![Figur 27: Kontroll av gruppepolicyen GPO_TestUsers_Security på SERVER01. Resultatet bekrefter at policyen er opprettet i domenet ad.lab, og at alle policyinnstillinger er aktivert.](bilder/27_SERVER01_GPO_TestUsers_Security_Oversikt.png)

Jeg konfigurerte følgende innstillinger under:

`User Configuration → Policies → Administrative Templates → Control Panel → Personalization`

| Policyinnstilling | Konfigurasjon |
|---|---|
| Enable screen saver | Enabled |
| Screen saver timeout | Enabled – 600 sekunder |
| Password protect the screen saver | Enabled |
![Figur 28: Kontroll av GPO-koblingen til OU_TestUsers i Active Directory. Resultatet bekrefter at GPO_TestUsers_Security er direkte koblet til OU-en, og at policyarv ikke er blokkert.](bilder/28_SERVER01_GPO_Kobling_OU_TestUsers.png)
![Figur 29: Kontroll av innstillingene i GPO_TestUsers_Security. Gruppepolicyen aktiverer skjermsparer, krever passordbeskyttelse og setter tidsavbruddet til 600 sekunder (10 minutter).](bilder/29_SERVER01_GPO_Skjermsparer_Innstillinger.png)

Målet var at brukere i test-OU-en skulle få en skjermsparer etter ti minutter, og at det skulle kreves passord for å komme tilbake til brukerøkten.

### 9.3 Testing fra CLIENT01

Jeg logget inn på Windows 11-klienten med domenebrukeren:

`AD\kari.kontroll`

Deretter kjørte jeg:

```powershell
gpupdate /force
```

Kommandoen fullførte oppdateringen av gruppepolicyene.

Jeg kontrollerte hvilke brukerpolicyer som var anvendt med:

```powershell
gpresult /r /scope:user
```

Resultatet viste `GPO_TestUsers_Security` under Applied Group Policy Objects.

### 9.4 Kontroll av registerverdier

For å kontrollere at innstillingene var registrert på klienten, brukte jeg:

```powershell
reg query "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop"
```

Resultatet viste:

- `ScreenSaveActive = 1`
- `ScreenSaveTimeOut = 600`
- `ScreenSaverIsSecure = 1`

Dette bekreftet at de forventede policyverdiene var til stede for testbrukeren.

### 9.5 Praktisk funksjonstest

Jeg låste klientmaskinen med hurtigtasten:

`Win + L`

Da jeg forsøkte å gå tilbake til brukerøkten, krevde Windows passord.

Dette bekreftet at brukerøkten krevde autentisering etter låsing.

**Begrensning ved testen:** Skjermspareren er konfigurert til å aktiveres etter 600 sekunder, men jeg gjennomførte ikke en separat tidsmåling av at den faktisk startet etter nøyaktig ti minutter. Win + L-testen kontrollerte låsing og autentisering, ikke selve tidsforsinkelsen.

**Konklusjon**

GPO-en ble anvendt på riktig domenebruker. Registerverdiene viste at skjermsparerinnstillingene var konfigurert, og den praktiske testen bekreftet at Windows krevde passord etter låsing.

## 10. Fine-Grained Password Policy (PSO)

### 10.1 Formål

Formålet med denne delen var å konfigurere en egen passordpolicy for testbrukeren Kari Kontroll ved hjelp av Fine-Grained Password Policy (PSO) i Active Directory.

En PSO gjør det mulig å gi bestemte brukere eller sikkerhetsgrupper andre passordkrav enn standardpolicyen for domenet.

I dette prosjektet ble policyen knyttet direkte til brukeren `kari.kontroll`.

### 10.2 Undersøkelse av standard passordpolicy

Før jeg opprettet en egen policy, undersøkte jeg domenets eksisterende passordinnstillinger med:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

Undersøkelsen viste blant annet:

| Innstilling | Standardverdi |
|---|---|
| Minimum passordlengde | 7 tegn |
| Kompleksitetskrav | Aktivert |
| Passordhistorikk | 24 passord |
| Maksimal passordalder | 42 dager |
| Kontolåsingsterskel | 0 |

Kontolåsing var ikke aktivert i standardpolicyen, siden terskelverdien var satt til 0.

Jeg valgte å opprette en separat policy for testbrukeren i stedet for å endre standardpolicyen for hele domenet.

### 10.3 Opprettelse av PSO

Jeg opprettet en ny Fine-Grained Password Policy med navnet:

`PSO_TestUsers_Security`

Følgende innstillinger ble konfigurert:

| Innstilling | Verdi |
|---|---:|
| Minimum passordlengde | 12 tegn |
| Kompleksitetskrav | Aktivert |
| Passordhistorikk | 24 passord |
| Maksimal passordalder | 90 dager |
| Minimum passordalder | 1 dag |
| Kontolåsing etter | 5 feilaktige forsøk |
| Låsevarighet | 15 minutter |
| Observasjonsvindu | 15 minutter |
| Reversibel kryptering | Deaktivert |
| Prioritet (Precedence) | 10 |

Policyen ble opprettet med:

```powershell
New-ADFineGrainedPasswordPolicy `
-Name "PSO_TestUsers_Security" `
-Precedence 10 `
-MinPasswordLength 12 `
-ComplexityEnabled $true `
-PasswordHistoryCount 24 `
-MaxPasswordAge "90.00:00:00" `
-MinPasswordAge "1.00:00:00" `
-LockoutThreshold 5 `
-LockoutDuration "00:15:00" `
-LockoutObservationWindow "00:15:00"
```
![Figur 30: Kontroll av den finkornede passordpolicyen PSO_TestUsers_Security i Active Directory. Policyen krever minst 12 tegn, kompleksitet, lagring av 24 tidligere passord og har maksimal passordalder på 90 dager. Kontoen låses etter fem mislykkede påloggingsforsøk i en periode på 15 minutter.](bilder/30_SERVER01_PSO_TestUsers_Sikkerhet.png)

### 10.4 Tilknytning til bruker

En viktig detalj med Fine-Grained Password Policy er at den ikke kan kobles direkte til en OU. Den må knyttes til bestemte brukere eller støttede sikkerhetsgrupper.

Jeg valgte derfor å knytte policyen direkte til testbrukeren `kari.kontroll`:

```powershell
Add-ADFineGrainedPasswordPolicySubject `
-Identity "PSO_TestUsers_Security" `
-Subjects "kari.kontroll"
```

Deretter kontrollerte jeg hvilken policy brukeren faktisk fikk:

```powershell
Get-ADUserResultantPasswordPolicy -Identity "kari.kontroll"
```

Resultatet viste at `PSO_TestUsers_Security` var den effektive policyen for Kari.
![Figur 31: Kontroll av effektiv passordpolicy for brukerkontoen Kari Kontroll. Resultatet bekrefter at PSO_TestUsers_Security gjelder for kontoen, med minimum 12 tegn, kompleksitetskrav, passordhistorikk på 24 passord og kontolåsing etter fem mislykkede påloggingsforsøk.](bilder/31_SERVER01_Kari_Effektiv_Passordpolicy.png)

### 10.5 Feilsøking og korrigering av reversibel kryptering

Under kontrollen oppdaget jeg at innstillingen `ReversibleEncryptionEnabled` hadde verdien `True` i den effektive policyen.

Dette var ikke ønsket, siden reversibel passordkryptering kan gjøre det mulig å gjenopprette passord i lesbar form. Jeg undersøkte derfor innstillingen og korrigerte den:

```powershell
Set-ADFineGrainedPasswordPolicy `
-Identity "PSO_TestUsers_Security" `
-ReversibleEncryptionEnabled $false
```

Etter korrigeringen kontrollerte jeg den effektive policyen på nytt.

Resultatet viste:

```text
ReversibleEncryptionEnabled : False
```

Dermed var innstillingen korrigert og verifisert.

### 10.6 Praktisk test av passordkrav

For å undersøke om passordpolicyen ble håndhevet, forsøkte jeg å sette et testpassord som var kortere enn minimumskravet på 12 tegn.

Jeg brukte:

```powershell
$TestPassword = ConvertTo-SecureString "KortTest1!" -AsPlainText -Force

Set-ADAccountPassword -Identity "kari.kontroll" -NewPassword $TestPassword
```

Active Directory avviste forsøket med følgende feilmelding:

```text
The password does not meet the length, complexity, or history requirement of the domain.
```

Siden testpassordet var kortere enn 12 tegn, var minimumslengden den forventede årsaken til avvisningen. Feilmeldingen nevner flere mulige krav, så testen dokumenterer at passordet ble avvist, og at lengden var en klar årsak til at det ikke oppfylte den konfigurerte policyen.

Det eksisterende passordet ble ikke endret.

### 10.7 Kontroll etter testen

Etter forsøket kontrollerte jeg brukerens kontostatus:

```powershell
Get-ADUser -Identity "kari.kontroll" -Properties LockedOut,PasswordLastSet |
Select-Object Name,LockedOut,PasswordLastSet
```

Resultatet viste:

- Bruker: Kari Kontroll
- LockedOut: False
- PasswordLastSet: 12/3/2026 11:04:04 AM

Kontoen var ikke låst, og tidspunktet for siste passordendring var uendret.

Kontolåsing etter fem feilaktige forsøk og en låsevarighet på 15 minutter ble konfigurert og kontrollert i den effektive policyen. Jeg gjennomførte ikke en praktisk test der kontoen ble låst med vilje.

### 10.8 Resultat og vurdering

Fine-Grained Password Policy ble opprettet, knyttet til riktig testbruker og kontrollert gjennom Active Directory.

Den effektive policyen viste de planlagte innstillingene, inkludert at reversibel kryptering var deaktivert. Den praktiske testen viste også at et passord som var kortere enn minimumskravet, ble avvist.

Jeg oppdaget og rettet en uønsket sikkerhetsinnstilling underveis. Dette viste hvor viktig det er å kontrollere den effektive konfigurasjonen, og ikke bare anta at innstillingene er riktige fordi opprettelsen av policyen gikk gjennom uten feil.

## 11. Sikkerhetslogging og analyse av hendelser

### 11.1 Formål

Formålet med denne delen var å undersøke hvordan Windows Server registrerer vellykkede og mislykkede pålogginger, og hvordan hendelsesloggen kan brukes til sikkerhetsovervåking og feilsøking.

### 11.2 Gjennomføring

På SERVER01 åpnet jeg Event Viewer og navigerte til:

`Windows Logs → Security`

Jeg filtrerte loggen på hendelses-ID 4624 og 4625.

### 11.3 Event ID 4624 – Vellykket pålogging

Jeg undersøkte en hendelse med følgende verdier:

- Account Name: `SERVER01$`
- Logon Type: `3`
- Source Network Address: `::1`
- Source Port: `63801`

Event ID 4624 viser en vellykket pålogging.

Logon Type 3 betyr nettverkspålogging. Kontoen `SERVER01$` er datamaskinkontoen til domenekontrolleren, ikke en vanlig brukerkonto. IP-adressen `::1` er IPv6-adressen for localhost og viser at forespørselen kom fra serveren selv.

Hendelsen ble derfor tolket som lokal nettverkskommunikasjon fra SERVER01. Det var ikke grunnlag for å knytte den direkte til Bob Billys tilgang til den delte mappen.

### 11.4 Event ID 4625 – Mislykket pålogging

Jeg undersøkte også en hendelse med følgende verdier:

- Account Name: `thomasl.98@outlook.com`
- Logon Type: `3`
- Source Network Address: `192.168.0.11`
- Failure Reason: `Unknown user name or bad password`
- Status: `0xc000006d`
- Sub Status: `0xc0000064`

Event ID 4625 viser at en pålogging mislyktes. Logon Type 3 viser at det var en nettverkspålogging. Kildeadressen `192.168.0.11` samsvarte med IP-adressen til klientmaskinen CLIENT01 under testene.

Statuskoden `0xc000006d` angir en generell innloggingsfeil. Sub Status `0xc0000064` angir at brukernavnet ikke ble funnet.

Hendelsen viser derfor at det ble gjort et mislykket nettverkspåloggingsforsøk fra klientens IP-adresse med et brukernavn som ikke ble gjenkjent av systemet.

Jeg har ikke fastslått hvilken prosess eller handling som utløste akkurat denne hendelsen. Derfor knytter jeg den ikke direkte til en bestemt brukerhandling eller til testen av fildelingen.

### 11.5 Vurdering

Undersøkelsen viste hvordan Windows Security-loggen kan brukes til å skille mellom vellykkede og mislykkede påloggingsforsøk.

Den viste også betydningen av å undersøke flere felt i en hendelse, blant annet kontonavn, påloggingstype, kildeadresse og statuskoder.

Det er viktig å ikke trekke konklusjoner som loggdataene ikke gir grunnlag for. En hendelse med nettverkspålogging fra klientens IP-adresse viser ikke automatisk hvilken applikasjon eller handling som startet forsøket.

## 12. Systematisk feilsøking og verifisering

### 12.1 Formål

Formålet var å kontrollere kommunikasjonen mellom CLIENT01 og SERVER01, og undersøke om DNS, Active Directory, sikker kanal og fildeling fungerte som forventet.

Testene ble gjennomført trinnvis. Resultatene ble vurdert før neste kontroll ble utført.

### 12.2 Test 1 – DNS-oppslag

På CLIENT01 kjørte jeg:

```powershell
Resolve-DnsName SERVER01.ad.lab
```

Resultatet viste at `SERVER01.ad.lab` ble oversatt til IPv4-adressen `192.168.0.10`.

Dette bekreftet at klienten kunne finne serveren gjennom DNS.

**Resultat: Bestått.**

### 12.3 Test 2 – Finne domenekontroller

Jeg kjørte:

```powershell
nltest /dsgetdc:ad.lab
```

Resultatet viste:

- DC: `SERVER01.ad.lab`
- Address: `192.168.0.10`
- Dom Name: `ad.lab`
- Forest Name: `ad.lab`

Kommandoen ble avsluttet med `The command completed successfully`.

Dette bekreftet at klienten fant riktig domenekontroller.

**Resultat: Bestått.**

### 12.4 Test 3 – Kontroll av sikker kanal

Jeg kjørte:

```powershell
nltest /sc_verify:ad.lab
```

Det første forsøket ga feilmeldingen:

`ERROR_ACCESS_DENIED (0x5)`

Jeg undersøkte dette og startet PowerShell med administratorrettigheter. Deretter kjørte jeg kommandoen på nytt.

Det andre forsøket ga:

- Trusted DC Name: `SERVER01.ad.lab`
- Trusted DC Connection Status: `NERR_Success`
- Trust Verification Status: `NERR_Success`

Dette bekreftet at klienten hadde en fungerende sikker kanal mot domenekontrolleren.

**Resultat: Bestått etter ny test med administratorrettigheter.**

Den første feilen viste at enkelte administrative kontroller krever at terminalen kjøres med riktige rettigheter. Feilen var ikke i seg selv bevis på en feil i domenet.

### 12.5 Test 4 – Tilgang til delt mappe

Fra CLIENT01 åpnet jeg:

`\\SERVER01\Felles`

Jeg brukte domenebrukeren:

`AD\bob.billy`

Klienten fikk tilgang til den delte mappen.

Dette bekreftet at SMB-tilkoblingen og tilgangsrettighetene fungerte.

**Resultat: Bestått.**

### 12.6 Samlet vurdering

Alle fire kontrollene ble gjennomført med forventet sluttresultat.

Den første feilen ved kontroll av sikker kanal skyldtes manglende tilgang til å utføre kontrollen i den første terminaløkten. Da PowerShell ble startet med administratorrettigheter, kunne kontrollen gjennomføres.

Testene viste at DNS, domenekontrolleroppdagelse, sikker kanal og tilgang til den delte mappen fungerte.

## 13. Kontrollert omstart av SERVER01

### 13.1 Formål

Formålet var å kontrollere at Windows Server 2025 startet normalt etter en omstart, og at Active Directory, DNS, nettverkstilkobling og fildeling fortsatt fungerte etter oppstart.

### 13.2 Gjennomføring

SERVER01 ble startet kontrollert på nytt ved hjelp av PowerShell:

```powershell
Restart-Computer
```

CLIENT01 ble stående på og tilkoblet nettverket mens serveren startet på nytt.

Etter at SERVER01 var ferdig startet, gjennomførte jeg flere kontroller.

### 13.3 Test 1 – Kontroll av sentrale tjenester

På SERVER01 kjørte jeg:

```powershell
Get-Service DNS,NTDS,Netlogon,KDC,DFSR
```

Alle fem tjenestene hadde status `Running`:

- DNS – DNS Server
- NTDS – Active Directory Domain Services
- Netlogon
- KDC – Kerberos Key Distribution Center
- DFSR – DFS Replication
- ![Figur 32: Kontroll av sentrale Active Directory- og DNS-tjenester på SERVER01 etter omstart. Tjenestene DFSR, DNS, KDC, Netlogon og NTDS kjører som forventet.](bilder/32_SERVER01_AD_DNS_Tjenester_Etter_Omstart.png)

Dette viste at de sentrale domenetjenestene hadde startet normalt.

**Resultat: Bestått.**

### 13.4 Test 2 – Diagnostikk av domenekontroller

Jeg kjørte:

```powershell
dcdiag /test:Advertising /test:Services /test:SysVolCheck /test:NetLogons
```

Alle de valgte testene ble bestått:

- Connectivity
- Advertising
- SysVolCheck
- NetLogons
- Services
- ![Figur 33: Sluttkontroll av domenekontrolleren SERVER01 med DCDIAG etter omstart. Testene Connectivity, Advertising, SysVolCheck, NetLogons og Services ble bestått uten feil.](bilder/33_SERVER01_DCDIAG_Sluttkontroll_Etter_Omstart.png)

Dette bekreftet at domenekontrolleren annonserte seg korrekt, og at de kontrollerte domenetjenestene fungerte.

**Resultat: Bestått.**

### 13.5 Test 3 – DNS etter omstart

Jeg kjørte:

```powershell
Resolve-DnsName SERVER01.ad.lab
```

Resultatet viste:

- IPv4: `192.168.0.10`
- IPv6: `fe80::22d5:7178:e4e1:9093`

Serverens domenenavn pekte fortsatt til riktig IPv4-adresse.

**Resultat: Bestått.**

### 13.6 Test 4 – Klientens kontakt med domenekontroller

På CLIENT01 kjørte jeg:

```powershell
nltest /dsgetdc:ad.lab
```

Resultatet viste at klienten fant:

- Domenekontroller: `SERVER01.ad.lab`
- Adresse: `192.168.0.10`
- Domene: `ad.lab`

Kommandoen ble avsluttet med `The command completed successfully`.

**Resultat: Bestått.**

### 13.7 Test 5 – Kontroll av sikker kanal etter omstart

På CLIENT01 kjørte jeg:

```powershell
nltest /sc_verify:ad.lab
```

Resultatet viste:

- Authentication Service: Kerberos
- Trusted DC Name: `SERVER01.ad.lab`
- Connection Status: `NERR_Success`
- Trust Verification Status: `NERR_Success`
- ![Figur 34: Sluttkontroll av den sikre domenekanalen fra CLIENT01 til domenet ad.lab. NLTEST bekrefter kontakt med SERVER01.ad.lab via Kerberos, og både tilkoblingsstatus og tillitskontroll returnerer NERR_Success.](bilder/34_CLIENT01_NLTEST_Sikker_Domenekanal_Sluttkontroll.png)

Dette bekreftet at klientens sikre kanal mot domenet fungerte etter omstarten.

**Resultat: Bestått.**

### 13.8 Test 6 – Tilgang til fildeling etter omstart

Fra CLIENT01 åpnet jeg nettverksressursen på nytt:

`\\SERVER01\Felles`

Domenebrukeren `AD\bob.billy` fikk tilgang til mappen.
![Figur 35: Praktisk tilgangstest fra CLIENT01 med brukerkontoen Bob Billy etter omstart av SERVER01. Brukeren får åpnet nettverksdelingen \\SERVER01\Felles, noe som bekrefter at tilgangen gjennom sikkerhetsgruppen GG_Users og DL_Felles_Les fungerer.](bilder/35_CLIENT01_Bob_Billy_Tilgang_Felles_Etter_Omstart.png)

Dette bekreftet at fildelingen fortsatt fungerte etter at serveren var startet på nytt.

**Resultat: Bestått.**

### 13.9 Test 7 – Kontroll av SMB-rettigheter

På SERVER01 kjørte jeg:

```powershell
Get-SmbShareAccess -Name "Felles"
```

Resultatet viste:

- `AD\Domain Admins` – Full
- `AD\DL_Felles_Les` – Read

SMB-rettighetene var dermed fortsatt konfigurert som planlagt.

**Resultat: Bestått.**

### 13.10 Test 8 – Kontroll av Active Directory-domenet

Jeg kjørte:

```powershell
Get-ADDomain
```

Resultatet bekreftet:

- DNSRoot: `ad.lab`
- NetBIOSName: `AD`
- DomainMode: `Windows2025Domain`
- Forest: `ad.lab`
- PDCEmulator: `SERVER01.ad.lab`
- RIDMaster: `SERVER01.ad.lab`
- InfrastructureMaster: `SERVER01.ad.lab`

Alle de tre viste FSMO-rollene lå på SERVER01, noe som var forventet i dette enkeltservermiljøet.

**Resultat: Bestått.**

### 13.11 Konklusjon etter omstart

Den kontrollerte omstarten ble gjennomført uten observerte problemer.

Alle de undersøkte domenetjenestene startet normalt, diagnostikktestene ble bestått, klienten fant domenekontrolleren, og både sikker kanal og fildeling fungerte etter omstarten.

Dette viste at servermiljøet var stabilt gjennom en kontrollert omstart, og at klienten kunne fortsette å bruke domenet og den delte ressursen etterpå.

## 14. Sluttkontroll og akseptansetest

Etter omstart av SERVER01 gjennomførte jeg en avsluttende kontroll av domenet, sikkerhetsinnstillingene og filområdet.

### 14.1 Domene og domenekontroller

Jeg kontrollerte at domenet fortsatt hadde riktig konfigurasjon, og at AD DS, DNS og de øvrige nødvendige tjenestene fungerte.

Klienten fant SERVER01 som domenekontroller, og kontroll av den sikre domenekanalen ga `NERR_Success`.

### 14.2 Brukere og gruppemedlemskap

Jeg kontrollerte medlemskapet i sikkerhetsgruppene.

Bob Billy var medlem av `GG_Users`, som igjen var medlem av `DL_Felles_Les`.

Kari Kontroll var ikke medlem av `GG_Users`.

Dette samsvarte med de praktiske tilgangstestene: Bob fikk åpnet `\\SERVER01\Felles`, mens Kari ble nektet tilgang.

### 14.3 Gruppepolicy

Jeg kontrollerte at `GPO_TestUsers_Security` eksisterte og var koblet til `OU_TestUsers`.

Tidligere tester på klienten hadde bekreftet at GPO-en ble anvendt på Kari, og at skjermsparerinnstillingene var registrert med de forventede verdiene.

### 14.4 Passordpolicy

Den effektive passordpolicyen for Kari ble kontrollert på nytt.

`PSO_TestUsers_Security` var fortsatt tilordnet kontoen, med:

- Minimum 12 tegn.
- Kompleksitetskrav aktivert.
- Passordhistorikk på 24.
- Kontolåsing etter fem mislykkede forsøk.
- Låsevarighet på 15 minutter.
- Reversibel kryptering deaktivert.

### 14.5 Fildeling og SMB-rettigheter

Til slutt kontrollerte jeg SMB-rettighetene på delingen `Felles`.

- `AD\Domain Admins` hadde full tilgang.
- `AD\DL_Felles_Les` hadde lesetilgang.

Tidligere praktiske tester hadde bekreftet at Bob fikk tilgang, mens Kari ble nektet tilgang.

### 14.6 Resultat av akseptansetesten

| Kontrollpunkt | Resultat |
|---|---|
| Active Directory-domene | Bestått |
| DNS-oppslag | Bestått |
| Domenekontrolleroppdagelse | Bestått |
| Sikker kanal fra klient | Bestått |
| Brukere og gruppemedlemskap | Bestått |
| AGDLP-struktur | Bestått |
| Tilgang til fellesmappe for Bob | Bestått |
| Avslag på tilgang for Kari | Bestått |
| Gruppepolicy på testbruker | Bestått |
| Effektiv Fine-Grained Password Policy | Bestått |
| Sentrale tjenester etter omstart | Bestått |
| Fildeling etter omstart | Bestått |

De kontrollerte delene av løsningen fungerte som forventet. Tidligere praktiske tester bekreftet at tilgangsstyringen og sikkerhetspolicyene virket etter hensikten.

Løsningen ble derfor vurdert som bestått i akseptansetesten.

## 15. Konklusjon og refleksjon

I dette prosjektet har jeg satt opp et Windows Server 2025-miljø med Active Directory Domain Services og DNS på fysisk maskinvare. Jeg har konfigurert et nytt domene, koblet en Windows 11-klient til domenet og opprettet brukere, organisasjonsenheter og sikkerhetsgrupper.

Jeg har også satt opp en delt mappe med tilgangsstyring basert på AGDLP-prinsippet. Gjennom praktiske tester med Bob Billy og Kari Kontroll fikk jeg bekreftet at en bruker med riktig gruppemedlemskap fikk tilgang, mens en bruker uten medlemskap i tilgangsgruppene ble nektet.

Videre opprettet jeg en gruppepolicy for skjermsparer og sikker låsing. Jeg kontrollerte at policyen ble anvendt på riktig bruker, og undersøkte registerverdiene på klientmaskinen. Jeg opprettet også en Fine-Grained Password Policy for Kari Kontroll. Under arbeidet oppdaget jeg en uønsket innstilling for reversibel kryptering, rettet den og kontrollerte den effektive policyen på nytt.

En viktig del av prosjektet var feilsøking. Jeg opplevde blant annet DNS-problemer etter konfigurering av statisk IP, manglende SMB-delingsrettigheter og en kontroll av sikker kanal som først feilet på grunn av manglende administratorrettigheter. I stedet for å gjøre tilfeldige endringer undersøkte jeg problemene trinnvis, fant mulige årsaker, gjennomførte korrigeringer og testet på nytt.

Jeg undersøkte også Windows Security-loggen. Dette ga meg erfaring med å lese hendelses-ID-er, tolke påloggingstyper og bruke statuskoder. Jeg lærte samtidig at det er viktig å være forsiktig med konklusjoner: En logghendelse viser ikke nødvendigvis hvilken konkret handling eller prosess som utløste den.

Den kontrollerte omstarten var en viktig avsluttende test. Etter omstart fungerte de sentrale tjenestene, DNS-oppslagene, domenekontrolleroppdagelsen, den sikre domenekanalen og fildelingen som forventet.

### Egenvurdering og videre forbedringer

Jeg mener at prosjektet har gitt meg praktisk erfaring med flere sentrale oppgaver innen serveradministrasjon og nettverksdrift. Jeg har fått bedre forståelse for hvordan DNS, Active Directory, gruppemedlemskap, delingsrettigheter og NTFS-rettigheter virker sammen.

Jeg har også lært at det ikke er nok å konfigurere en funksjon. Den må kontrolleres og testes for å dokumentere at den faktisk fungerer.

Det finnes samtidig noen områder som kunne vært undersøkt grundigere:

- Jeg har ikke gjennomført en separat tidsmåling av at skjermspareren starter etter 600 sekunder.
- Jeg har konfigurert kontolåsing etter fem feilaktige forsøk, men har ikke låst testkontoen med vilje for å teste hele låseprosessen.
- Jeg observerte arvede NTFS-rettigheter for `BUILTIN\Users`. Disse ble ikke endret, men bør vurderes dersom serveren senere skal brukes av flere lokale brukere.
- Hendelsene i sikkerhetsloggen ble undersøkt, men jeg fastslo ikke hvilken konkret prosess som utløste den mislykkede nettverkspåloggingen.

Disse punktene er viktige å være tydelig på, fordi de viser forskjellen mellom en innstilling som er konfigurert, en innstilling som er kontrollert, og en funksjon som er praktisk testet.

Alt i alt har prosjektet gitt meg erfaring med å planlegge, konfigurere, feilsøke og verifisere et domenemiljø. Jeg har dokumentert både resultatene og utfordringene underveis, og har fått en bedre forståelse av hvorfor systematisk testing og kontroll er viktig i drift av Windows Server.
