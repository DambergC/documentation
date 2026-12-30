# PowerShell – nivå 10: PowerShell-expert

**Svårighetsgrad:** 10/10  
**Praktiskt mål:** Kunna designa avancerade PowerShell-lösningar, förstå PowerShells interna funktion och utveckla egna verktyg och ramverk.

Nivån kombinerar PowerShell, .NET och plattformsförståelse. Prova mot versionsmatris och isolerad testmiljö; beakta skillnaden mellan Windows PowerShell och PowerShell 7+.

## 41. .NET-integration

Windows PowerShell använder .NET Framework; PowerShell 7+ använder modern .NET. Tillgängliga assemblies/API:er beror på runtime och plattform.

```powershell
[datetime]::UtcNow
$builder = [System.Text.StringBuilder]::new()
[void]$builder.Append('Hello')
$builder.ToString()
```

Static methods nås via typen (`[Type]::Method()`), instance methods via objektet. Generics används med .NET-typer som `[System.Collections.Generic.List[string]]`. Reflection kan undersöka metadata men är ofta onödigt och kan skapa komplexitet eller laddningsproblem.

Delegates och events kopplar callbacks; ta bort prenumerationer när de inte längre behövs. `Task` och async-metoder kan integreras med PowerShell, men kontrollera resultat, undantag och cancellation i vald version. Undvik synkron väntan i asynkrona flöden utan förståelse för trådmodellen.

## 42. Avancerade PowerShell-koncept

AST och Parser API representerar syntaxträdet och tokens utan att köra skriptet. De används av analysverktyg, syntaxkontroll och editors.

```powershell
$tokens = $null
$parseErrors = $null
$ast = [System.Management.Automation.Language.Parser]::ParseFile(
    (Resolve-Path .\script.ps1), [ref]$tokens, [ref]$parseErrors
)
$ast.FindAll({ param($node) $node -is [System.Management.Automation.Language.CommandAst] }, $true)
```

ScriptBlocks är körbara kodblock; closures kan fånga variabler via `GetNewClosure()` i särskilda fall. Dynamisk scoping påverkar hur variabler hittas i funktionsanrop och kan överraska; föredra explicita parametrar och returvärden.

Skapa custom objects med `[pscustomobject]` och custom classes med `class`. Type accelerators är kortnamn som `[string]` och `[datetime]`. Type extensions, `.format.ps1xml` för custom formatting och argument completers utökar användarupplevelsen; versionera och testa mot stödda PowerShell-versioner.

## 43. Prestandaoptimering

Mät innan optimering. `Measure-Command` ger enkel tidsmätning; för jämförbara benchmarks använd flera körningar och kontrollerade indata. Pipeline kan vara mer minnessnål än att samla allt i stora arrayer.

Undvik att upprepade gånger utöka arrayer (`+=`) vid stora dataset; välj generiska listor eller strömmande bearbetning. Filtrera tidigt, välj nödvändiga properties och använd serverbaserade filter när tillgängliga. Dela dataset i batchar. Caching kräver definierad giltighetstid och invalidering; utvärdera algoritmens komplexitet.

Memory profiling och garbage collection är .NET-områden; tvingad GC är sällan en korrekt prestandafix. Runspace- och paralleloptimering kan öka overhead och minnestryck. Profilera i produktionslik miljö och kontrollera ordning, felrapportering och korrekta resultat efter förändring.

## 44. Avancerad säkerhet

PowerShell logging omfattar Script Block Logging, Module Logging och Transcription. Centrala policyer och logginsamling ska skydda loggarna, begränsa åtkomst och ange retention; transcripts kan innehålla känslig data. AMSI möjliggör antimalware-inspektion av kompatibelt innehåll, men är inte ensam säkerhetskontroll.

PowerShells säkerhetsgränser beror på konto, process, endpoint, OS-policy, moduler och fjärrkonfiguration. JEA endpoint design kräver begränsade roller, roll capabilities, mappning av konton/grupper, audit och test för eskaleringsrisker. Privileged Access Management omfattar minimerad och vid behov tidsbegränsad privilegierad åtkomst.

Certificate lifecycle management omfattar inventering, utfärdande, skydd av privat nyckel, rotation, återkallning och larm före utgång. Security auditing granskar konfiguration, loggar, konton, tilldelningar och avvikelser mot godkänd baseline.

## 45. PowerShell som plattform

Providers exponerar data som drives och paths. Egna providers kan skrivas med .NET SDK, men kräver förståelse för providergränssnitt, navigation, objekt och fel.

Egna cmdlets kan skrivas i C# med `System.Management.Automation`/PowerShell SDK. Definiera parameter sets, pipeline input, `ShouldProcess` (`-WhatIf`/`-Confirm`), output types och terminating/non-terminating errors. PowerShell hosting/runspace hosts bäddar in motorn i .NET; hantera runspace-livscykel, trådar, output/error streams och säkerhetskontext.

Custom formatting påverkar presentation, inte den underliggande datan. Native API integration och P/Invoke kräver korrekt ABI, minneshantering och plattformsgränser; föredra stödda .NET API:er när de räcker. Cross-platform-skript ska kontrollera OS, sökvägsformat, moduler och skillnader mellan Windows PowerShell och PowerShell 7. Enterprise-ramverk behöver tydliga kontrakt, versionspolicy, tester, telemetri, säkerhetsmodell och dokumenterad utfasning.

## Praktisk övning

Skriv en liten C#-cmdlet eller hosta en runspace i en .NET-app. Definiera en tydlig parameter-/felmodell, lägg till tester och verifiera kompatibilitet i mer än en stödd PowerShell-version. Dokumentera säkerhetsgränser, resurshantering och begränsningar.