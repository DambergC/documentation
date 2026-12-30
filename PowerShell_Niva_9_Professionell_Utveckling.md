# PowerShell – nivå 9: Professionell utveckling

**Svårighetsgrad:** 9/10  
**Praktiskt mål:** Kunna utveckla, testa och underhålla PowerShell-lösningar professionellt i större IT-miljöer.

## 36. Testning

Pester är PowerShells vanliga testramverk. Unit tests provar isolerade funktioner; integrationstester validerar beroenden som filsystem, AD eller API. Använd mocks för att isolera sidoeffekter och fixtures för repeterbar testdata.

```powershell
Describe 'Get-Label' {
    It 'returns the expected label' {
        Get-Label -Name 'demo' | Should -Be 'DEMO'
    }
}
```

Kör med `Invoke-Pester`. Coverage är en vägledning, inte ett mål i sig; prioritera viktiga beteenden, felvägar och regressioner. TDD är ett arbetssätt: skriv test för önskat beteende, implementera och refaktorera. Tester ska inte oavsiktligt ändra externa produktionssystem.

## 37. Debugging

VS Code PowerShell-tillägget erbjuder breakpoints, Step Into/Over/Out, variabelinspektion och call stack. Sätt breakpoint där tillståndet först blir fel och kontrollera scope, typer och pipelineobjekt.

```powershell
Set-PSBreakpoint -Script .\script.ps1 -Line 12
Trace-Command -Name ParameterBinding -Expression {
    Get-ChildItem -Path .
} -PSHost
Measure-Command { Get-ChildItem -Path . }
```

`Trace-Command` spårar valda komponenter; använd riktat eftersom utdata kan bli stor eller innehålla känslig information. `Measure-Command` ger enkel tidsmätning, inte fullständig profilerare. För profiler och minne använd lämplig ETW/.NET-verktygskedja. Mät realistiska indata och upprepa.

## 38. Git och versionshantering

Git spårar ändringar och möjliggör branches, tags och samarbete via GitHub eller Azure DevOps.

```text
git status
git switch -c feature/add-report
git diff
git add path/to/file
git commit -m "Add report generation"
```

Gör små, fokuserade commits. Pull Requests samlar ändringar för code review, automatiska tester och diskussion. Lös merge conflicts genom att förstå båda versionerna och testa resultatet. Tags och releases ska motsvara verifierad version. Spara inte hemligheter i Git – en senare borttagning raderar inte dem ur historiken.

## 39. CI/CD

Ett pipelineflöde kan omfatta checkout, verktygsinstallation, PSScriptAnalyzer, Pester, testresultat/artifakter och godkänd deployment. GitHub Actions och Azure Pipelines kan ha separata test- och release-steg.

Kör kontroller i ren miljö, ge dem minsta behörighet och pinna versioner enligt policy. Publicera moduler först efter granskning, tester och versionskontroll. Hantera artifacts med retention och åtkomstregler. Deployment approvals och miljöskydd begränsar produktionstillträde; pipeline-secrets ska vara scoped, skyddade och roterade.

## 40. Kodkvalitet

Följ PowerShell-konventioner: verb-noun-funktionsnamn med godkända verb, PascalCase och konsekvent parameterhantering. Använd PSScriptAnalyzer och teamets formatteringsregler.

SOLID hjälper strukturera ansvar och beroenden; DRY minskar duplicering och KISS föredrar enkelhet. Refaktorera i små steg och låt tester skydda beteendet. Dokumentera syfte, parametrar, exempel, sidoeffekter och krav. För konsekvent felhantering: använd `-ErrorAction Stop` där `try/catch` ska fånga cmdletfel, fånga specifika undantag och bevara kontext (`throw`). Optimera efter mätning, utan att offra läsbarhet.

## Praktisk övning

Skapa en liten modul, skriv Pester-tester för normalt beteende och felindata, kör PSScriptAnalyzer och lägg till dessa kontroller i GitHub Actions eller Azure Pipelines. Leverera ändringen via branch och Pull Request och beskriv hur en granskare kan köra testerna lokalt.