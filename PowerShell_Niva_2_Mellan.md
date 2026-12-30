# PowerShell – nivå 2: Mellannivå

**Svårighetsgrad:** 2/10
**Praktiskt mål:** Kunna hantera variabler, objekt, pipeline, filtrering och grundläggande formatering.

Guiden utgår från Windows och använder säkra läsövningar, till exempel processer, tjänster och aktuella mappar. Administratörsbehörighet behövs normalt inte.

## 1. Variabler och datatyper

En variabel börjar med `$` och kan lagra ett värde:

```powershell
$namn = 'Alex'
$antal = 5
$aktiv = $true

$namn
$antal
$aktiv
```

PowerShell väljer ofta en lämplig datatyp automatiskt. Ange en tydlig typ när det behövs:

```powershell
[int]$start = 1
[string]$text = '123'
[datetime]$datum = '2026-01-15'

$text.GetType().Name
$start.GetType().Name
$datum.ToString('yyyy-MM-dd')
```

Vanliga inbyggda variabler är `$HOME`, `$env:USERPROFILE`, `$PWD`, `$null`, `$true` och `$false`. Undvik att ändra automatiska eller skrivskyddade variabler.

### Jämförelser

PowerShell använder operatorer som börjar med `-`:

```powershell
5 -gt 3
'Alex' -eq 'alex'
'Alex' -ieq 'alex'
'PowerShell' -like '*Shell'
```

- `-eq` och `-ne`: lika med och inte lika med.
- `-gt`, `-ge`, `-lt` och `-le`: större än, större eller lika, mindre än, mindre eller lika.
- `-like` och `-match`: wildcard respektive reguljärt uttryck.
- Strängjämförelser är normalt inte skiftlägeskänsliga.

## 2. Objekt och egenskaper

Cmdletar returnerar objekt:

```powershell
$processer = Get-Process
$processer | Get-Member
$processer.Count
$processer[0]
```

Läs en egenskap direkt:

```powershell
Get-Process |
    Select-Object -First 5 -Property Name, Id, CPU
```

Vissa egenskaper beräknas eller saknas beroende på process, behörighet eller plattform.

```powershell
Get-Date | Select-Object Year, Month, Day, Hour, Minute
Get-Service |
    Select-Object -First 5 -Property Name, Status, StartType
```

## 3. Pipeline

En pipeline skickar objekt från ett kommando till nästa:

```powershell
Get-Process |
    Where-Object -Property CPU -GT -Value 1 |
    Sort-Object -Property CPU -Descending |
    Select-Object -First 10 -Property Name, Id, CPU
```

Ett modernare filter i scriptblock:

```powershell
Get-Process |
    Where-Object { $_.CPU -gt 1 } |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU
```

`$_` betyder det aktuella objektet i kommandot som behandlar objekten. Efter varje pipeline blir objektens egenskaper tillgängliga för nästa kommando.

### Vanliga pipeline-cmdletar

```powershell
Get-Process | Sort-Object -Property Name
Get-Process | Sort-Object -Property Name -Unique
Get-Process | Measure-Object
Get-Service | Group-Object -Property Status
Get-Process | Select-Object -First 5
Get-Process | Select-Object -Last 5
```

- `Where-Object` filtrerar.
- `Sort-Object` sorterar.
- `Select-Object` väljer egenskaper eller antal objekt.
- `Measure-Object` räknar och kan beräkna numeriska mått.
- `Group-Object` grupperar efter en egenskap.

## 4. Arrayer och hashtabeller

Skapa en array:

```powershell
$namn = @('Anna', 'Bertil', 'Carla')
$namn.Count
$namn[0]
$namn -contains 'Bertil'
$namn -join ', '
```

Skapa en hashtabell:

```powershell
$person = @{
    Namn = 'Alex'
    Stad = 'Göteborg'
    Aktiv = $true
}

$person['Namn']
$person.Stad
$person.Keys
```

Använd hashtabeller för nyckel-värde-data och för parametrar som gör kommandon lättlästa:

```powershell
$parametrar = @{
    Path = $HOME
    Filter = '*'
    Recurse = $false
}

Get-ChildItem @parametrar |
    Select-Object -First 10 Name, Length
```

## 5. Skriva ut och exportera resultat

För normal inmatning och utmatning i pipeline:

```powershell
Get-Process |
    Select-Object -First 10 Name, Id, CPU |
    Format-Table -AutoSize
```

Använd `Out-File` bara när ett läsbart utförande ska sparas. Använd objektsbaserade exportformat för data:

```powershell
$resultat = Get-Process |
    Select-Object -First 10 Name, Id, CPU

$resultat | Export-Csv -Path "$env:TEMP\processer.csv" -NoTypeInformation -Encoding utf8
$resultat | ConvertTo-Json
```

`Format-*` ska normalt användas sist för presentation, inte mitt i en pipeline som ska bearbetas vidare.

## 6. Grundläggande filhantering

Följande exempel skapar tillfälliga filer under systemets temporära katalog. Kontrollera innehållet innan du tar bort något.

```powershell
$testmapp = Join-Path $env:TEMP 'powershell-niva-2'
New-Item -ItemType Directory -Path $testmapp -Force

'Hej' | Set-Content -Path (Join-Path $testmapp 'hej.txt') -Encoding utf8
Get-Content -Path (Join-Path $testmapp 'hej.txt')

Remove-Item -Path $testmapp -Recurse -Force
```

Använd `-WhatIf` först på kommandon som kan ändra eller ta bort data om cmdleten stöder det:

```powershell
Remove-Item -Path 'C:\exempel' -Recurse -WhatIf
```

## Praktisk övning

1. Spara fem processer i en variabel och visa egenskapen `Count`.
2. Filtrera processer så att endast processer med ett `CPU`-värde större än 1 visas.
3. Sortera resultatet och visa de tio största med `Name`, `Id` och `CPU`.
4. Gruppera tjänster efter status och visa resultatet.
5. Skapa en hashtabell med dina nycklar `Namn` och `Stad`.
6. Exportera tio processer till en CSV-fil i `$env:TEMP`.
7. Visa den genererade CSV-filen med `Get-Content` eller importera den med `Import-Csv`.

**Kontroll:** Du är klar med nivån när du kan kombinera `Where-Object`, `Sort-Object`, `Select-Object` och `Measure-Object`, läsa egenskaper från objekt och välja mellan utskrift, CSV och JSON.
