# PowerShell – nivå 8: Avancerad automatisering

**Svårighetsgrad:** 8/10  
**Praktiskt mål:** Kunna bygga säker, skalbar och driftsäker automatisering.

## 31. Moduler

En `.psm1` innehåller modulens kod. En `.psd1` manifestfil beskriver namn, version, beroenden, kompatibilitet och exporterade funktioner.

```powershell
New-ModuleManifest -Path './Contoso.Tools/Contoso.Tools.psd1' `
    -RootModule 'Contoso.Tools.psm1' -ModuleVersion '1.0.0' `
    -FunctionsToExport @('Get-ContosoThing')
```

Håll publika funktioner små, dokumenterade och bakåtkompatibla. Exportera bara avsedda funktioner med `Export-ModuleMember`; hjälpfunktioner hålls privata. Versionera manifestet, ange nödvändiga beroenden och testa installation i en ren miljö. PowerShell Gallery är publikt: granska källa, paket och version. Interna repositories behöver kontrollerad publicering, åtkomst, retention och autentisering.

## 32. Parallell exekvering

`Start-Job`, `Wait-Job` och `Receive-Job` kör/insamlar bakgrundsjobb. ThreadJobs och runspaces delar processresurser och kan vara snabbare men kräver medveten tråd- och tillståndshantering.

```powershell
$job = Start-Job -ScriptBlock { Get-Date }
Wait-Job $job
Receive-Job $job
Remove-Job $job
```

PowerShell 7+ stöder `ForEach-Object -Parallel`; `-ThrottleLimit` begränsar samtidighet. Runspace pools återanvänder runspaces för större arbetsmängder. Börja med låg parallellism och mät. Samla resultat separat per arbetare; dela inte muterbart tillstånd mellan trådar utan synkronisering. Hantera fel per jobb, timeout/cancellation och städning. Throttla efter nätverk, API-gränser och serverkapacitet.

## 33. Säkerhet

`SecureString` och `PSCredential` är nyttiga PowerShell-typer men gör inte i sig lagring eller transport säker. Använd SecretManagement med lämplig vault extension och begränsa åtkomst. SecretStore är en lokal vault och kräver säker konfiguration.

Certificate authentication kan användas av vissa endpoints/protokoll. Skydda privata nycklar, begränsa ändamål och planera rotation/återkallning. Code signing låter mottagaren verifiera skriptets integritet/utgivare; skydda signeringsnyckeln och signera efter granskning.

Execution Policy styr skriptladdning enligt Windows PowerShells policy-modell; den är inte en säkerhetsgräns. Constrained Language Mode, AppLocker och WDAC kan bidra i kombination med rätt policy och drift. AMSI möjliggör antimalware-inspektion av kompatibelt innehåll. De ersätter inte patchning, least privilege och övervakning.

Undvik credential delegation om arkitekturen kan använda JEA, tjänsteidentitet eller explicit resursåtkomst. Lägg aldrig hemligheter i repositorier, loggar, transcripts, processargument eller felmeddelanden. Granska även miljövariabler och temporära filer.

## 34. Desired State Configuration

DSC beskriver önskat systemtillstånd deklarativt. Resurser applicerar konfiguration; idempotens innebär att en upprepad körning inte orsakar nya oönskade effekter.

DSC v1 (Windows PowerShell) bygger traditionellt på configuration scripts, DSC resources, MOF-dokument och Local Configuration Manager (LCM). Push/Pull beskriver leveransmodellen. MOF kan innehålla känsliga uppgifter och måste skyddas.

DSC v3 är en modernare, fristående `dsc`-motor med resurser och JSON-baserade configuration documents, avsedd för fler plattformar. Den är inte identisk med LCM-baserade push/pull- och MOF-arbetsflöden. Kontrollera resurskompatibilitet, version och orkestreringsmodell före migrering. Testa resursens `Get`, `Test` och `Set` för idempotens och rapportering.

## 35. Automatiseringsarkitektur

Bygg skript som upprepat kan köras säkert: kontrollera aktuellt tillstånd, ändra bara när nödvändigt och rapportera resultat. Separera konfiguration från kod, validera indata och versionshantera beroenden.

Retry ska gälla övergående fel och operationer som är säkra att upprepa. Lägg till timeout, maxförsök, backoff och cancellation. Transaktion och rollback beror på systemet: filkopiering kan använda staging och atomisk rename; AD/GPO/API-ändringar kan kräva kompensationsåtgärder i stället för automatisk rollback.

Central loggning bör innehålla korrelations-ID, tidsstämpel, mål, resultat och felorsak – aldrig hemligheter. Skilj operativa loggar från audit logs och sätt retention/åtkomst. Monitoring och alerting behöver meningsfulla trösklar, deduplicering och tydlig mottagare. Dokumentera ägare, beroenden, driftinstruktion och återställningsväg.

## Praktisk övning

Skapa en idempotent modul som läser deklarativ konfiguration, kontrollerar ett testobjekts tillstånd och endast applicerar nödvändig ändring. Lägg till timeout, begränsad retry, strukturerad loggning, en rollback-/kompensationsplan och test med upprepad körning.