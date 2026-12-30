# PowerShell – nivå 4: Expert

**Svårighetsgrad:** 4/10
**Praktiskt mål:** Kunna bygga avancerade funktioner, moduler, automatiserade tester och fjärrstyrda lösningar med säker inmatningskontroll.

Nivån förutsätter att du kan pipeline, objekt, funktioner och felhantering från nivå 2 och 3. Körning mot produktionssystem ska alltid föregås av godkänd ändringsprocess och lämpliga behörigheter.

## 1. Avancerade funktioner

En avancerad funktion har stöd för parametrar, `SupportsShouldProcess`, validering och standardparametrar från cmdletar:

```powershell
function Remove-Testfil {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)]
        [ValidateScript({ Test-Path -LiteralPath $_ -PathType Leaf })]
        [string]$Path
    )

    if ($PSCmdlet.ShouldProcess($Path, 'Ta bort testfil')) {
        Remove-Item -LiteralPath $Path -Force
    }
}
```

Använd `-WhatIf` för att förhandsgranska:

```powershell
Remove-Testfil -Path "$env:TEMP\exempel.txt" -WhatIf
```

`[CmdletBinding()]` gör funktionen mer lik en riktig cmdlet. `SupportsShouldProcess` är lämpligt för kod som kan ändra eller ta bort något.

## 2. Pipeline och parameterbindning

Skapa ett kommando som accepterar input från pipeline:

```powershell
function Get-ObjektInfo {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory, ValueFromPipeline)]
        [object]$InputObject
    )

    process {
        [pscustomobject]@{
            Typ = $InputObject.GetType().FullName
            String = $InputObject.ToString()
        }
    }
}

Get-Process |
    Select-Object -First 5 |
    Get-ObjektInfo
```

En funktion med `begin`, `process` och `end` kan bearbeta pipelineobjekt effektivt:

```powershell
function Measure-ObjektStorlek {
    [CmdletBinding()]
    param(
        [Parameter(ValueFromPipeline)]
        [System.IO.FileInfo]$File
    )

    begin { $total = 0 }
    process {
        if ($null -ne $File) {
            $total += $File.Length
        }
    }
    end { [pscustomobject]@{ TotalBytes = $total } }
}

Get-ChildItem -Path $HOME -File |
    Measure-ObjektStorlek
```

## 3. Egna objekt

Använd `[pscustomobject]` för tydlig, strukturerad utdata:

```powershell
Get-Process |
    Select-Object -First 5 Name, Id, CPU |
    ForEach-Object {
        [pscustomobject]@{
            Namn = $_.Name
            ProcessId = $_.Id
            CpuSekunder = $_.CPU
        }
    }
```

En klass kan användas när data och beteende hör ihop:

```powershell
class ServerStatus {
    [string]$Namn
    [string]$Status

    ServerStatus([string]$Namn, [string]$Status) {
        $this.Namn = $Namn
        $this.Status = $Status
    }

    [string] Sammanfattning() {
        return "$($this.Namn): $($this.Status)"
    }
}

$status = [ServerStatus]::new('DC01', 'Online')
$status.Sammanfattning()
```

## 4. Bygga och testdriva moduler

En modul består vanligtvis av:

- `.psm1` för implementering.
- `.psd1` för manifest och metadata.
- `Tests/*.Tests.ps1` för Pester-test.
- `README.md` för användning.

Exempel på en enkel export:

```powershell
# MinModul.psm1
function Get-LokalTid {
    [CmdletBinding()]
    param(
        [ValidateRange(1, 86400)]
        [int]$Sekunder = 0
    )

    (Get-Date).AddSeconds($Sekunder).ToString('yyyy-MM-dd HH:mm:ss')
}

Export-ModuleMember -Function Get-LokalTid
```

Grundläggande Pester-test:

```powershell
Describe 'Get-LokalTid' {
    BeforeAll {
        Import-Module "$PSScriptRoot\..\MinModul.psm1" -Force
    }

    It 'returnerar ett datum och en tid i format' {
        Get-LokalTid | Should -Match '^\d{4}-\d{2}-\d{2} '
    }

    It 'avvisar ogiltiga intervall' {
        { Get-LokalTid -Sekunder 0 } | Should -Throw
    }
}
```

Pester-versioner har olika syntax och förutsättningar. Kontrollera installation och dokumentation innan testfilen används i en ny miljö.

## 5. PowerShell Remoting

Kontrollera att remoting är tillåten och under godkänd administrativ kontroll:

```powershell
Test-WSMan -ComputerName 'server01'
Get-WSManCredSSP
```

Öppna en fjärrsession:

```powershell
$session = New-PSSession -ComputerName 'server01'
Invoke-Command -Session $session -ScriptBlock {
    Get-Date
    $env:COMPUTERNAME
}
Remove-PSSession -Session $session
```

Använd inte redigerade eller osäkra autentiseringsuppgifter i skript. Använd `Get-Credential` interaktivt eller ett godkänt hemlighetshanteringssystem.

För SSH-baserad remoting krävs konfiguration på både server och klient:

```powershell
Enter-PSSession -HostName 'server01'
```

Fjärrkommandoexempel ska endast köras i miljöer där fjärradministration är tillåten. Lägg inte IP-adresser, användarnamn eller hemligheter i versionsstyrda skript.

## 6. Säkerhet och sekretess

- Ange aldrig lösenord eller tokens direkt i skript.
- Använd `SecureString`, certifikat eller godkänd hemlighetshantering.
- Undvik att aktivera `Invoke-Expression` för dynamisk data.
- Använd `-LiteralPath` när sökvägar kommer från användarinput.
- Lägg inte indata direkt i kommandon som skickas till en extern process.
- Granska pipelineobjekt, export och loggning för känsliga uppgifter.
- Tillämpa minst privilegium och en tydlig godkännandeprocess.

En säkert hanterad fil kanske:

```powershell
$hemligheter = @{
    Filnamn = 'rapport.csv'
    Loggniva = 'Info'
}

$hemligheter | ConvertTo-Json
```

Men detta innehåller inga faktiska hemligheter; använd en särskild hemlighetshanterare för autentiseringsuppgifter.

## 7. Fel, loggning och diagnostik

```powershell
$ErrorActionPreference = 'Stop'
Set-StrictMode -Version Latest

try {
    Get-Item -LiteralPath "$env:TEMP\finns-inte.txt"
}
catch {
    Write-Error "Kunde inte läsa filen: $($_.Exception.Message)"
}
```

Använd loggningscmdletar sparsmakat:

```powershell
Write-Verbose 'Kontrollerar objekt'
Write-Warning 'Processnamnet kunde vara utan data'
Write-Information 'Kontrollen slutförd'
```

Kör med diagnostik:

```powershell
$PSVersionTable
Get-Command Get-Process
Get-Help Get-Process -Full
```

## Praktisk övning

1. Skapa en avancerad funktion som tar en filväg och stöder `SupportsShouldProcess`.
2. Lägg till parametervalidation och kör först med `-WhatIf`.
3. Läs flera filer via pipeline och returnera ett `[pscustomobject]` per fil.
4. Skapa en minimal modul och exportera en publik funktion.
5. Lägg till Pester-test för giltigt värde och ogiltigt värde.
6. Dokumentera vilka externa system eller behörigheter som krävs.
7. Föreslå en loggpunkt för lyckad, varnad och avbruten körning.

**Kontroll:** Du är klar med nivån när du kan bygga återanvändbara funktioner och moduler, stödja pipeline och `WhatIf`, skriva test och genomföra fjärradministration efter organisationens regler.
