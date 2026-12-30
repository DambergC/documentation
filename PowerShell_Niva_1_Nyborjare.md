# PowerShell – nivå 1: Absolut nybörjare

**Svårighetsgrad:** 1/10  
**Praktiskt mål:** Kunna navigera i PowerShell, hitta kommandon och förstå hur de används.

Guiden utgår från Windows. Exemplen använder kommandon som läser information eller ändrar den aktuella platsen; de ändrar inte filer eller systeminställningar. Skriv kommandona utan eventuell prompt, till exempel `PS C:\Users\Anna>`, och tryck på Enter efter varje kommando.

## 1. Introduktion

### Vad är PowerShell?

PowerShell är både ett kommandoskal och ett skriptspråk. Du kan skriva kommandon direkt i ett fönster eller spara dem i en skriptfil för att köra dem igen. Det används bland annat för administration och automatisering.

En viktig skillnad mot många traditionella skal är att PowerShell ofta arbetar med **objekt**: strukturerad information med egenskaper och metoder, inte bara text. Ett processobjekt kan till exempel ha egenskaperna `Name` och `Id`.

### PowerShell och CMD

CMD (`cmd.exe`) är Windows klassiska kommandotolk och använder bland annat kommandon som `dir` och batchfiler med ändelsen `.bat` eller `.cmd`. PowerShell har ett annat språk, använder bland annat cmdletar och `.ps1`-skript och kan skicka objekt mellan kommandon. Vissa gamla kommandon och namn fungerar i båda miljöerna, men syntaxen är inte alltid densamma.

### Windows PowerShell 5.1 och PowerShell 7

| | Windows PowerShell 5.1 | PowerShell 7 |
|---|---|---|
| Program | `powershell.exe` | `pwsh.exe` |
| Plattform | Windows | Windows, macOS och Linux |
| Status | Äldre version som ingår i Windows | Nyare version som installeras separat |

Versionerna kan vara installerade samtidigt. Vissa äldre Windows-moduler fungerar bara i 5.1 eller har begränsad kompatibilitet med 7. Alla kommandon och systemuppgifter finns inte på alla plattformar. Kontrollera vilken version du använder:

```powershell
$PSVersionTable.PSVersion
```

### Verktyg och gränssnitt

- **PowerShell Console:** ett textfönster där du skriver och kör kommandon. Öppna Start och sök efter **Windows PowerShell** eller **PowerShell 7**. Du kan också använda en PowerShell-flik i Windows Terminal.
- **PowerShell ISE:** en äldre Windows-miljö med både skriptredigerare och konsol. Sök efter **Windows PowerShell ISE** i Start. Den använder Windows PowerShell 5.1 och stöder inte PowerShell 7.
- **Visual Studio Code:** en separat kodredigerare där du kan skapa och redigera `.ps1`-filer och öppna en integrerad terminal. Installera [Visual Studio Code](https://code.visualstudio.com/) och PowerShell 7 separat om de saknas.
- **PowerShell-tillägget för VS Code:** öppna **Extensions/Tillägg** i VS Code, sök efter **PowerShell** från Microsoft och installera det. Tillägget ger bland annat syntaxfärgning, hjälp och felsökning. Kontrollera vilken PowerShell-version terminalen använder med `$PSVersionTable.PSVersion`.

### Köra som administratör

Öppna Start, sök efter **Windows PowerShell** eller **PowerShell 7**, högerklicka och välj **Kör som administratör**. Godkänn Windows kontrollfråga om du har behörighet. Fönstret brukar visa *Administratör* i titeln.

Använd bara administratörsläge när en uppgift kräver det. Övningarna i den här guiden behöver normalt inte administratörsbehörighet.

### Köra ett `.ps1`-skript

Ett skript är en textfil med en eller flera PowerShell-instruktioner. Skapa till exempel `Hej.ps1` i Dokument med följande innehåll:

```powershell
# Mitt första skript
Write-Output 'Hej från PowerShell!'
Get-Date
```

Öppna PowerShell och kör:

```powershell
Set-Location -Path "$HOME\Documents"
.\Hej.ps1
```

Anpassa sökvägen om filen ligger någon annanstans. `.` betyder här den aktuella mappen och `\` skiljer den från filnamnet. PowerShell kör normalt inte en fil i den aktuella mappen genom att du bara skriver filnamnet; ange därför ` .\ ` utan mellanslag före namnet, som i exemplet. Du kan också ange filens fullständiga sökväg. Sökvägen till Dokument kan vara annorlunda, exempelvis om mappen har flyttats till OneDrive; använd då den faktiska platsen.

Kör bara skript från källor du litar på och läs innehållet först. Om körningen blockeras, läs felmeddelandet och avsnittet om execution policy nedan. Du behöver inte vara administratör för att köra ett vanligt skript.

### Execution Policy och dess begränsningar

Execution Policy styr under vilka villkor PowerShell laddar konfigurationsfiler och kör skript. Kontrollera policyerna och deras omfattning med:

```powershell
Get-ExecutionPolicy -List
```

Exempel på policyer är `Restricted`, som på Windows hindrar skript från att köras, `AllSigned`, som kräver betrodda signaturer, och `RemoteSigned`, som bland annat ställer signaturkrav på skript markerade som hämtade från internet. Vilken policy som gäller beror på omfattningarnas prioritet; grupprinciper kan ha företräde. Standardvärdet kan skilja sig mellan system och versioner.

Execution Policy är **inte en säkerhetsgräns** och ersätter inte behörigheter, skydd mot skadlig kod eller granskning av skript. Ändra inte policyn eller kringgå organisationens regler bara för att ett skript ska köras. Kontakta administratören om policyn hindrar en legitim uppgift. På andra plattformar än Windows fungerar policyn inte som ett skydd för skriptkörning.

## 2. Grundläggande kommandon

Skriv ett exempel i taget och titta på resultatet. Använd piltangenterna upp och ned för att återanvända tidigare kommandon och Tab för att prova komplettering av namn och sökvägar.

### Hitta och förstå kommandon

```powershell
Get-Command -Name Get-Process
Get-Command -Verb Get
```

`Get-Command` hittar tillgängliga kommandon. Det första exemplet letar efter ett bestämt namn; det andra visar kommandon med verbet `Get`.

```powershell
Get-Help Get-Process
Get-Help Get-Process -Examples
Get-Help Get-Process -Full
```

`Get-Help` beskriver ett kommando. Börja med `-Examples` för exempel och använd `-Full` för mer detaljer. Om hjälpen är begränsad kan den behöva uppdateras av en administratör enligt organisationens rutiner. Du kan även läsa Microsofts [PowerShell-dokumentation](https://learn.microsoft.com/powershell/).

```powershell
Get-Process | Get-Member
```

`Get-Member` visar egenskaper och metoder på de objekt det får. Tecknet `|` kallas en **pipeline** och skickar resultatet från kommandot till vänster vidare till kommandot till höger. Leta till exempel efter egenskapen `Name` i resultatet.

### Undersök datorn

```powershell
Get-Process
Get-Service
Get-Date
Get-ComputerInfo
```

- `Get-Process` visar processer som körs.
- `Get-Service` visar tjänster och deras status.
- `Get-Date` visar aktuellt datum och aktuell tid.
- `Get-ComputerInfo` visar omfattande information om en Windows-dator. Det kan ta en stund och kommandot finns inte på alla plattformar eller installationer.

Resultatet påverkas av datorn, installerade moduler och dina behörigheter. Det är normalt att resultatet inte ser exakt likadant ut som någon annans.

### Navigera bland filer och mappar

```powershell
Get-Location
Get-ChildItem
Set-Location -Path $HOME
Get-Location
Get-ChildItem -Path $HOME
Clear-Host
```

- `Get-Location` visar den aktuella platsen.
- `Get-ChildItem` listar innehållet på en plats. Utan `-Path` används normalt den aktuella platsen.
- `Set-Location` byter aktuell plats. `$HOME` är en inbyggd variabel som pekar på din användares hemkatalog. Variabler börjar med `$`.
- `Clear-Host` rensar visningen i terminalen. Det tar inte bort filer och raderar inte nödvändigtvis kommandohistoriken.

För att gå till en mapp med mellanslag i namnet, ange sökvägen inom citationstecken:

```powershell
Set-Location -Path 'C:\Program Files'
Set-Location -Path ..
```

`..` betyder den överordnade mappen. `Set-Location` flyttar dig mellan platser, inte filer på disken.

## 3. Grundläggande syntax

### Cmdlet och Verb-Noun

En **cmdlet** är ett PowerShell-kommando med en väldefinierad uppgift. Namnet följer ofta mönstret **Verb-Noun**: verbet beskriver åtgärden och substantivet vad den gäller. I `Get-Process` betyder `Get` att information hämtas och `Process` vad som hämtas. Andra exempel är `Get-Date` och `Set-Location`. Alla kommandon du kan köra i PowerShell är inte cmdletar.

### Parametrar

Parametrar styr hur ett kommando arbetar. De skrivs vanligen med ett bindestreck före namnet:

```powershell
Get-Process -Name notepad
```

Här är `-Name` parametern och `notepad` dess värde. Starta Anteckningar först om du vill att exemplet ska hitta en process. Ett fel om processen inte hittas behöver inte betyda att kommandot är fel.

- **Obligatorisk parameter:** ett värde som krävs för en viss användning av kommandot. Om det saknas kan PowerShell fråga efter det eller visa ett fel. Vilka parametrar som krävs kan bero på kommandots parameterset. Se `Get-Help <kommando> -Full`.
- **Positionsparameter:** ett värde som kan anges utan parameterns namn, om kommandot stöder den positionen. `Get-Process notepad` motsvarar här `Get-Process -Name notepad`. Namngivna parametrar är ofta tydligare för nybörjare.
- **Switch-parameter:** en flagga som normalt anges utan separat värde. Exempel: `Get-ChildItem -Force` visar även dolda objekt som användaren får se. Den ger inte extra behörighet.

### Alias

Ett alias är ett alternativt namn på ett kommando. I Windows PowerShell är exempelvis `dir` ett alias för `Get-ChildItem` och `cd` ett alias för `Set-Location`. Kontrollera ett alias med:

```powershell
Get-Alias -Name dir
```

Använd helst fullständiga kommandonamn i skript och dokumentation så blir de lättare att läsa. Alias och deras betydelse kan variera mellan miljöer; `dir` i PowerShell är inte samma kommando som `dir` i CMD.

### Kommentarer och radbrytningar

Ett `#` inleder en kommentar utanför en sträng. Kommentaren körs inte:

```powershell
# Visa datum och tid
Get-Date # En kommentar kan även stå efter ett kommando
```

En radbrytning avslutar normalt ett kommando. Långa kommandon kan fortsätta på nästa rad, till exempel efter ett pipetecken:

```powershell
Get-Process |
    Get-Member
```

Det går också att använda ett avslutande backtick-tecken (`` ` ``) för radfortsättning, men inget mellanslag får följa efter det. Föredra naturliga radbrytningar som efter `|` när det är möjligt.

### Enkla och dubbla citationstecken

Enkla citationstecken ger normalt en bokstavlig sträng. Dubbla citationstecken expanderar bland annat variabler:

```powershell
$namn = 'Alex'
'Hej $namn'   # Ger: Hej $namn
"Hej $namn"   # Ger: Hej Alex
```

Använd citationstecken runt text eller sökvägar som innehåller mellanslag. Välj enkla citationstecken när du inte behöver expandera variabler.

## Praktisk övning

1. Öppna PowerShell utan administratörsbehörighet och kontrollera versionen med `$PSVersionTable.PSVersion`.
2. Visa din aktuella plats och lista innehållet. Gå sedan till `$HOME` och bekräfta var du står.
3. Använd `Get-Command` för att hitta `Get-Service` och visa sedan exempel med `Get-Help`.
4. Visa processerna och undersök deras egenskaper med `Get-Member`.
5. Skapa och kör skriptet `Hej.ps1` enligt instruktionen ovan, om organisationens policy tillåter det.
6. Förklara för dig själv skillnaden mellan `Get-Process -Name notepad`, ett alias och en switch-parameter.

**Kontroll:** Du är klar med nivån när du kan förklara vad ett kommando gör med hjälp av `Get-Help`, navigera mellan mappar och förstå skillnaden mellan ett kommandonamn och dess parametrar.

### Exempel på lösning

```powershell
$PSVersionTable.PSVersion
Get-Location
Get-ChildItem
Set-Location -Path $HOME
Get-Location
Get-Command -Name Get-Service
Get-Help Get-Service -Examples
Get-Process
Get-Process | Get-Member
```

För skriptövningen följer du avsnittet **Köra ett `.ps1`-skript**. Om ett kommando ger ett fel, kontrollera stavningen, vilken PowerShell-version du använder och felmeddelandet innan du försöker igen.
