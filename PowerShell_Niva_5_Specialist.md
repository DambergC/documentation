# PowerShell – nivå 5: Specialist

**Praktiskt mål:** Kunna utforma, säkra, paketera och driftsätta robust PowerShell-automation i företagsmiljö.

Den här nivån förutsätter kunskaper från nivå 1–4 och förståelse för organisationens ändrings-, säkerhets- och driftprocesser. Automationen ska vara reproducerbar och prövbar innan den används i produktion.

## 1. Arkitektur för automatisering

Dela automationen i tydliga lager:

```text
Entrypoint
  -> Orkestrering
    -> Affärslogik
      -> Plattform/API
        -> Utdata och loggning
```

- Entrypoint: `.ps1`, schema, CI-jobb eller tjänst.
- Orkestrering: sekvens och felhantering.
- Affärslogik: återanvändbara moduler och funktioner.
- Plattform/API: nätverk, lokala system, molntjänster eller databaser.
- Utdata och loggning: strukturerade objekt och konsekvent spårbarhet.

Undvik att lägga all logik i ett stort skript och undvik beroenden av globalt tillstånd.

## 2. Konfiguration och miljöer

Skilj kod, konfiguration och hemligheter:

```powershell
$miljo = $env:AUTOMATION_ENVIRONMENT
if ($miljo -notin 'Dev', 'Test', 'Prod') {
    throw "Ogiltig miljö: $miljo"
}

[pscustomobject]@{
    Miljo = $miljo
    Hostname = $env:COMPUTERNAME
}
```

Lägg inte produktionsvärden i källkoden. Använd deklarativa konfigurationsfiler för icke-hemliga inställningar och hemligheter från godkänd hantering.

Exempel på tydlig datafil:

```json
{
  "name": "Rapportering",
  "retryCount": 3,
  "timeoutSeconds": 30
}
```

Läs och validera konfigurationen vid start:

```powershell
$config = Get-Content -LiteralPath '.\config.json' -Raw |
    ConvertFrom-Json

if ($config.retryCount -lt 1) {
    throw 'retryCount måste vara minst 1'
}
```

## 3. Timeout, retry och återhämtning

En styrbar retry-funktion:

```powershell
function Invoke-WithRetry {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [scriptblock]$Operation,

        [ValidateRange(1, 10)]
        [int]$Attempts = 3,

        [ValidateRange(0, 3600)]
        [int]$DelaySeconds = 5
    )

    for ($attempt = 1; $attempt -le $Attempts; $attempt++) {
        try {
            return & $Operation
        }
        catch {
            if ($attempt -eq $Attempts) {
                throw
            }

            Write-Warning "Försök $attempt misslyckades. Nytt försök om $DelaySeconds sekunder."
            Start-Sleep -Seconds $DelaySeconds
        }
    }
}
```

Principer:

- Retry bara tillfälliga fel.
- Öka fördröjningen vid upprepade försök.
- Sätt begränsningar och timeout.
- Använd idempotens där det är möjligt.
- Logga slutligt misslyckande med korrelations-ID.
- Stoppa automatiskt vid fel som inte går att säkert återupprepa.

## 4. Parallelitet

PowerShell 7 använder `ForEach-Object -Parallel`:

```powershell
1..5 | ForEach-Object -ThrottleLimit 3 -Parallel {
    [pscustomobject]@{
        Nummer = $_
        Värde = $_ * 10
        ProcessId = $PID
    }
}
```

Undvik delade processvariabler och resurskonkurrens. Begränsa parallellism utifrån målservrar, API-gränser och lokala resurser.

För stora eller tidskritiska arbeten kan en jobbkö eller en orkestreringsplattform vara säkrare än osammanhängande bakgrundsprocesser.

## 5. API:er och systemintegration

Läs webb- och API-svar som objekt:

```powershell
$resultat = Invoke-RestMethod -Uri 'https://example.invalid/api/status' -Method Get
$resultat
```

I riktiga integrationer ska du:

- använda certifikat, tokens eller baserad hemlighetshantering.
- verifiera HTTPS-certifikat och godkänd domän.
- sätta timeout.
- tolka statuskod och felkropp.
- begränsa inmatning.
- undvika att logga svar med personlig eller känslig data.
- respektera API-version och rate limits.

Installera aldrig ett paket utan att verifiera källa, licens och organisationens beroendepolicy.

## 6. Modulpaket och leverans

Strukturera ett återanvändbart projekt:

```text
src/
  MinModul/
    MinModul.psd1
    MinModul.psm1
tests/
  MinModul.Tests.ps1
build/
config/
README.md
```

En manifestfil beskriver modulens metadata:

```powershell
New-ModuleManifest `
    -Path './src/MinModul/MinModul.psd1' `
    -RootModule 'MinModul.psm1' `
    -ModuleVersion '1.0.0' `
    -Author 'Organisationens PowerShell-team'
```

Använd ett versionssystem som:

- kopplar ändringar till ett versions-ID.
- producerar samma paket i CI som i en release.
- hanterar versionsnummer efter semantisk versionering.
- låser eller verifierar beroenden.
- signerar skript eller moduler om organisationen kräver det.

## 7. Kodkvalitet och test

Använd flera testlager:

- enhetstest: en funktion i isolering.
- integrationstest: verklig eller verifierad mockad komponent.
- kontraktstest: API-svar och modulgränssnitt.
- driftest: tidsbegränsat körningstest i godkänd miljö.
- negativtest: ogiltiga parametrar och förväntade fel.

Exempel på Pester-struktur:

```powershell
Describe 'Invoke-WithRetry' {
    It 'returnerar resultat efter lyckat anrop' {
        $resultat = Invoke-WithRetry -Attempts 2 -Operation { 42 }
        $resultat | Should -Be 42
    }

    It 'kastar efter att alla försök är slut' {
        {
            Invoke-WithRetry -Attempts 2 -DelaySeconds 0 -Operation {
                throw 'Tillfälligt fel'
            }
        } | Should -Throw
    }
}
```

Statiska kontroller kan upptäcka säkra kodavvikelser, osäker kommandokörning och felaktig inputhantering. Lämpliga verktyg och regler bör vara definierade av organisationen.

## 8. Säker drift

Följ principer för:

- Minst privilegium.
- Separata utvecklings-, test- och produktionskonton.
- Godkänd ändring och separerade godkännanden.
- Viktigt data som inte skrivs i standardloggar.
- Automatisk men kontrollerad återhämtning.
- Spårbarhet med körnings-ID, användare, miljö och starttid.
- Hållning till säkerhets-, retention- och backupregler.

Exempel på spårningsobjekt:

```powershell
[pscustomobject]@{
    RunId = [guid]::NewGuid().Guid
    StartTid = [datetime]::UtcNow
    Miljo = $miljo
    Operation = 'Rapportgenerering'
}
```

Tiden bör normalt loggas i UTC. Konvertera till lokal tid endast i gränssnittet.

## 9. CI/CD för PowerShell

Ett rimligt CI-flöde:

1. Hämta koden.
2. Installera låsta eller godkända verktyg.
3. Kontrollera syntax.
4. Kör Pester-test.
5. Kör säkerhets- och policykontroller.
6. Bygg ett versionsmärkt paket.
7. Kör driftest i en godkänd miljö.
8. Publicera endast efter godkännande.
9. Distribuera med återställningsmöjlighet.

Exempel på lokala grundkontroller:

```powershell
$fel = @(
    Get-ChildItem -Path './src' -Recurse -Include '*.ps1', '*.psm1' |
        ForEach-Object {
            $tokens = $null
            $errors = $null
            [void][System.Management.Automation.Language.Parser]::ParseFile(
                $_.FullName,
                [ref]$tokens,
                [ref]$errors
            )
            $errors
        }
)

if ($fel.Count -gt 0) {
    $fel | Format-Table
    throw 'PowerShell-syntaxfel hittades'
}
```

## Praktiskt examensscenario

Skapa en automatisering som ska:

1. Läsa miljö och konfiguration från godkända källor.
2. Validera alla obligatoriska parametrar före körning.
3. Importera en återanvändbar modul.
4. Hämta data från ett system utan att logga hemligheter.
5. Hantera tillfälliga fel med begränsad retry.
6. Returnera strukturerad status per objekt.
7. Logga körnings-ID, UTC-tid, miljö och slutstatus.
8. Stödja `WhatIf` för ändrande åtgärder.
9. Ha enhetstest, integrationstest och ett distinkt driftest.
10. Kunna stoppas, återupptas eller rullas tillbaka enligt en dokumenterad procedur.

**Kontroll:** Du är klar med nivån när du kan motivera arkitekturval, implementera säker och återupprepbar automation, leverera testbara moduler och beskriva drift-, övervaknings- och återställningsprocesser för företagsmiljö.
