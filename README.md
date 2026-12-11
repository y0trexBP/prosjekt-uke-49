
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

| Enhet eller innstilling | Verdi / observasjon |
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

![Figur 1: Kontroll av servernavn, operativsystem og buildnummer på SERVER01. Skjermbildet viser at serveren kjører Windows Server 2025 Standard med buildnummer 26100.](bilder/d04e58bb-da43-4ea0-beaf-20cc406a044b.png)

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
| Active Directory-database | `C:\Windows\NTDS\` |
| Loggfiler | `C:\Windows\NTDS\` |
| SYSVOL | `C:\Windows\SYSVOL\` |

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

![Figur 13: Verifisering av den sikre domenekanalen fra CLIENT01 til ad.lab. NLTEST bekrefter kontakt med SERVER01.ad.lab, og både tilkoblingsstatus og tillitskontroll returnerer NERR_Success.](bilder/13_CLIENT01_NLTEST_Sikker_Domenekanal.png)

Jeg kontrollerte også den sikre domenekanalen med:

```powershell
nltest /sc_verify:ad.lab
```

Kontrollen viste `NERR_Success` for både domenekontrollerforbindelsen og verifiseringen av tillitsforholdet.

![Figur 14: Kontroll av domenemedlemskap på klientmaskinen. Resultatet viser at THOMASSKOLE er medlem av domenet ad.lab, og at PartOfDomain er True.](bilder/14_CLIENT01_Domenemedlemskap_Bekreftelse.png)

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

![Figur 17: Oversikt over sikkerhetsgruppene i Active Directory. GG_Users er en global sikkerhetsgruppe, mens DL_Felles_Les er en domenelokal sikkerhetsgruppe. Gruppene brukes til rollebasert tilgangsstyring etter AGDLP-prinsippet.](bilder/18_SERVER01_AD_Sikkerhetsgrupper_AGDLP.png)

### 7.4 Gruppemedlemskap og AGDLP

Bob Billy ble lagt til i den globale gruppen:

`GG_Users`

![Figur 18: Kontroll av medlemskap i den globale sikkerhetsgruppen GG_Users. Bob Billy (bob.billy) er registrert som medlem av gruppen.](bilder/19_SERVER01_AD_Medlemskap_GG_Users_Bob.png)

Deretter ble `GG_Users` lagt til som medlem av den domenelokale gruppen:

`DL_Felles_Les`

![Figur 19: Kontroll av medlemskap i den domenelokale sikkerhetsgruppen DL_Felles_Les. Den globale gruppen GG_Users er registrert som medlem, i tråd med AGDLP-prinsippet.](bilder/20_SERVER01_AD_Medlemskap_DL_Felles_Les.png)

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

![Figur 20: Kontroll av fellesmappen på SERVER01. Mappen C:\Felles er opprettet lokalt på serveren og brukes som lagringsområde for nettverksdelingen Felles.](bilder/21_SERVER01_Fellesmappe_Lokal_Placering.png)

Mappen ble delt på nettverket med navnet:

`Felles`

![Figur 21: Kontroll av SMB-delingen Felles på SERVER01. Nettverksressursen Felles peker til den lokale mappen C:\Felles og er tilgjengelig via UNC-stien \\SERVER01\Felles.](bilder/22_SERVER01_SMB_Deling_Felles.png)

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

![Figur 22: Kontroll av NTFS-tillatelsene på C:\Felles med ICACLS. Gruppen DL_Felles_Les har lesetilgang (RX), mens Administratorer og SYSTEM har full tilgang. Det vises også arvede tillatelser for BUILTIN\Users.](bilder/24_SERVER01_NTFS_Tillatelser_Felles.png)

### 8.3 Merknad om arvede NTFS-rettigheter

Ved kontroll av NTFS-rettighetene observerte jeg at den innebygde gruppen `BUILTIN\Users` også hadde arvet lesetilgang til `C:\Felles`.

Dette ble ikke endret under prosjektet. I dette labmiljøet ble det vurdert som akseptabelt fordi serveren kun brukes av meg og ikke har andre vanlige lokale brukere.

Jeg er likevel klar over at denne standardrettigheten kan gi andre lokale brukere lesetilgang dersom slike kontoer senere opprettes. Selv om en bruker blir nektet tilgang gjennom SMB-delingsrettighetene, kan de arvede NTFS-rettighetene gi lesetilgang dersom brukeren får tilgang til filsystemet på en annen måte.

Dette er derfor et punkt som bør vurderes på nytt dersom serveren tas i bruk av flere personer.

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

![Figur 23: Kontroll av SMB-tillatelsene på delingen Felles. Domain Admins har full tilgang, mens den domenelokale sikkerhetsgruppen DL_Felles_Les har lesetilgang.](bilder/23_SERVER01_SMB_Tillatelser_Felles.png)

Dette viste at både NTFS-rettighetene og SMB-rettighetene nå var konfigurert for tilgangsgruppen.

### 8.6 Praktisk tilgangstest med Bob Billy

Fra CLIENT01 åpnet jeg:

`\\SERVER01\Felles`

Jeg brukte domenebrukeren `AD\bob.billy`.

**Resultat:** Bob Billy fikk tilgang til fellesmappen.

![Figur 24: Praktisk tilgangstest fra CLIENT01 med brukerkontoen Bob Billy. Brukeren får åpnet nettverksdelingen \\SERVER01\Felles med lesetilgang.](bilder/25_CLIENT01_Bob_Billy_Tilgang_Felles.png)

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

![Figur 25: Kontroll av testbrukeren Kari Kontroll i Active Directory. Kontoen er aktivert og plassert i OU_TestUsers for testing av tilgangsstyring og gruppepolicy.](bilder/17_SERVER01_AD_Brukerkonto_Kari_Kontroll.png)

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

![Figur 27: Kontroll av gruppepolicyen GPO_TestUsers_Security på SERVER01. Resultatet bekrefter at policyen er opprettet i domenet ad.lab, og at alle policyinnstillinger er aktivert.](bilder/27_SERVER01_GPO_TestUsers_Security_Oversikt.png)

GPO-en ble koblet til `OU_TestUsers`.

![Figur 28: Kontroll av GPO-koblingen til OU_TestUsers i Active Directory. Resultatet bekrefter at GPO_TestUsers_Security er direkte koblet til OU-en, og at policyarv ikke er blokkert.](bilder/28_SERVER01_GPO_Kobling_OU_TestUsers.png)

Jeg konfigurerte følgende innstillinger under:

`User Configuration → Policies → Administrative Templates → Control Panel → Personalization`

| Policyinnstilling | Konfigurasjon |
|---|---|
| Enable screen saver | Enabled |
| Screen saver timeout | Enabled – 600 sekunder |
| Password protect the screen saver | Enabled |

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

Dette bekreftet at Windows krevde autentisering for å åpne den låste brukerøkten igjen.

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

Testen ble gjennomført etter at PSO-en var knyttet til Kari. Den effektive passordpolicyen for kontoen var kontrollert med `Get-ADUserResultantPasswordPolicy`, og resultatet viste at `PSO_TestUsers_Security` gjaldt for brukeren.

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

Jeg har ikke fastslått hvilken prosess eller handling som utløste akkurat denne hendelsen. Den kan derfor ikke knyttes sikkert til en bestemt brukerhandling eller til testen av fildelingen. Hendelsen dokumenterer et mislykket påloggingsforsøk, men ikke hva som startet forsøket.

### 11.5 Vurdering

Undersøkelsen viste hvordan Windows Security-loggen kan brukes til å skille mellom vellykkede og mislykkede påloggingsforsøk.

Den viste også betydningen av å undersøke flere felt i en hendelse, blant annet kontonavn, påloggingstype, kildeadresse og statuskoder.

Det er viktig å ikke trekke konklusjoner som loggdataene ikke gir grunnlag for. En hendelse med nettverkspålogging fra klientens IP-adresse viser ikke automatisk hvilken applikasjon eller handling som startet forsøket.

## 12. Feilsøking og tekniske utfordringer

### 12.1 Utfordringer under installasjon og konfigurasjon

Under arbeidet med Windows Server 2025 oppstod det flere tekniske utfordringer. Disse ble løst fortløpende ved hjelp av PowerShell, Windows Server-verktøy og kontroll av konfigurasjonen.

En viktig del av arbeidet var å kontrollere at serveren fungerte som domenekontroller, og at Active Directory, DNS og klientmaskinen kommuniserte som forventet.

Jeg brukte blant annet følgende kommandoer for å undersøke systemet:

```powershell
Get-Service
Get-ADDomain
Get-ADDomainController
dcdiag
```

Disse kommandoene gjorde det mulig å kontrollere tjenestestatus, domenekonfigurasjon og domenekontrollerens funksjonalitet.

### 12.2 Nettverks- og DNS-feilsøking

Under oppsettet var det viktig å kontrollere at CLIENT01 brukte SERVER01 som DNS-server.

Jeg undersøkte nettverkskonfigurasjonen med:

```powershell
ipconfig /all
```

Deretter testet jeg nettverksforbindelsen med:

```powershell
ping SERVER01
```

Jeg kontrollerte også DNS-oppslag med:

```powershell
nslookup ad.lab
```

Ved å kontrollere IP-konfigurasjon, gateway og DNS kunne jeg avdekke om problemer skyldtes nettverket eller domenetjenestene.

### 12.3 Feilsøking av domenetilkobling

For å kontrollere at klientmaskinen fant domenekontrolleren, brukte jeg:

```powershell
nltest /dsgetdc:ad.lab
```

Jeg kontrollerte også den sikre domenekanalen med:

```powershell
nltest /sc_verify:ad.lab
```

Disse testene viste at CLIENT01 kunne finne domenekontrolleren og kontrollere den sikre forbindelsen til domenet.

### 12.4 Feilsøking av fildeling

Under testing av fildelingen oppdaget jeg at Bob Billy ikke fikk tilgang selv om NTFS-rettighetene var konfigurert.

Ved nærmere undersøkelse viste det seg at SMB-delingsrettighetene ikke ga tilgang til den domenelokale gruppen.

Jeg brukte:

```powershell
Get-SmbShareAccess -Name "Felles"
```

Etter at jeg la til lesetilgang for `AD\DL_Felles_Les`, fungerte tilgangen som forventet.

En annen utfordring var at Windows beholdt en eksisterende SMB-økt under testing med ulike brukerkontoer. Dette ble løst ved å avslutte åpne forbindelser og starte klientmaskinen på nytt.

### 12.5 Feilsøking av passordpolicy

Under arbeidet med Fine-Grained Password Policy oppdaget jeg at innstillingen for reversibel kryptering var aktivert.

Jeg korrigerte dette med:

```powershell
Set-ADFineGrainedPasswordPolicy `
-Identity "PSO_TestUsers_Security" `
-ReversibleEncryptionEnabled $false
```

Deretter kontrollerte jeg den effektive passordpolicyen på nytt.

Dette viste hvor viktig det er å kontrollere resultatet etter at en policy er opprettet eller endret.

### 12.6 Læringsutbytte fra feilsøkingen

Feilsøkingen ga meg bedre forståelse av hvordan de ulike komponentene i et Windows Server-miljø henger sammen.

Jeg lærte blant annet at:

- DNS er avgjørende for at klientmaskiner skal finne domenekontrolleren.
- Nettverksproblemer kan påvirke domenetilkoblingen.
- SMB- og NTFS-rettigheter må begge være riktig konfigurert for å gi tilgang til en delt mappe.
- Eksisterende nettverkssesjoner kan påvirke testing med ulike brukerkontoer.
- En opprettet gruppepolicy eller passordpolicy må kontrolleres etter at den er tatt i bruk.
- Hendelseslogger og PowerShell er nyttige verktøy for feilsøking.

Feilsøkingen var en viktig del av prosjektet og bidro til at jeg fikk en bedre forståelse av hvordan Windows Server fungerer i praksis.

## 13. Omstart og kontroll av funksjonalitet

### 13.1 Formål

Etter at konfigurasjonen var gjennomført, startet jeg serveren og klientmaskinen på nytt for å kontrollere at oppsettet fungerte videre etter omstart.

Testene i dette kapitlet ble gjennomført etter omstart og hadde som formål å kontrollere at funksjonaliteten som tidligere var etablert og verifisert, fortsatt fungerte.

### 13.2 Kontroll av domenetjenester på SERVER01

Etter omstart logget jeg inn på SERVER01 og kontrollerte at de viktigste domenetjenestene var startet.

Jeg brukte:

```powershell
Get-Service NTDS,DNS,Netlogon,KDC
```

Tjenestene skulle ha status `Running`.

**Bilde 32:** Kontroll av sentrale domenetjenester på SERVER01 etter omstart. NTDS, DNS, Netlogon og KDC er startet og har status Running.

![Figur 32: AD DS- og DNS-tjenester etter omstart av SERVER01](bilder/32_SERVER01_AD_DNS_Tjenester_Etter_Omstart.png)

### 13.3 Kontroll av domenetilkobling fra CLIENT01

Etter omstart av klientmaskinen logget jeg inn med domenebrukeren og kontrollerte at klienten fortsatt var koblet til domenet.

Jeg brukte:

```powershell
whoami
```

Resultatet viste domenebrukeren som var logget inn.

Deretter kontrollerte jeg domenetilkoblingen med:

```powershell
nltest /sc_verify:ad.lab
```

**Bilde 33:** Kontroll av den sikre domenekanalen fra CLIENT01 etter omstart. NLTEST bekrefter at forbindelsen til domenet ad.lab fungerer.

![Figur 33: DCDIAG-sluttkontroll etter omstart av SERVER01](bilder/33_SERVER01_DCDIAG_Sluttkontroll_Etter_Omstart.png)

### 13.4 Kontroll av DNS etter omstart

Jeg kontrollerte også at klientmaskinen fortsatt kunne slå opp domenet:

```powershell
nslookup ad.lab
```

Resultatet viste at DNS-oppslaget fungerte etter omstart.

**Bilde 34:** DNS-oppslag fra CLIENT01 etter omstart. Klienten finner domenet ad.lab gjennom den konfigurerte DNS-serveren.

![Figur 34: NLTEST-verifisering av sikker domenekanal på CLIENT01](bilder/34_CLIENT01_NLTEST_Sikker_Domenekanal_Sluttkontroll.png)


### 13.5 Kontroll av nettverksdeling

Til slutt kontrollerte jeg at nettverksdelingen fortsatt var tilgjengelig etter omstart.

Jeg åpnet:

`\\SERVER01\Felles`

Tilgangen ble kontrollert med den aktuelle domenebrukeren.

**Bilde 35:** Kontroll av nettverksdelingen Felles fra CLIENT01 etter omstart. Den delte mappen er fortsatt tilgjengelig gjennom nettverksstien `\\SERVER01\Felles`.

![Figur 35: Bob og Billys tilgang til fellesområdet etter omstart](bilder/35_CLIENT01_Bob_Billy_Tilgang_Felles_Etter_Omstart.png)

### 13.6 Resultat

Kontrollene etter omstart viste at de sentrale domenetjenestene var startet, at klientmaskinen fortsatt kunne kommunisere med domenet, og at DNS-oppslag fungerte.

Nettverksdelingen var også tilgjengelig etter omstart.

Dette viste at de viktigste delene av oppsettet fungerte videre etter at serveren og klientmaskinen hadde blitt startet på nytt.

## 14. Sluttkontroll og akseptansetest

### 14.1 Formål

Formålet med sluttkontrollen var å oppsummere og kontrollere at kravene til Windows Server 2025-miljøet var oppfylt.

Jeg vurderte både praktiske tester, konfigurasjonskontroller og tidligere dokumenterte resultater.

### 14.2 Kontroll av server og domenekontroller

SERVER01 ble kontrollert som domenekontroller for domenet `ad.lab`.

Jeg hadde tidligere kontrollert domenekonfigurasjonen med:

```powershell
Get-ADDomain
Get-ADDomainController
dcdiag
```

Resultatene viste at domenet var opprettet, at SERVER01 var registrert som domenekontroller, og at de sentrale domenefunksjonene fungerte.

### 14.3 Kontroll av klient og domenemedlemskap

CLIENT01 var medlem av domenet `ad.lab`.

Tidligere tester med `nltest` bekreftet at klienten kunne finne domenekontrolleren og kontrollere den sikre domenekanalen.

Etter omstart ble domenetilkoblingen kontrollert på nytt. Resultatene viste at klienten fortsatt hadde kontakt med domenet.

### 14.4 Kontroll av passordpolicy

Den effektive passordpolicyen for Kari var tidligere kontrollert og verifisert. Resultatet viste at `PSO_TestUsers_Security` var tilordnet kontoen med de planlagte sikkerhetsinnstillingene.

Følgende krav var konfigurert:

- Minimum passordlengde på 12 tegn.
- Kompleksitetskrav aktivert.
- Passordhistorikk på 24 passord.
- Maksimal passordalder på 90 dager.
- Kontolåsing etter fem feilaktige forsøk.
- Låsevarighet på 15 minutter.
- Reversibel kryptering deaktivert.

Den praktiske testen med et passord som var kortere enn minimumskravet, viste at Active Directory avviste passordet.

Kontolåsingsfunksjonen var konfigurert og kontrollert i policyen, men ble ikke testet ved å låse kontoen med vilje.

### 14.5 Kontroll av tilgangsstyring

Tilgangsstyringen på fellesmappen ble testet med to ulike brukerkontoer.

| Bruker | Gruppemedlemskap | Resultat |
|---|---|---|
| Bob Billy | GG_Users og indirekte DL_Felles_Les | Fikk lesetilgang |
| Kari Kontroll | Ikke medlem av tilgangsgruppene | Ble nektet tilgang |

Testene viste at AGDLP-strukturen fungerte etter hensikten.

Både SMB-delingsrettigheter og NTFS-rettigheter ble kontrollert.

### 14.6 Samlet akseptansetest

Akseptansetesten bygger på både praktiske tester, kontroll av konfigurasjon og tidligere verifiserte resultater. Ikke alle funksjonene ble testet på nytt etter omstart.

| Krav | Kontrollmetode | Resultat |
|---|---|---|
| Windows Server 2025 installert | Kontroll av serveren | Godkjent |
| Active Directory installert | Get-ADDomain og AD-verktøy | Godkjent |
| DNS konfigurert | nslookup og DNS-kontroller | Godkjent |
| CLIENT01 medlem av domenet | Domenekontroll og NLTEST | Godkjent |
| Domenebrukere opprettet | Active Directory-kontroll | Godkjent |
| Sikkerhetsgrupper opprettet | Active Directory-kontroll | Godkjent |
| AGDLP-struktur konfigurert | Kontroll av gruppemedlemskap | Godkjent |
| Fellesmappe opprettet | Kontroll av SMB-deling | Godkjent |
| NTFS-rettigheter konfigurert | ICACLS | Godkjent |
| SMB-rettigheter konfigurert | Get-SmbShareAccess | Godkjent |
| Bob Billy får tilgang | Praktisk test | Godkjent |
| Kari Kontroll nektes tilgang | Praktisk test | Godkjent |
| GPO konfigurert | Group Policy Management og GPResult | Godkjent |
| Skjermsparerinnstillinger registrert | Registerkontroll | Godkjent |
| Passordbeskyttelse ved låsing | Win + L-test | Godkjent |
| Fine-Grained Password Policy | Effektiv policy kontrollert | Godkjent |
| Kort passord avvist | Praktisk passordtest | Godkjent |
| Kontolåsing konfigurert | Kontroll av effektiv policy | Godkjent |
| Sikkerhetslogging undersøkt | Event Viewer | Godkjent |
| Funksjonalitet kontrollert etter omstart | Tjenester, DNS og domenekanal | Godkjent |

### 14.7 Begrensninger

Selv om de sentrale funksjonene ble konfigurert og kontrollert, var det enkelte tester som ikke ble gjennomført fullt ut.

Blant annet ble ikke følgende funksjoner testet praktisk:

- Automatisk oppstart av skjermspareren etter nøyaktig 600 sekunder.
- Faktisk kontolåsing etter fem feilaktige påloggingsforsøk.
- Alle konfigurasjonsområder ble ikke testet på nytt etter omstart.

Disse punktene er derfor dokumentert som konfigurerte eller tidligere kontrollerte, og ikke som fullstendig praktisk testet etter omstart.

## 15. Konklusjon og egenvurdering

### 15.1 Konklusjon

Gjennom prosjektet har jeg installert, konfigurert og testet et Windows Server 2025-miljø med Active Directory og DNS.

Jeg har opprettet domenet `ad.lab`, konfigurert SERVER01 som domenekontroller og koblet CLIENT01 til domenet.

Videre har jeg opprettet brukere, organisasjonsenheter og sikkerhetsgrupper. Jeg har også konfigurert fildeling med NTFS- og SMB-rettigheter etter AGDLP-prinsippet.

Jeg har opprettet og testet gruppepolicy for skjermsparer og passordbeskyttelse. I tillegg har jeg konfigurert en Fine-Grained Password Policy for testbrukeren Kari Kontroll.

Under arbeidet har jeg brukt PowerShell, Active Directory-verktøy, Group Policy Management og Event Viewer til konfigurasjon, kontroll og feilsøking.

Resultatene viser at de viktigste funksjonene i miljøet fungerer som forventet. Klientmaskinen kan kommunisere med domenekontrolleren, DNS-oppslag fungerer, og tilgangsstyringen på fellesmappen gir ulike resultater avhengig av brukerens gruppemedlemskap.

Prosjektet viser dermed at jeg har kunnet etablere, konfigurere, teste og dokumentere et fungerende Windows Server 2025-domenemiljø, samtidig som jeg har identifisert og håndtert tekniske utfordringer underveis.

### 15.2 Egenvurdering

Jeg synes prosjektet har gitt meg bedre forståelse av hvordan et Windows Server-miljø bygges opp og administreres.

Jeg har særlig lært mer om:

- Active Directory og domenekontrollere.
- DNS og nettverkskommunikasjon.
- Organisering av brukere og sikkerhetsgrupper.
- AGDLP-prinsippet og tilgangsstyring.
- Forskjellen mellom SMB- og NTFS-rettigheter.
- Gruppepolicy og sikkerhetsinnstillinger.
- Fine-Grained Password Policy.
- Sikkerhetslogging og hendelsesanalyse.
- PowerShell som administrasjons- og feilsøkingsverktøy.

Jeg har også erfart at det er viktig å teste konfigurasjonen i praksis. Det er ikke alltid nok at en innstilling ser riktig ut i administrasjonsverktøyet. Den må også kontrolleres fra klientmaskinen og med de aktuelle brukerkontoene.

Et eksempel på dette var fildelingen, der NTFS-rettighetene var konfigurert, men SMB-delingsrettighetene først hindret tilgang. Et annet eksempel var passordpolicyen, der jeg oppdaget og korrigerte innstillingen for reversibel kryptering.

### 15.3 Videre forbedringer

Dersom jeg skulle videreutvikle miljøet, ville jeg blant annet:

- Gjennomført flere praktiske sikkerhetstester.
- Testet kontolåsing med kontrollerte feilaktige påloggingsforsøk.
- Målt at skjermspareren faktisk starter etter 600 sekunder.
- Gjennomgått arvede NTFS-rettigheter grundigere.
- Dokumentert flere detaljer fra hendelsesloggene.
- Testet sikkerhetskopiering og gjenoppretting av domenemiljøet.
- Undersøkt muligheter for ytterligere sikkerhetsherding av serveren.

### 15.4 Avsluttende vurdering

Prosjektet har gitt meg praktisk erfaring med installasjon, konfigurasjon, administrasjon og feilsøking i Windows Server 2025.

Jeg har fått en bedre forståelse av hvordan Active Directory, DNS, gruppepolicy og tilgangsstyring fungerer sammen i et domenemiljø.

Jeg vurderer prosjektet som vellykket fordi de viktigste kravene ble konfigurert og kontrollert, og fordi jeg har dokumentert både resultatene og utfordringene som oppstod underveis.
