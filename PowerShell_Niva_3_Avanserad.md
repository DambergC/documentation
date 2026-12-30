# PowerShell – nivå 3: Avancerad

**Svårighetsgrad:** 3/10
**Praktiskt mål:** Kunna skriva återanvändbara skript och funktioner, använda kontrollstrukturer och hantera fel.

Fortsätt i PowerShell 7 eller Windows PowerShell. Testa kod på en tillfällig datafil eller $env:TEMP innan du använder den mot produktionsmiljö.

## 1. Villkor

En enkel `if`-sats:

```powershell
$antal = (Get-Process).Count

if ($antal -gt 100) {
    'Många processer körs'
} elseif ($antal -gt 50) {
    'Normal belastning'
} else {
    'Få processer körs'
}
```

`switch` kan användas för flera värden:

```powershell
$status = 'start'

switch ($status) {
    'start'  { 'Startar' }
    'stop'   { 'Stoppar' }
    default  { 'Okänt läge' }
}
```

## 2. Slingor

Räkna med `for`:

```powershell
for ($i = 1; $i -le 5; $i++) {
    "Iteration $i"
}
```

Gå igenom en samling med `foreach`:

```powershell
$namn = 'Anna', 'Bertil', 'Carla'

foreach ($person in $namn) {
    "Hej $person"
}
```

Använd en `while`-slinga endast när ett tillstånd ska kontrolleras:

```powershell
$i = 1

while ($i -le 3) {
    "Värde: $i"
    $i++
}
```

Avbryt eller fortsätt en slinga med `break` respektive `continue`. Undvik oändliga slingor genom att alltid ha en tydlig ändring av villkoret.

## 3. Funktioner

En enkel funktion:

```powershell
function Get-MittDatum {
    Get-Date -Format 'yyyy-MM-dd'
}

Get-MittDatum
```

Parametrar och inmatningskontroll:

```powershell
function Get-Halsning {
    param(
        [Parameter(Mandatory)]
        [string]$Namn,

        [ValidateSet('sv', 'en')]
        [string]$Sprak = 'sv'
    )

    if ($Sprak -eq 'sv') {
        "Hej $Namn"
    } else {
        "Hello $Namn"
    }
}

Get-Halsning -Namn 'Alex'
Get-Halsning -Namn 'Alex' -Sprak en
```

God praxis är att:

- använda Verb-Noun-namn, till exempel `Get-OrderStatus`.
- deklarera parametrar i `param()`.
- använda godkända datatyper.
- returnera data, inte formaterad text.
- dokumentera funktionen med en kommentarbaserad hjälptext.

```powershell
function Get-Filstorlek {
    <#
    .SYNOPSIS
    Returnerar storleken på en fil i byte.
    #>
    param(
        [Parameter(Mandatory)]
        [string]$Path
    )

    if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) {
        throw "Filen hittades inte: $Path"
    }

    (Get-Item -LiteralPath $Path).Length
}
```

## 4. Scope och variabler

Variabler har normalt scope inom den funktion eller skriptmiljö där de skapas:

```powershell
$namn = 'Global'

function Test-Scope {
    $namn = 'Lokal'
    "Inuti: $namn"
}

Test-Scope
"Utanför: $namn"
```

Modifiera en yttre variabel endast när det är avsiktligt och dokumenterat. Returnera värdet och tilldela det i anropande scope i stället.

```powershell
$namn = 'Global'
$lokaltNamn = & {
    $namn = 'Från underintervall'
    $namn
}
$lokaltNamn
```

## 5. Felhantering

Olika fel:

- Ett icke terminerande fel låter kommandot fortsätta.
- Ett terminerande fel avbryter det aktuella blocket.
- Fältet `$Error` innehåller historik med felobjekt.

```powershell
Get-Item -Path "$env:TEMP\fil_som_saknas.txt" -ErrorAction SilentlyContinue
$Error[0].Exception.Message
```

Använd `try`, `catch` och `finally`:

```powershell
try {
    $fil = Get-Item -LiteralPath 'C:\fil_som_saknas.txt' -ErrorAction Stop
}
catch [System.Management.Automation.ItemNotFoundException] {
    'Filen hittades inte.'
}
catch {
    "Ett oväntat fel inträffade: $($_.Exception.Message)"
}
finally {
    'Kontrollen är klar.'
}
```

Styr felbeteendet med `-ErrorAction Stop` när ett kommando ska fånga ett fel som annars är icke terminerande:

```powershell
try {
    Get-Item -LiteralPath "$env:TEMP\fil_som_saknas.txt" -ErrorAction Stop
}
catch {
    "Hanterat fel: $($_.Exception.Message)"
}
```

## 6. Skriptparametrar

En skriptfil kan börja med en parametrablock:

```powershell
# Utforska.ps1
param(
    [string]$Namn = '*',
    [switch]$VisaAlla
)

$processer = Get-Process -Name $Namn -ErrorAction SilentlyContinue

if ($VisaAlla) {
    $processer
} else {
    $processer | Select-Object -First 10 Name, Id
}
```

Kör exempelvis:

```powershell
.\Utforska.ps1 -Namn pwsh -VisaAlla
```

Använd `#Requires` om skriptet kräver en särskild PowerShell-version eller behörighet:

```powershell
#Requires -Version 7.0
```

## 7. Moduler

Moduler organiserar återanvändbara funktioner.

```powershell
Get-Module -ListAvailable
Get-InstalledModule
Get-Help Get-Process
```

En modul ska endast importeras från betrodda källor. Lär dig om modulens innehåll och metadata innan installation.

```powershell
Import-Module PSReadLine
Get-Command -Module PSReadLine
```

## Praktisk övning

1. Skapa en funktion `Get-ProcessStatus` som tar ett namn som obligatorisk parameter.
2. Funktionen ska hämta processer med `Get-Process -Name $Namn -ErrorAction Stop`.
3. Hantera resultatet utan process, med en process och med flera processer.
4. Använd `try/catch` och returnera ett begripligt meddelande om processen saknas.
5. Skapa en skriptfil som accepterar parametern `-Namn` och `-VisaAlla`.
6. Lägg en kommentarbaserad hjälptext i funktionen.

**Kontroll:** Du är klar med nivån när du kan skriva parametriserade funktioner, använda villkor och slingor, hantera terminering och icke terminering, och separera felhantering från affärslogik.
