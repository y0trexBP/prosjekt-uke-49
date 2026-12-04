# prosjekt-uke-49

# Windows Server-prosjekt – Sjekkpunkt 0–2

## Sjekkpunkt 0 – Planlegging og kartlegging

### Nettverkstopologi

Nettverket består av følgende komponenter:

- Skolens Ethernet-forbindelse
- Ruter
- Switch
- Windows Server 2025
- Windows 11-klient

Serveren og klienten er koblet til samme lokale nettverk via switchen.

### Nettverksplan

| Enhet / innstilling | Planlagt verdi |
|---|---|
| Servernavn | SERVER01 |
| Klientnavn | CLIENT01 |
| Domenenavn | ad.lab |
| NetBIOS-navn | AD |
| Server-IP | 192.168.0.10 |
| Klient-IP | 192.168.0.20 |
| Nettverksmaske | 255.255.255.0 |
| Standard gateway | 192.168.0.1 |
| DNS-server for klient | 192.168.0.10 |

IP-adressene er planlagt som statiske adresser utenfor ruterens DHCP-område.

---

## Sjekkpunkt 1 – Klargjøring av Windows Server

### Operativsystem

- Operativsystem: Windows Server 2025 Standard
- OS Build: 26100
- Opprinnelig maskinnavn: WIN-06JG1A8Q114
- Nytt maskinnavn: SERVER01

### Endring av servernavn

Servernavnet ble endret med PowerShell:

`Rename-Computer -NewName "SERVER01"`

En omstart var nødvendig for at det nye navnet skulle bli aktivt.

Etter omstart ble navnet kontrollert med:

`hostname`

Resultat: SERVER01.

### Konfigurering av statisk IP

Serveren fikk følgende nettverksinnstillinger:

| Innstilling | Verdi |
|---|---|
| IPv4-adresse | 192.168.0.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.0.1 |
| DHCP | Deaktivert |
| DNS (midlertidig) | 192.168.0.1 |

### Feilsøking – Manglende internettilgang etter statisk IP

**Symptom:**

Etter at serveren fikk statisk IP-adresse, viste Windows at den var tilkoblet nettverket, men nettsider som YouTube kunne ikke åpnes.

**Hypotese:**

Problemet kunne skyldes DNS-konfigurasjonen.

**Tester:**

- `ping 192.168.0.1` – 0 % pakketap.
- `ping 1.1.1.1` – 0 % pakketap.
- `nslookup youtube.com` – feilet.

**Funn:**

Serveren hadde kontakt med ruteren og internett via IP-adresse, men DNS-oppslag fungerte ikke. Windows brukte DNS-adressen `fec0:0:0:ffff::1`.

**Løsning:**

DNS-serveren ble endret via Windows-nettverksinnstillinger til:

`192.168.0.1`

**Retest:**

Internettilgangen fungerte igjen, og serveren kunne åpne nettsider.

**Læringspunkt:**

DNS oversetter domenenavn til IP-adresser. En maskin kan ha fungerende nettverksforbindelse og internettilgang via IP, men likevel ikke kunne åpne nettsider dersom DNS ikke fungerer.

---

## Sjekkpunkt 2 – Installasjon og opprettelse av Active Directory

### Installasjon av serverroller

Via Server Manager → Manage → Add Roles and Features ble følgende roller installert:

1. Active Directory Domain Services (AD DS)
2. DNS Server

Installasjonen ble utført med Role-based or feature-based installation.

### Opprettelse av nytt domene

Serveren ble promotert til domenekontroller via:

Server Manager → Notifications → Promote this server to a domain controller.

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

### Lagringsplasseringer

Standardplasseringene ble beholdt:

| Komponent | Plassering |
|---|---|
| Active Directory database | C:\Windows\NTDS |
| Log files | C:\Windows\NTDS

## Kontroll av Active Directory og DNS på SERVER01

Etter installasjonen av Active Directory Domain Services (AD DS) og DNS utførte jeg flere kontroller for å bekrefte at domenekontrolleren fungerte som forventet.

### 1. Kontroll av nødvendige tjenester

Jeg brukte følgende PowerShell-kommando:

```powershell
Get-Service DNS,NTDS,Netlogon,KDC,DFSR
```

Alle fem tjenestene hadde status `Running`.

Dette bekreftet at de grunnleggende tjenestene for Active Directory, DNS, Kerberos, Netlogon og SYSVOL-replikering var startet.

### 2. Kontroll av domenekontrolleren

Jeg kjørte:

```powershell
dcdiag /test:Advertising /test:Services /test:SysVolCheck /test:NetLogons
```

Alle testene bestod:

- Connectivity
- Advertising
- SysVolCheck
- NetLogons
- Services

Dette bekreftet at SERVER01 annonserte seg som domenekontroller, og at nødvendige tjenester og SYSVOL var tilgjengelige.

### 3. Kontroll av DNS på SERVER01

Jeg kontrollerte hvilken DNS-server SERVER01 brukte:

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

Resultatet viste:

```text
127.0.0.1
```

Dette betyr at serveren bruker sin egen DNS-tjeneste.

Deretter kontrollerte jeg DNS-sonene:

```powershell
Get-DnsServerZone
```

Følgende viktige soner ble funnet:

- `ad.lab`
- `_msdcs.ad.lab`

Begge sonene var Active Directory-integrerte (`IsDsIntegrated = True`).

### 4. Test av DNS-oppslag på SERVER01

Jeg testet om serverens eget domenenavn kunne slås opp:

```powershell
Resolve-DnsName SERVER01.ad.lab
```

Resultatet viste IPv4-adressen:

```text
192.168.0.10
```

Jeg testet også LDAP-tjenesten gjennom et SRV-oppslag:

```powershell
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.ad.lab
```

Oppslaget fant `server01.ad.lab` på port `389`.

**Resultat:** DNS-sonene og nødvendige DNS-oppføringer for Active Directory fungerte.

## Klientoppsett – CLIENT01 (Windows 11)

Klientmaskinen er en bærbar PC med Windows 11. Det faktiske datamaskinnavnet er `ThomasSkole`, men i prosjektdokumentasjonen refereres den til som `CLIENT01`.

### 5. Kontroll av nettverk på klienten

Jeg brukte kommandoen:

```powershell
ipconfig
```

Klienten hadde følgende nettverksinnstillinger:

| Innstilling | Verdi |
|---|---|
| IPv4-adresse | 192.168.0.11 |
| Nettverksmaske | 255.255.255.0 |
| Standard gateway | 192.168.0.1 |

Klienten var koblet til samme lokale nettverk som SERVER01.

### 6. Konfigurering av DNS på klienten

For at klienten skulle kunne finne Active Directory-domenet, måtte DNS peke til SERVER01.

Jeg brukte:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "192.168.0.10"
```

Deretter kontrollerte jeg innstillingen med:

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4
```

Resultatet viste at DNS-serveren var `192.168.0.10`.

### 7. Testing av nettverkskontakt og DNS

Jeg testet forbindelsen til serveren:

```powershell
ping 192.168.0.10
```

Resultatet var fire mottatte pakker og 0 % pakketap.

Deretter testet jeg DNS-oppslaget:

```powershell
nslookup ad.lab
```

Resultatet viste at domenet `ad.lab` ble funnet på IP-adressen `192.168.0.10`.

### 8. Finne domenekontrolleren fra klienten

Til slutt brukte jeg:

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

Kommandoen ble fullført uten feil.

**Resultat:** Klienten kunne kommunisere med SERVER01, utføre DNS-oppslag og finne domenekontrolleren for `ad.lab`.

### Oppsummering

Kontrollene viste at:

- AD DS og DNS fungerer på SERVER01.
- Nødvendige Active Directory-tjenester kjører.
- DNS-sonene for domenet finnes.
- Klienten har nettverkskontakt med serveren.
- Klienten bruker riktig DNS-server.
- Klienten kan finne domenekontrolleren gjennom Active Directory.

Neste planlagte steg er å melde CLIENT01 inn i domenet `ad.lab`.


### Opprettelse av domenebruker

Det ble opprettet en vanlig domenebruker i Active Directory med følgende informasjon:

- **Navn:** Bob Billy
- **Brukernavn:** bob.billy
- **UPN:** bob.billy@ad.lab
- **Organisasjonsenhet:** OU_Users
- **Kontostatus:** Aktivert

Brukeren ble opprettet med PowerShell ved hjelp av `New-ADUser`. Deretter ble det satt et passord med `Set-ADAccountPassword`, og kontoen ble aktivert med `Enable-ADAccount`.

Til slutt ble kontoen kontrollert med `Get-ADUser`. Resultatet viste `Enabled = True`, som bekrefter at brukerkontoen 


**Merknad om arvede NTFS-rettigheter**

Ved kontroll av NTFS-rettighetene ble det observert at den innebygde gruppen `BUILTIN\Users` også har arvet lesetilgang til mappen `C:\Felles`.

Dette er ikke vurdert som et sikkerhetsproblem i dette labmiljøet, siden serveren kun brukes av meg og ikke har andre vanlige lokale brukere. Jeg er likevel klar over at denne standardrettigheten kan gi andre lokale brukere lesetilgang dersom slike kontoer senere opprettes.

Den planlagte tilgangsstyringen gjennom AD-gruppene er fortsatt satt opp med `DL_Felles_Les` som egen lesetilgangsgruppe.er aktiv.

### Opprettelse av fellesmappe og tilgangsstyring med AGDLP

Det ble opprettet en mappe på serveren med plasseringen `C:\Felles`. Mappen ble deretter delt på nettverket med navnet `Felles`, slik at klientmaskinen kunne nå den via nettverksstien:

`\\SERVER01\Felles`

**Oppsett av tilgangsgrupper**

Tilgangsstyringen ble bygget opp etter AGDLP-prinsippet:

- Bob Billy ble lagt til i den globale sikkerhetsgruppen `GG_Users`.
- `GG_Users` ble lagt inn i den domenelokale gruppen `DL_Felles_Les`.
- `DL_Felles_Les` ble gitt lesetilgang til fellesmappen.

**NTFS-rettigheter**

Gruppen `AD\DL_Felles_Les` ble tildelt Read & Execute (RX) på `C:\Felles`. Rettighetene ble satt til å arves av filer og undermapper.

**Feilsøking av nettverkstilgang**

Ved første forsøk på å åpne `\\SERVER01\Felles` fra klientmaskinen fikk Bob Billy beskjed om at han ikke hadde tillatelse til å åpne mappen.

Vi startet systematisk feilsøking ved å undersøke både NTFS-rettighetene og SMB-delingsrettighetene.

1. NTFS-rettighetene ble kontrollert med `icacls C:\Felles`. Resultatet viste at `AD\DL_Felles_Les` hadde korrekt lesetilgang.
2. SMB-delingsrettighetene ble kontrollert med `Get-SmbShareAccess -Name "Felles"`.
3. Kontrollresultatet viste at bare `AD\Domain Admins` hadde tilgang til nettverksdelingen. `AD\DL_Felles_Les` manglet derfor nødvendig tilgang på delingsnivå.

**Løsning**

Vi la til lesetilgang for den domenelokale gruppen med følgende kommando:

`Grant-SmbShareAccess -Name "Felles" -AccountName "AD\DL_Felles_Les" -AccessRight Read -Force`

Etterpå ble SMB-rettighetene kontrollert på nytt. Resultatet viste:

- `AD\Domain Admins`: Full
- `AD\DL_Felles_Les`: Read

**Retest og resultat**

Vi gikk tilbake til Windows 11-klientmaskinen og forsøkte å åpne `

### Test av tilgangsstyring med to domenebrukere

For å kontrollere at tilgangsstyringen på fellesmappen fungerte som planlagt, ble det gjennomført tester fra Windows 11-klienten CLIENT01 med to forskjellige domenebrukere.

**Test 1 – Bob Billy**

Bob Billy var medlem av den globale sikkerhetsgruppen `GG_Users`, som igjen var medlem av den domenelokale gruppen `DL_Felles_Les`.

Fra CLIENT01 ble fellesmappen åpnet via `\\SERVER01\Felles` med legitimasjonen `AD\bob.billy`.

**Resultat:** Tilgang ble gitt. Bob Billy kunne åpne fellesmappen.

**Test 2 – Kari Kontroll**

Kari Kontroll var en aktiv domenebruker, men var kun medlem av standardgruppen `Domain Users`. Hun var ikke medlem av `GG_Users` eller `DL_Felles_Les`.

Fra CLIENT01 ble det forsøkt å åpne den samme fellesmappen med legitimasjonen `AD\kari.kontroll`.

**Resultat:** Tilgang ble avslått av Windows.

**Kontroll av SMB-tilkobling**

PowerShell-kommandoen `Get-SmbConnection` ble brukt til å kontrollere hvilken legitimasjon Windows benyttet. Resultatet viste `AD\kari.kontroll` for SMB-tilkoblingen til `Felles`, noe som bekreftet at testen ble utført med riktig konto.

En omstart av klientmaskinen ble senere brukt til å avslutte den eksisterende SMB-økten før testen med Bob Billy.

**Konklusjon**

Testene viste at tilgangsstyringen fungerte etter hensikten. Bob Billy fikk tilgang gjennom gruppemedlemskapet i AGDLP-strukturen, mens Kari Kontroll ble nektet tilgang fordi hun ikke var medlem av tilgangsgruppene.

Dette bekrefter at både gruppemedlemskap og SMB-/NTFS-rettigheter bidrar til å styre tilgangen til fellesmappen.

### Gruppepolicy – Automatisk skjermsparer og sikker låsing

Det ble opprettet en egen OU kalt `OU_TestUsers` i Active Directory. Brukeren Kari Kontroll ble flyttet fra `OU_Users` til denne OU-en for å kunne teste gruppepolicy uten å påvirke øvrige brukere.

En ny Group Policy Object med navnet `GPO_TestUsers_Security` ble opprettet og koblet til `OU_TestUsers`.

Følgende brukerinnstillinger ble konfigurert:

| Policyinnstilling | Konfigurasjon |
|---|---|
| Enable screen saver | Enabled |
| Screen saver timeout | 600 sekunder |
| Password protect the screen saver | Enabled |

**Testing fra CLIENT01**

Jeg logget inn på Windows 11-klienten med domenebrukeren `AD\kari.kontroll`.

Kommandoen `gpupdate /force` ble kjørt for å hente og behandle oppdaterte gruppepolicyer.

Deretter ble `gpresult /r /scope:user` brukt til å kontrollere anvendte brukerpolicyer. Resultatet viste `GPO_TestUsers_Security` under Applied Group Policy Objects.

Registerverdiene ble kontrollert med:

`reg query "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop"`

Resultatet viste:

- `ScreenSaveActive = 1`
- `ScreenSaveTimeOut = 600`
- `ScreenSaverIsSecure = 1`

**Praktisk funksjonstest**

Klienten ble låst med hurtigtasten `Win + L`. Ved forsøk på å gå tilbake til brukerøkten krevde Windows passord.

**Konklusjon**

Testene bekreftet at gruppepolicyen ble anvendt på riktig domenebruker, og at de konfigurerte registerverdiene var til stede på klientmaskinen. Den praktiske testen bekreftet at brukerøkten krevde autentisering etter låsing.

Automatisk aktivering etter 600 sekunder er konfigurert, men er ikke separat tidsmålt i denne testen.


## Fine-Grained Password Policy (PSO)

### Formål

Formålet med denne delen var å konfigurere en egen passordpolicy for testbrukeren Kari Kontroll. Dette ble gjort ved hjelp av Fine-Grained Password Policy (PSO) i Active Directory.

En PSO gjør det mulig å gi bestemte brukere eller sikkerhetsgrupper andre passordkrav enn standardpolicyen for domenet. I dette prosjektet ble policyen knyttet direkte til brukeren `kari.kontroll`.

### Undersøkelse av standard passordpolicy

Før jeg opprettet en egen policy, undersøkte jeg domenets eksisterende passordinnstillinger med PowerShell:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

Undersøkelsen viste blant annet at standardpolicyen hadde minimumslengde på 7 tegn, kompleksitetskrav aktivert og passordhistorikk på 24 passord. Kontolåsing var ikke aktivert, siden terskelverdien var satt til 0.

Jeg valgte å opprette en separat policy for testbrukeren i stedet for å endre standardpolicyen for hele domenet.

### Opprettelse av PSO

Jeg opprettet en ny Fine-Grained Password Policy med navnet `PSO_TestUsers_Security`.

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

Policyen ble opprettet med følgende PowerShell-kommando:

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

### Tilknytning til bruker

En viktig detalj med Fine-Grained Password Policy er at den ikke kan knyttes direkte til en OU. Den må knyttes til bestemte brukere eller støttede sikkerhetsgrupper.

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

Resultatet viste at `PSO_TestUsers_Security` var den effektive policyen for Kari, med minimum 12 tegn, kompleksitetskrav aktivert og kontolåsing etter fem feilaktige forsøk.

### Feilsøking og korrigering

Under kontrollen oppdaget jeg at `ReversibleEncryptionEnabled` hadde verdien `True` i den effektive policyen. Dette var ikke ønsket, siden reversibel passordkryptering kan gjøre det mulig å gjenopprette passord i lesbar form.

Jeg undersøkte og korrigerte innstillingen med:

```powershell
Set-ADFineGrainedPasswordPolicy `
-Identity "PSO_TestUsers_Security" `
-ReversibleEncryptionEnabled $false
```

Etter korrigeringen kontrollerte jeg den effektive policyen på nytt. Resultatet viste:

```text
ReversibleEncryptionEnabled : False
```

Dermed var innstillingen korrigert og verifisert.

### Praktisk test av passordkrav

For å undersøke om passordpolicyen faktisk ble håndhevet, forsøkte jeg å sette et testpassord som var kortere enn minimumskravet på 12 tegn.

Jeg brukte følgende PowerShell-kommandoer:

```powershell
$TestPassword = ConvertTo-SecureString "KortTest1!" -AsPlainText -Force

Set-ADAccountPassword -Identity "kari.kontroll" -NewPassword $TestPassword
```

Active Directory avviste forsøket med følgende feilmelding:

```text
The password does not meet the length, complexity, or history requirement of the domain.
```

Dette viste at Active Directory håndhevet passordkravene. Siden testpassordet var kortere enn 12 tegn, var minimumslengden den forventede årsaken til avvisningen.

Det eksisterende passordet ble ikke endret.

### Kontroll etter testen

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

### Resultat og vurdering

Fine-Grained Password Policy ble opprettet, knyttet til riktig testbruker og kontrollert gjennom Active Directory.

Den effektive policyen viste de planlagte innstillingene, inkludert at reversibel kryptering var deaktivert. Den praktiske testen viste også at et passord som var kortere enn minimumskravet, ble avvist.

Jeg oppdaget og rettet en uønsket sikkerhetsinnstilling underveis. Dette viste hvor viktig det er å kontrollere den effektive konfigurasjonen, og ikke bare anta at innstillingene er riktige fordi opprettelsen av policyen gikk gjennom uten feil.

**Konklusjon:** Fine-Grained Password Policy fungerer som planlagt for testbrukeren Kari Kontroll. Passordkravene er konfigurert og verifisert, og testkontoen er fortsatt tilgjengelig etter testen.


### Sikkerhetslogging og analyse av hendelser

**Formål**

Formålet med denne delen var å undersøke hvordan Windows Server registrerer vellykkede og mislykkede pålogginger, og hvordan hendelsesloggen kan brukes til sikkerhetsovervåking og feilsøking.

**Gjennomføring**

På SERVER01 åpnet jeg Event Viewer og navigerte til:

`Windows Logs → Security`

Jeg filtrerte loggen på hendelses-ID 4624 og 4625.

**Undersøkelse av Event ID 4624 – Vellykket pålogging**

En hendelse med følgende verdier ble undersøkt:

- Account Name: `SERVER01$`
- Logon Type: `3`
- Source Network Address: `::1`
- Source Port: `63801`

Logon Type 3 betyr nettverkspålogging. Kontoen `SERVER01$` er datamaskinkontoen til domenekontrolleren, ikke en vanlig brukerkonto. IP-adressen `::1` er IPv6-adressen for localhost, og viser at forespørselen kom fra serveren selv.

Hendelsen ble derfor tolket som lokal nettverkskommunikasjon fra SERVER01. Det var ikke grunnlag for å knytte den direkte til Bob Billys tilgang til den delte mappen.

**Undersøkelse av Event ID 4625 – Mislykket pålogging**

En hendelse med følgende verdier ble undersøkt:

- Account Name: `thomasl.98@outlook.com`
- Logon Type: `3`
- Source Network Address: `192.168.0.11`
- Failure Reason: `Unknown user name or bad password`
- Status: `0xc000006d`
- Sub Status: `0xc0000064`

Event ID 4625 viser at en pålogging mislyktes. Logon Type 3 viser at det var en nettverkspålogging. Kildeadressen `192.168.0.11` samsvarte med IP-adressen til klientmaskinen CLIENT01.

Statuskoden `0xc000006d` angir en generell innloggingsfeil, mens Sub Status `0xc000006


### Systematisk feilsøking og verifisering

**Formål**

Formålet var å kontrollere kommunikasjonen mellom CLIENT01 og SERVER01, og undersøke om DNS, Active Directory, sikker kanal og fildeling fungerte som forventet.

Testene ble gjennomført trinnvis. Resultatene ble vurdert før neste kontroll ble utført.

**Test 1 – DNS-oppslag**

På CLIENT01 ble følgende kommando kjørt:

`Resolve-DnsName SERVER01.ad.lab`

Resultatet viste at `SERVER01.ad.lab` ble oversatt til IPv4-adressen `192.168.0.10`.

Dette bekreftet at klienten kunne finne serveren gjennom DNS.

**Resultat: Bestått.**

**Test 2 – Finne domenekontroller**

Følgende kommando ble kjørt:

`nltest /dsgetdc:ad.lab`

Resultatet viste:

- DC: `SERVER01.ad.lab`
- Address: `192.168.0.10`
- Dom Name: `ad.lab`
- Forest Name: `ad.lab`

Kommandoen ble avsluttet med `The command completed successfully`.

Dette bekreftet at klienten fant riktig domenekontroller.

**Resultat: Bestått.**

**Test 3 – Kontroll av sikker kanal**

Følgende kommando ble kjørt:

`nltest /sc_verify:ad.lab`

Det første forsøket ga feilmeldingen:

`ERROR_ACCESS_DENIED (0x5)`

En mulig årsak var manglende administratorrettigheter til å utføre kontrollen. PowerShell ble derfor startet med administratorrettigheter, og kommandoen ble kjørt på nytt.

Det andre forsøket ga:

- Trusted DC Name: `SERVER01.ad.lab`
- Trusted DC Connection Status: `NERR_Success`
- Trust Verification Status: `NERR_Success`

Dette bekreftet at klienten hadde en fungerende sikker kanal mot domenekontrolleren.

**Resultat: Bestått etter ny test med administratorrettigheter.**

**Test 4 – Tilgang til delt mappe**

Fra CLIENT01 ble følgende nettverksadresse åpnet:

`\\SERVER01\Felles`

Det ble benyttet domenebrukeren `AD\bob.billy`.

Klienten fikk tilgang til den delte mappen. Dette bekreftet at SMB-tilkoblingen og tilgangsrettighetene fungerte.

**Resultat: Bestått.**

**Samlet vurdering**

Alle fire kontrollene ble gjennomført med forventet sluttresultat. Den første feilen ved kontroll av sikker kanal skyldtes manglende tilgang til å utføre kontrollen, og ikke en bekreftet feil i domenet. Ved å starte PowerShell som administrator kunne kontrollen gjennomføres.

Testene viste at DNS, domenekontrolleroppdagelse, sikker kanal og tilgang til den delte mappen fungerte.

### Kontrollert omstart av SERVER01

**Formål**

Formålet var å kontrollere at Windows Server 2025 startet normalt etter en omstart, og at Active Directory, DNS, nettverkstilkobling og fildeling fortsatt fungerte etter oppstart.

**Gjennomføring**

SERVER01 ble startet kontrollert på nytt ved hjelp av PowerShell-kommandoen:

`Restart-Computer`

CLIENT01 ble stående på og tilkoblet nettverket mens serveren startet på nytt.

Etter at SERVER01 var ferdig startet, ble flere kontroller gjennomført.

**Test 1 – Kontroll av sentrale tjenester**

Følgende kommando ble kjørt på SERVER01:

`Get-Service DNS,NTDS,Netlogon,KDC,DFSR`

Alle fem tjenestene hadde status `Running`:

- DNS – DNS Server
- NTDS – Active Directory Domain Services
- Netlogon
- KDC – Kerberos Key Distribution Center
- DFSR – DFS Replication

Dette viste at de sentrale domenetjenestene hadde startet normalt.

**Resultat: Bestått.**

**Test 2 – Diagnostikk av domenekontroller**

Følgende kommando ble kjørt:

`dcdiag /test:Advertising /test:Services /test:SysVolCheck /test:NetLogons`

Alle de valgte testene ble bestått:

- Connectivity
- Advertising
- SysVolCheck
- NetLogons
- Services

Dette bekreftet at domenekontrolleren annonserte seg korrekt, og at de kontrollerte domenetjenestene fungerte.

**Resultat: Bestått.**

**Test 3 – DNS etter omstart**

Følgende kommando ble kjørt:

`Resolve-DnsName SERVER01.ad.lab`

Resultatet viste:

- IPv4: `192.168.0.10`
- IPv6: `fe80::22d5:7178:e4e1:9093`

Serverens domenenavn pekte fortsatt til riktig IPv4-adresse.

**Resultat: Bestått.**

**Test 4 – Klientens kontakt med domenekontroller**

På CLIENT01 ble følgende kommando kjørt:

`nltest /dsgetdc:ad.lab`

Resultatet viste at klienten fant:

- Domenekontroller: `SERVER01.ad.lab`
- Adresse: `192.168.0.10`
- Domene: `ad.lab`

Kommandoen ble avsluttet med `The command completed successfully`.

**Resultat: Bestått.**

**Test 5 – Kontroll av sikker kanal etter omstart**

På CLIENT01 ble følgende kommando kjørt:

`nltest /sc_verify:ad.lab`

Resultatet viste:

- Authentication Service: Kerberos
- Trusted DC Name: `SERVER01.ad.lab`
- Connection Status: `NERR_Success`
- Trust Verification Status: `NERR_Success`

Dette bekreftet at klientens sikre kanal mot domenet fungerte etter omstarten.

**Resultat: Bestått.**

**Test 6 – Tilgang til fildeling etter omstart**

Fra CLIENT01 ble nettverksressursen åpnet på nytt:

`\\SERVER01\Felles`

Domenebrukeren `AD\bob.billy` fikk tilgang til mappen.

Dette bekreftet at fildelingen fortsatt fungerte etter at serveren var startet på nytt.

**Resultat: Bestått.**

**Test 7 – Kontroll av SMB-rettigheter**

På SERVER01 ble følgende kommando kjørt:

`Get-SmbShareAccess -Name "Felles"`

Resultatet viste:

- `AD\Domain Admins` – Full
- `AD\DL_Felles_Les` – Read

SMB-rettighetene var dermed fortsatt konfigurert som planlagt.

**Resultat: Bestått.**

**Test 8 – Kontroll av Active Directory-domenet**

Følgende kommando ble kjørt:

`Get-ADDomain`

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

**Konklusjon**

Den kontrollerte omstarten ble gjennomført uten observerte problemer. Alle de undersøkte domenetjenestene startet normalt, diagnostikktestene ble bestått, klienten fant domenekontrolleren, og sikker kanal og fildeling fungerte etter omstarten.

Dette viste at servermiljøet var stabilt gjennom en kontrollert omstart, og at klienten kunne fortsette å bruke domenet og den delte ressursen etterpå.

### Sluttkontroll og akseptansetest

Etter omstart av SERVER01 gjennomførte jeg en avsluttende kontroll av domenet, sikkerhetsinnstillingene og filområdet.

Jeg kontrollerte at domenet fortsatt hadde riktig konfigurasjon, og at AD DS-, DNS- og øvrige nødvendige tjenester fungerte. Klienten fant SERVER01 som domenekontroller, og kontroll av den sikre domenekanalen ga `NERR_Success`.

Jeg kontrollerte medlemskapet i sikkerhetsgruppene. Bob Billy var medlem av `GG_Users`, som igjen var medlem av `DL_Felles_Les`. Kari Kontroll var ikke medlem av `GG_Users`. Dette samsvarte med de praktiske tilgangstestene: Bob fikk åpnet `\\SERVER01\Felles`, mens Kari ble nektet tilgang.

Jeg kontrollerte også at `GPO_TestUsers_Security` eksisterte og var koblet til `OU_TestUsers`. Tidligere tester på klienten hadde bekreftet at GPO-en ble anvendt på Kari, og at skjermsparerinnstillingene var registrert med de forventede verdiene.

Den effektive passordpolicyen for Kari ble kontrollert på nytt. `PSO_TestUsers_Security` var fortsatt tilordnet kontoen, med minimum 12 tegn, kompleksitetskrav aktivert, passordhistorikk på 24 og kontosperring etter fem mislykkede forsøk.

Til slutt kontrollerte jeg SMB-rettighetene på delingen `Felles`. `AD\Domain Admins` hadde full tilgang, mens `AD\DL_Felles_Les` hadde lesetilgang.

**Resultat:** De kontrollerte delene av løsningen fungerte som forventet etter omstart. Tidligere praktiske tester bekreftet at tilgangsstyringen og sikkerhetspolicyene virket etter hensikten. Løsningen ble dermed vurdert som bestått i akseptansetesten.
