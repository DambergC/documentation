# PowerShell – nivå 6: Windows-administration

**Svårighetsgrad:** 6/10  
**Praktiskt mål:** Kunna automatisera vanligt administrativt arbete i Windows Server och Active Directory.

Nivån förutsätter PowerShell-grunder. Exemplen ska provas i labb först. Använd minsta möjliga behörighet, kontrollera mål och filter och använd `-WhatIf` där cmdleten stöder det. Ändringar i AD, register, tjänster och GPO kräver godkänd ändringsprocess.

## 19. Filsystem

Cmdlets för filhantering arbetar med objekt och accepterar ofta `-LiteralPath`, vilket undviker att specialtecken tolkas som jokertecken.

```powershell
$root = Join-Path $env:TEMP 'ps-admin-lab'
New-Item -ItemType Directory -Path $root -Force
Set-Content -LiteralPath (Join-Path $root 'note.txt') -Value 'Testdata'
Copy-Item -LiteralPath (Join-Path $root 'note.txt') -Destination (Join-Path $root 'copy.txt')
Move-Item -LiteralPath (Join-Path $root 'copy.txt') -Destination (Join-Path $root 'renamed.txt')
Get-ChildItem -LiteralPath $root -File
Remove-Item -LiteralPath (Join-Path $root 'renamed.txt') -WhatIf
```

Ta inte bort innan den exakta sökvägen har verifierats. NTFS-behörigheter lagras i ACL:er (Access Control Lists). `Get-Acl` läser och `Set-Acl` skriver säkerhetsbeskrivaren. Ägarskap är separat från åtkomsträttigheter: ägarbyte ger inte automatiskt läs- eller skrivbehörighet.

```powershell
$acl = Get-Acl -LiteralPath (Join-Path $root 'note.txt')
$acl | Format-List Owner, Access
```

En regel skapas med `FileSystemAccessRule` och ändras i ACL-objektet innan `Set-Acl` används. Granska arv, explicita regler och rätt identitet; använd helst grupper i stället för enskilda konton. Kontrollera alltid det resulterande ACL:et.

```powershell
Get-ChildItem -LiteralPath $root -File -Filter '*.txt'
Get-ChildItem -LiteralPath $root -File -Recurse -Filter '*.log' -ErrorAction SilentlyContinue
Get-FileHash -LiteralPath (Join-Path $root 'note.txt') -Algorithm SHA256
```

`-Recurse` kan vara långsamt och möta mappar utan åtkomst; avgränsa sökvägen och hantera fel tydligt. Hashar hjälper till att jämföra filintegritet men ersätter inte signering eller autentisering.

## 20. Windows-tjänster

`Get-Service`, `Start-Service`, `Stop-Service`, `Restart-Service` och `Set-Service` läser och hanterar tjänster. Ändringar kan påverka beroende system.

```powershell
Get-Service -Name Spooler
Get-Service -Name Spooler -DependentServices
Get-Service -Name Spooler -RequiredServices
Start-Service -Name Spooler
Stop-Service -Name Spooler -WhatIf
Set-Service -Name Spooler -StartupType Manual
```

Starttyper omfattar normalt `Automatic`, `Manual` och `Disabled`; tillgängliga värden kan variera med version. Kontrollera status och beroenden före stopp eller ändring. Fjärrhantera via godkänd PowerShell Remoting-konfiguration och `Invoke-Command`; äldre `Get-Service -ComputerName`-stöd finns inte i alla versioner.

## 21. Windows Registry

Registret exponeras genom providers som `HKLM:` och `HKCU:`. `Get-Item` läser nycklar, `Get-ItemProperty` läser värden, `New-Item` skapar nycklar och `Set-ItemProperty` ändrar värden.

```powershell
$key = 'HKCU:\Software\Contoso\Demo'
Get-ItemProperty -LiteralPath $key -ErrorAction SilentlyContinue
New-Item -Path $key -Force
New-ItemProperty -LiteralPath $key -Name 'Enabled' -Value 1 -PropertyType DWord -Force
Set-ItemProperty -LiteralPath $key -Name 'Enabled' -Value 0
Remove-ItemProperty -LiteralPath $key -Name 'Enabled' -WhatIf
```

Testa mot en avgränsad nyckel och exportera/backup:a före ändring. 32- och 64-bitarsprocesser kan se olika registervyer för vissa grenar, bland annat `HKLM:\Software`. Kontrollera processens bitness och välj avsedd vy via lämpligt Windows API/verktyg; anta inte att processerna ser identiska värden.

## 22. Windows Event Logs

`Get-WinEvent` läser moderna och klassiska händelseloggar. `FilterHashtable` begränsar sökningen vid källan och är ofta effektivare än efterfiltrering.

```powershell
$filter = @{ LogName = 'System'; Id = 7000, 7001; StartTime = (Get-Date).AddDays(-1) }
$events = Get-WinEvent -FilterHashtable $filter
$events | Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message
$events | Export-Clixml -Path (Join-Path $env:TEMP 'system-events.xml')
```

Vid felsökning jämför tid, provider, event-ID, meddelande och relaterade händelser. Exportera vid behov till CSV eller CLIXML beroende på om läsbarhet eller objektstruktur behövs. Event subscriptions kan avse Windows Event Forwarding (WEF) eller WMI/Eventing API. Planera källa, collector, autentisering, retention och åtkomst; ändra inte subscriptions utan att känna till ägare och syfte.

## 23. Processer och schemalagda jobb

```powershell
$p = Start-Process -FilePath 'notepad.exe' -PassThru
Get-Process -Id $p.Id
Stop-Process -Id $p.Id -WhatIf
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name, Id, CPU
```

`Start-Process` kan ange argument, arbetskatalog och väntan på avslut. Stoppa bara verifierade processer. PowerShell-jobb (`Start-Job`, `Wait-Job`, `Receive-Job`) är inte samma sak som Task Scheduler-uppgifter (`Get-ScheduledTask`, `Register-ScheduledTask`, `Start-ScheduledTask`).

```powershell
$job = Start-Job -ScriptBlock { Get-Date }
Wait-Job $job
Receive-Job $job
Remove-Job $job
Get-ScheduledTask
```

Att köra som `SYSTEM` eller med gMSA (group Managed Service Account) är privilegierad konfiguration. Gör det endast när nödvändigt och godkänt, med begränsade rättigheter och loggning. gMSA-lösenord hanteras av AD; lägg aldrig lösenord i uppgiftsargument. Kontot måste ha rätt att logga in som batchjobb och åtkomst till resurserna uppgiften behöver.

## 24. Active Directory

RSAT:s ActiveDirectory-modul används normalt från en administrativ arbetsstation/server. Kontrollera modul och anslutning före ändring.

```powershell
Import-Module ActiveDirectory
Get-ADUser -Filter 'Enabled -eq $true' -Properties Department |
    Select-Object Name, SamAccountName, Department
Get-ADComputer -Filter 'Name -like "WS-*"' -Properties OperatingSystem
Get-ADGroup -Filter 'Name -like "*Admins*"'
Get-ADGroupMember -Identity 'Example-Group' -Recursive
Get-ADOrganizationalUnit -Filter 'Name -like "Workstations*"'
```

`-Filter` använder AD-cmdlet-syntax; `-LDAPFilter` tar LDAP-filter. Bygg inte LDAP-filter genom att okritiskt sammanfoga indata. Hämta icke-standardattribut med `-Properties`.

```powershell
New-ADUser -Name 'Example User' -SamAccountName 'example.user' `
    -Path 'OU=Lab,DC=example,DC=com' -Enabled $false -WhatIf
Set-ADUser -Identity 'example.user' -Department 'Operations' -WhatIf
Move-ADObject -Identity 'CN=Example User,OU=Lab,DC=example,DC=com' `
    -TargetPath 'OU=Staging,DC=example,DC=com' -WhatIf
```

Skapa konton inaktiverade tills obligatoriska attribut, godkännanden och lösenordsflöde hanterats. Gruppmedlemskap ändrar åtkomst. För OU-hantering, delegering och bulkhantering: avgränsa filter och sökomfång, validera dubbletter och varje mål, logga resultat och prova en liten mängd med `-WhatIf` först.

## 25. Group Policy

GroupPolicy-modulen hanterar GPO:er. Ändringar kan gälla många datorer/användare; prova i labb eller test-OU.

```powershell
Import-Module GroupPolicy
Get-GPO -All
Get-GPOReport -All -ReportType Html -Path (Join-Path $env:TEMP 'gpo-report.html')
New-GPO -Name 'Lab - Example policy' -WhatIf
```

`Set-GPRegistryValue` anger ett policyregistervärde i vald GPO. Kontrollera policyinställning, värdetyp och dator-/användarkontext. GPO-länkning till site, domän eller OU påverkar scope; granska arv, säkerhetsfiltrering och WMI-filter.

Säkerhetskopiera före större ändringar med `Backup-GPO`, jämför rapporter och dokumentera rollback. RSoP visar resulterande policy; `gpresult /h report.html` skapar en klientrapport. Felsök faktisk tillämpning, scope, länkordning, filtrering och replikering.

## Praktisk övning

I en labbmiljö inventerar du filer och hashvärden, läser en tjänsts beroenden och exporterar felhändelser med tidsfilter. Skriv därefter en rapport i läsläge över test-OU:n och förklara hur du skulle verifiera behörigheter, GPO-scope och återställning innan någon ändring.