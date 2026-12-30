# PowerShell – nivå 7: Fjärrhantering och enterprise

**Svårighetsgrad:** 7/10  
**Praktiskt mål:** Kunna automatisera administration över många servrar och integrera PowerShell med Configuration Manager, SQL och API:er.

Fjärr- och enterprise-automation kräver auktorisering, nätverkskontroller och godkänd ändringsprocess. Börja med läsoperationer och testmiljö. Skydda inloggningsuppgifter och begränsa mål.

## 26. PowerShell Remoting

PowerShell Remoting använder oftast WinRM på Windows. `Enable-PSRemoting` konfigurerar mottagande remoting och ska endast köras enligt organisationens härdnings- och nätverkspolicy.

```powershell
Test-WSMan -ComputerName 'server01.example.com'
$session = New-PSSession -ComputerName 'server01.example.com'
Invoke-Command -Session $session -ScriptBlock { Get-Service -Name Spooler }
Enter-PSSession -Session $session
Exit-PSSession
Remove-PSSession -Session $session
```

`Enter-PSSession` ger interaktiv session; `Invoke-Command` kör fjärrkommandon. `New-PSSession` skapar en persistent session som kan återanvändas. Avsluta sessioner och hantera timeout/fel.

Kerberos är normalt förstahandsval i domänmiljö med fungerande DNS, SPN och förtroende. NTLM förekommer när Kerberos inte är möjligt, men har andra delegeringsbegränsningar. Undvik att använda `TrustedHosts` som generell lösning; i arbetsgruppsmiljö använd godkänd TLS-konfiguration och verifiera serveridentiteten.

Double-hop uppstår när fjärrsessionen behöver använda klientidentiteten mot en andra server. Föredra arketektur utan att vidarebefordra hemligheter: tjänsteidentitet, JEA eller godkänd delegeringsmodell. CredSSP delegerar autentiseringsuppgifter till fjärrvärden och ökar konsekvensen av kompromettering; använd endast vid uttryckligt behov och begränsade mål.

Remoting över SSH använder SSH-transport och kräver SSH-server/klient samt korrekt PowerShell subsystem-konfiguration. Session configuration (endpoint) styr tillgängliga kommandon och resurser. JEA (Just Enough Administration) begränsar administratören till uttryckligt definierade cmdlets/funktioner; utforma och testa roll capabilities samt loggning.

## 27. WMI och CIM

WMI (Windows Management Instrumentation) är Windows hanteringsgränssnitt. CIM (Common Information Model) är en standardiserad modell och protokollfamilj; PowerShells CIM-cmdlets är det moderna gränssnittet för hanteringsdata.

```powershell
Get-CimInstance -ClassName Win32_OperatingSystem
$cim = New-CimSession -ComputerName 'server01.example.com'
Get-CimInstance -CimSession $cim -ClassName Win32_Service
Remove-CimSession $cim
```

Namespaces organiserar klasser, exempelvis `root\cimv2`; `Get-CimClass` visar klasschema och properties. WQL är WMI-frågesyntax, till exempel:

```sql
SELECT Name, State FROM Win32_Service WHERE State = 'Running'
```

Fjärr-CIM kan använda WS-Man eller DCOM beroende på session options. WS-Man passar ofta befintlig remoting-policy; DCOM kräver RPC-/brandväggsregler. Behörigheter styrs av namespace security och transporten. WMI event subscriptions kan vara legitima övervakningsfunktioner men permanenta subscriptions är säkerhetskänsliga; inventera, granska ägare och hantera endast med godkännande.

## 28. Configuration Manager / SCCM

Configuration Manager (tidigare SCCM) har en separat ConfigurationManager-modul, site-server och SMS Provider. Cmdlets och parametrar varierar med produktversion och site-konfiguration.

```powershell
Import-Module ConfigurationManager
Get-PSDrive -PSProvider CMSite
Set-Location 'ABC:'
Get-CMDevice
Get-CMCollection
Get-CMApplication
Get-CMDeployment
Get-CMDistributionPoint
```

Arbeta i rätt CMSite-drive och verifiera aktuell site. Collections kan vara direkta eller query-baserade; kontrollera frågan och uppdateringsfrekvens och prova först med testcollection.

Applications, deployments, compliance baselines och client actions kan påverka många enheter. Börja med rapportering och pilotcollection, granska tillgänglighet/deadlines och följ ändringsprocessen. Inventory och compliance-data kan innehålla känslig information. Configuration Manager WMI och SMS Provider är underliggande administrativa gränssnitt; använd stödda cmdlets/dokumenterade API:er när de räcker. Automatiserad rapportering ska ha hanterad åtkomst och logga körningsstatus utan hemligheter.

## 29. SQL och databaser

`Invoke-Sqlcmd` (SqlServer-modulen) kan köra administrativa frågor. Föredra Windows-autentisering där det passar; lägg inte lösenord i skript eller anslutningssträngar.

```powershell
Import-Module SqlServer
Invoke-Sqlcmd -ServerInstance 'sql01.example.com' -Database 'Inventory' `
    -Query 'SELECT TOP (10) Name FROM dbo.Devices'
```

När frågan innehåller dynamiska värden, använd parametriserade kommandon via .NET `Microsoft.Data.SqlClient`/`SqlClient`. Parameterisering gör att värden behandlas som data i stället för SQL-kod. Undvik stränginterpolering. `DataTable` passar en tabell i minnet; `DataSet` kan samla tabeller/relationer, men båda kan förbruka mycket minne.

Transaktioner gör relaterade ändringar atomära när databasen/driver stöder det. Commit först efter lyckad kontroll; rollback vid fel. Fånga specifika databasfel, logga nödvändig kontext och avslöja inte anslutningshemligheter. Hantera timeout, anslutningslivscykel och retries endast för säkra/idempotenta operationer.

## 30. REST API

HTTP-metoder: GET läser, POST skapar/utför, PUT ersätter, PATCH deluppdaterar och DELETE tar bort. `Invoke-RestMethod` tolkar ofta JSON/XML-svar; `Invoke-WebRequest` ger tillgång till HTTP-svar och headers.

```powershell
$uri = 'https://api.example.com/v1/devices'
$headers = @{ Accept = 'application/json' }
$response = Invoke-RestMethod -Uri $uri -Method Get -Headers $headers -TimeoutSec 30
$response
```

POST/PUT/PATCH ska ange korrekt content type och JSON-kropp från validerat objekt med `ConvertTo-Json`. Bearer tokens hämtas från secret store eller säker identitetsmekanism, aldrig hårdkodas. OAuth 2.0 är en auktoriseringsram; välj flöde efter klienttyp och skydda refresh tokens.

API:er kan sidindela (`nextLink`, cursor, offset) och begränsa anropsfrekvensen. Följ `Retry-After`, sätt timeouts, begränsa antal försök och använd exponential backoff med jitter för temporära fel. 4xx är oftast klient-/behörighetsproblem och 5xx kan vara temporära. Logga aldrig tokens eller onödiga personuppgifter.

## Praktisk övning

Bygg en rapportklient som frågar en godkänd test-API, hanterar paginering och rate limits, och exporterar resultat. Kör ett läskommando mot en testserver via en persistent session. Dokumentera transport, autentisering, behörigheter, timeout och vad som händer vid partiellt fel.