# Windows Endpoint Monitoring & Security Analysis

## বাংলা Practical Cybersecurity Guide --- Lesson 01 থেকে Lesson 08

> **উদ্দেশ্য:** Windows Process Monitoring, Application Identity, Windows
> Services, Event Logging, AppLocker, Network Monitoring এবং Endpoint
> Security Investigation হাতে-কলমে শেখা।
>
> **পরীক্ষার পরিবেশ:** নিজের Windows 10/11 কম্পিউটার অথবা অনুমোদিত Virtual
> Machine।
>
> **নিরাপত্তা নোট:** এই গাইডটি defensive learning ও authorized lab-এর
> জন্য। স্কুল, অফিস বা অন্য কারও কম্পিউটারে অনুমতি ছাড়া monitoring পরিবর্তন,
> security control বন্ধ, policy bypass বা activity গোপন করার চেষ্টা করবেন
> না। অজানা Service বন্ধ করবেন না এবং production computer-এ পরীক্ষামূলক
> blocking policy প্রয়োগ করবেন না।

------------------------------------------------------------------------

## সূচিপত্র

1.  [Learning Roadmap](#learning-roadmap)
2.  [Lesson 01 --- Windows Process
    Monitoring](#lesson-01--windows-process-monitoring)
3.  [Lesson 02 --- PID, Parent PID ও Process
    Tree](#lesson-02--pid-parent-pid-ও-process-tree)
4.  [Lesson 03 --- Executable Identity, Hash ও Digital
    Signature](#lesson-03--executable-identity-hash-ও-digital-signature)
5.  [Lesson 04 --- Windows Services ও Administrator
    Privileges](#lesson-04--windows-services-ও-administrator-privileges)
6.  [Lesson 05 --- Windows Event Logging ও Event
    Viewer](#lesson-05--windows-event-logging-ও-event-viewer)
7.  [Lesson 06 --- Application Control ও
    AppLocker](#lesson-06--application-control-ও-applocker)
8.  [Lesson 07 --- Endpoint Monitoring Blind
    Spots](#lesson-07--endpoint-monitoring-blind-spots)
9.  [Lesson 08 --- Final Practical Security
    Investigation](#lesson-08--final-practical-security-investigation)
10. [চারটি গল্পের Technical Analysis](#চারটি-গল্পের-technical-analysis)
11. [Common Troubleshooting](#common-troubleshooting)
12. [Viva ও Revision Questions](#viva-ও-revision-questions)
13. [Glossary](#glossary)

------------------------------------------------------------------------

# Learning Roadmap

  -----------------------------------------------------------------------
  Lesson                  বিষয়                    মূল দক্ষতা
  ----------------------- ----------------------- -----------------------
  01                      Windows Process         Running process দেখা ও
                          Monitoring              বিশ্লেষণ

  02                      PID, Parent PID ও       Process-এর সম্পর্ক বোঝা
                          Process Tree            

  03                      Executable Identity,    File identity ও
                          Hash ও Signature        integrity যাচাই

  04                      Windows Services ও      Background service ও
                          Privileges              permission বোঝা

  05                      Event Logging           Windows Security Events
                                                  বিশ্লেষণ

  06                      AppLocker               Application execution
                                                  policy বোঝা

  07                      Monitoring Blind Spots  Monitoring-এর সীমাবদ্ধতা
                                                  শনাক্ত

  08                      Final Investigation     একাধিক evidence একত্র
                                                  করে report তৈরি
  -----------------------------------------------------------------------

## প্রয়োজনীয় Tools

-   Windows Task Manager
-   Windows PowerShell
-   Event Viewer
-   Windows Security / Microsoft Defender
-   AppLocker management tools (Windows edition ও configuration অনুযায়ী)
-   প্রয়োজনে Windows Virtual Machine

------------------------------------------------------------------------

# Lesson 01 --- Windows Process Monitoring

## ১. Process কী?

Windows-এ কোনো Application চালু হলে সাধারণত তার একটি বা একাধিক
**Process** তৈরি হয়। Process হলো চলমান Program-এর execution instance।

উদাহরণ:

-   `notepad.exe`
-   `chrome.exe`
-   `powershell.exe`
-   `explorer.exe`

একটি Process-এর সঙ্গে বিভিন্ন তথ্য যুক্ত থাকে:

  তথ্য               অর্থ
  ----------------- ---------------------------------------------------
  Process Name      চলমান Program-এর নাম
  PID               Process Identifier; চলমান Process-এর পরিচিতি নম্বর
  CPU Usage         Process কত CPU ব্যবহার করছে
  Memory            Process-এর memory usage
  Executable Path   Program-এর executable file কোথায়
  Start Time        Process কখন শুরু হয়েছে

PID সাধারণত একটি Process চলাকালীন তাকে শনাক্ত করে। Process বন্ধ হলে সেই
PID পরে অন্য Process-কে দেওয়া হতে পারে; তাই PID-কে স্থায়ী পরিচয় হিসেবে ধরা
যাবে না।

## ২. Task Manager দিয়ে Process দেখা

1.  `Ctrl + Shift + Esc` চাপুন।
2.  **Processes** tab খুলুন।
3.  Running Apps ও Background Processes দেখুন।
4.  **Details** tab-এ গিয়ে `Image Name` এবং `PID` কলাম পরীক্ষা করুন।

## ৩. PowerShell দিয়ে সব Process দেখা

PowerShell খুলে চালান:

``` powershell
Get-Process
```

নির্দিষ্ট Notepad Process দেখতে:

``` powershell
Get-Process notepad
```

নির্দিষ্ট Process-এর তথ্য:

``` powershell
Get-Process notepad |
Select-Object Id, ProcessName, CPU, WorkingSet64, Path
```

> `WorkingSet64` byte-এ memory দেখায়। `CPU` হলো Process-এর cumulative
> CPU time (সেকেন্ড), তাৎক্ষণিক CPU percentage নয়।

## ৪. এই Lesson-এর মূল শিক্ষা

-   Application চালু হলে Process তৈরি হয়।
-   Task Manager Process-এর একটি graphical view দেয়।
-   PowerShell দিয়ে Process সম্পর্কে আরও বিস্তারিত তথ্য পাওয়া যায়।
-   PID হলো Process-এর বর্তমান identifier; এটি স্থায়ী নয়।

### Practice

1.  Notepad চালু করুন।
2.  Task Manager-এর Details tab-এ `notepad.exe` খুঁজুন।
3.  PID লিখে রাখুন।
4.  `Get-Process notepad` চালিয়ে একই Process পরীক্ষা করুন।

------------------------------------------------------------------------

# Lesson 02 --- PID, Parent PID ও Process Tree

## ১. Parent ও Child Process

একটি Process অন্য Process চালু করলে, চালু করা Process-টি সাধারণত **Parent
Process** এবং নতুন Process-টি **Child Process** হিসেবে পরিচিত হয়।

উদাহরণ:

``` text
powershell.exe
    |
    +---- notepad.exe
```

এটি একটি ধারণাগত উদাহরণ। বাস্তবে Windows-এর Application Activation,
packaged app এবং launcher architecture-এর কারণে দেখা Parent Process ভিন্ন
হতে পারে।

## ২. PID ও Parent PID

  -----------------------------------------------------------------------
  Term                                অর্থ
  ----------------------------------- -----------------------------------
  PID / ProcessId                     Process-এর নিজের identifier

  Parent PID / ParentProcessId        Process তৈরি করার সময় সংশ্লিষ্ট
                                      parent process-এর identifier

  Process Tree                        Parent ও Child Process-এর সম্পর্কের
                                      চিত্র
  -----------------------------------------------------------------------

## ৩. Notepad চালু করা

``` powershell
Start-Process notepad
```

এবার Process ও Parent-এর তথ্য বের করুন:

``` powershell
Get-CimInstance Win32_Process -Filter "Name='notepad.exe'" |
Select-Object Name, ProcessId, ParentProcessId
```

একটি নির্দিষ্ট Notepad Process-এর তথ্য:

``` powershell
$p = Get-CimInstance Win32_Process -Filter "Name='notepad.exe'" |
Select-Object -First 1

$p | Select-Object Name, ProcessId, ParentProcessId, ExecutablePath
```

Parent PID দিয়ে Parent Process খোঁজা:

``` powershell
Get-CimInstance Win32_Process -Filter "ProcessId=$($p.ParentProcessId)" |
Select-Object Name, ProcessId, ParentProcessId
```

## ৪. গুরুত্বপূর্ণ সতর্কতা

-   Parent Process ইতিমধ্যে বন্ধ হয়ে যেতে পারে।
-   Parent PID পরে অন্য Process-কে দেওয়া হতে পারে।
-   তাই Parent PID দিয়ে পাওয়া Process-টি সবসময় মূল Parent-ই হবে, এমন
    নিশ্চয়তা নেই।
-   Process Tree-কে অন্য evidence ও event timestamp-এর সঙ্গে মিলিয়ে
    বিশ্লেষণ করতে হয়।

## ৫. Cybersecurity-তে ব্যবহার

Process Tree থেকে বোঝা যায়:

-   কোন Process অন্য Process চালু করেছে।
-   কোনো Application স্বাভাবিক launch sequence অনুসরণ করেছে কি না।
-   অস্বাভাবিক Parent-Child relationship আছে কি না।

শুধু `powershell.exe` Parent হওয়া মানেই malicious activity নয়। Context ও
execution details গুরুত্বপূর্ণ।

------------------------------------------------------------------------

# Lesson 03 --- Executable Identity, Hash ও Digital Signature

## ১. Executable Identity কী?

Executable হলো এমন একটি file, যার মাধ্যমে Program execute করা যায়।
Windows-এ সাধারণ উদাহরণ:

-   `notepad.exe`
-   `calc.exe`
-   `chrome.exe`
-   `powershell.exe`

একটি executable সম্পর্কে বিভিন্ন identity-related তথ্য পাওয়া যায়:

  তথ্য                 কী বোঝায়
  ------------------- -------------------------------------------
  Filename            File-এর নাম
  File Path           File-এর অবস্থান
  File Hash           File content-এর cryptographic fingerprint
  Digital Signature   Publisher ও file integrity যাচাইয়ের তথ্য
  File Version        Product ও version metadata

**Filename, Path, Hash ও Digital Signature এক জিনিস নয়।**

## ২. Executable Path বের করা

``` powershell
$p = Get-CimInstance Win32_Process -Filter "Name='notepad.exe'" |
Select-Object -First 1

$p | Select-Object Name, ProcessId, ExecutablePath
```

Path variable-এ রাখা:

``` powershell
$path = $p.ExecutablePath
$path
```

কোনো packaged application বা permission limitation-এর কারণে
`ExecutablePath` ফাঁকা আসতে পারে। সে ক্ষেত্রে সেটিকে জোর করে অনুমান না করে
limitation হিসেবে নোট করুন।

## ৩. SHA-256 File Hash

Hash হলো File Content থেকে তৈরি একটি নির্দিষ্ট দৈর্ঘ্যের fingerprint।
SHA-256 একটি cryptographic hash algorithm; এর output 256 bit বা 64
hexadecimal character।

``` powershell
Get-FileHash -LiteralPath $path -Algorithm SHA256
```

শুধু Hash value দেখতে:

``` powershell
(Get-FileHash -LiteralPath $path -Algorithm SHA256).Hash
```

### Hash সম্পর্কে গুরুত্বপূর্ণ বিষয়

-   একই file content-এর জন্য একই SHA-256 hash পাওয়া যায়।
-   File content পরিবর্তিত হলে hash সাধারণত সম্পূর্ণ ভিন্ন হয়।
-   Filename পরিবর্তন করলেই file content বা hash বদলায় না।
-   Hash নিজে বলে না file নিরাপদ না ক্ষতিকর।
-   পরিচিত trusted copy-এর সঙ্গে hash তুলনা করা যায়।

## ৪. Digital Signature যাচাই

``` powershell
Get-AuthenticodeSignature -FilePath $path
```

আরও সংক্ষিপ্তভাবে:

``` powershell
$sig = Get-AuthenticodeSignature -FilePath $path

$sig | Select-Object Status, StatusMessage
```

Signer Certificate-এর তথ্য:

``` powershell
$sig.SignerCertificate |
Select-Object Subject, Issuer, Thumbprint
```

সাধারণ Status:

  Status         অর্থ
  -------------- ------------------------------------------
  Valid          Signature verification সফল
  NotSigned      Authenticode signature পাওয়া যায়নি
  HashMismatch   Signature-এর integrity verification ব্যর্থ
  NotTrusted     Certificate বা signature trusted নয়
  UnknownError   অন্য কোনো verification সমস্যা

`Valid` signature মানেই file সম্পূর্ণ নিরাপদ---এমন নয়। Publisher identity ও
signature validity একটি evidence; পূর্ণ security verdict নয়।

## ৫. Hash বনাম Digital Signature

  -----------------------------------------------------------------------
  Hash                                Digital Signature
  ----------------------------------- -----------------------------------
  File content-এর fingerprint         Publisher-এর cryptographic
                                      signature

  File পরিবর্তন শনাক্তে সহায়ক           Signer ও integrity যাচাইয়ে সহায়ক

  একা Publisher পরিচয় দেয় না          Certificate থেকে signer identity
                                      দেখা যায়

  SHA-256 উদাহরণ                      Authenticode উদাহরণ
  -----------------------------------------------------------------------

> **AppLocker-এর গুরুত্বপূর্ণ পার্থক্য:** AppLocker-এর File Hash Rule তার নিজস্ব
> Authenticode hash condition ব্যবহার করে।
> `Get-FileHash -Algorithm SHA256` দিয়ে পাওয়া generic SHA-256-কে
> AppLocker-এর File Hash Rule-এর সঙ্গে একই ধরে নেওয়া যাবে না।

------------------------------------------------------------------------

# Lesson 04 --- Windows Services ও Administrator Privileges

## ১. Windows Service কী?

Windows Service হলো Background service component, যা User সরাসরি
Application খুলে না রাখলেও system বা নির্দিষ্ট কাজ পরিচালনা করতে পারে।

উদাহরণ:

  Service                           কাজ
  --------------------------------- ------------------------------------------
  EventLog                          Windows Event Logging
  Spooler                           Printing
  BITS                              Background file transfer
  Windows Update-related services   Update management
  AppIDSvc                          Application Identity / AppLocker support

সব Service সবসময় Running থাকে না। Startup configuration ও প্রয়োজন অনুযায়ী
Service চালু বা বন্ধ হতে পারে।

## ২. Normal Process বনাম Service

  -----------------------------------------------------------------------
  Normal Application                  Windows Service
  ----------------------------------- -----------------------------------
  User সরাসরি চালু করতে পারে           Service Control Manager-এর মাধ্যমে
                                      পরিচালিত

  User session-এ চলতে পারে            Background-এ চলার জন্য ডিজাইন করা

  উদাহরণ Notepad                      উদাহরণ EventLog

  সবসময় elevated নয়                   বিভিন্ন service account-এ চলতে পারে
  -----------------------------------------------------------------------

একটি Service বাস্তবে এক বা একাধিক Process-এর মাধ্যমে execute হতে পারে।
অনেক Windows Service `svchost.exe`-এর মধ্যে host করা হয়।

## ৩. Service Control Manager (SCM)

SCM হলো Windows-এর Service Management Component। এটি Service start,
stop, configuration এবং dependency management পরিচালনা করে।

## ৪. Services দেখা

সব Service:

``` powershell
Get-Service
```

নির্দিষ্ট Service:

``` powershell
Get-Service -Name EventLog
```

Service-এর বিস্তারিত:

``` powershell
Get-CimInstance Win32_Service -Filter "Name='EventLog'" |
Select-Object Name, DisplayName, State, StartMode, StartName, ProcessId, PathName |
Format-List
```

গুরুত্বপূর্ণ Property:

  Property    অর্থ
  ----------- -----------------------------
  State       Running / Stopped
  StartMode   Auto / Manual / Disabled
  StartName   Service কোন account-এ চলে
  ProcessId   Service-এর host process PID
  PathName    Service executable path

Stopped Service-এর ProcessId সাধারণত 0 হতে পারে।

## ৫. Service ও Process-এর সম্পর্ক

EventLog Service-এর PID:

``` powershell
$service = Get-CimInstance Win32_Service -Filter "Name='EventLog'"
$service.ProcessId
```

সংশ্লিষ্ট Process:

``` powershell
Get-Process -Id $service.ProcessId
```

একই PID-তে থাকা Service-গুলো:

``` powershell
Get-CimInstance Win32_Service |
Where-Object { $_.ProcessId -eq $service.ProcessId } |
Select-Object Name, DisplayName, ProcessId
```

কিছু Service একই `svchost.exe` Process share করতে পারে।

## ৬. Administrator Privileges ও UAC

Windows-এ Standard User ও Administrator-এর permission এক নয়।

-   Standard User সাধারণত নিজের user-level কাজ করতে পারে।
-   Administrator অনুমোদিত system-level configuration পরিবর্তন করতে পারে।
-   UAC (User Account Control) sensitive administrative action-এর আগে
    elevation বা confirmation চাইতে পারে।
-   Administrator account ব্যবহার করলেও PowerShell elevated না হলে সেটি
    non-elevated session হতে পারে।

বর্তমান User:

``` powershell
whoami
```

PowerShell elevated কি না পরীক্ষা:

``` powershell
([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

`True` মানে elevated Administrator context; `False` মানে বর্তমান session
elevated নয়।

> অজানা Windows Service বন্ধ করবেন না। Security Service বন্ধ করা এই Lab-এর
> অংশ নয়।

------------------------------------------------------------------------

# Lesson 05 --- Windows Event Logging ও Event Viewer

## ১. Windows Event Logging কী?

Windows বিভিন্ন System, Application ও Security Event Log-এ রেকর্ড করতে
পারে। কোন Event রেকর্ড হবে তা Windows component, audit policy এবং
configuration-এর ওপর নির্ভর করে।

একটি Event-এ থাকতে পারে:

-   Event ID
-   Date & Time
-   Provider / Source
-   Level
-   Event Description
-   সংশ্লিষ্ট process বা account-এর তথ্য (Event অনুযায়ী)

## ২. Event Viewer খোলা

`Win + R` চাপুন, লিখুন:

``` text
eventvwr.msc
```

তারপর Enter চাপুন।

`Windows Logs`-এর অধীনে:

  Log                বিষয়
  ------------------ ------------------------------------
  Application        Application-related event
  Security           Security ও audit event
  System             Windows, Driver ও Service event
  Setup              Setup ও installation-related event
  Forwarded Events   অন্য computer থেকে forwarded event

## ৩. গুরুত্বপূর্ণ Event ID

  Event ID   অর্থ
  ---------- -------------------------------------
  4688       নতুন Process তৈরি হয়েছে
  4689       Process বন্ধ হয়েছে
  4624       Successful Logon
  4625       Failed Logon
  1102       Security Audit Log clear হয়েছে
  7045       নতুন Windows Service installed হয়েছে

Event ID-এর অর্থ Event Provider ও context অনুযায়ী যাচাই করতে হবে। Event
পাওয়া মানেই malicious activity নয়।

## ৪. PowerShell দিয়ে Event দেখা

System Log-এর সর্বশেষ 10টি Event:

``` powershell
Get-WinEvent -LogName System -MaxEvents 10
```

Application Log:

``` powershell
Get-WinEvent -LogName Application -MaxEvents 10
```

Security Log:

``` powershell
Get-WinEvent -LogName Security -MaxEvents 10
```

Security Log পড়তে permission প্রয়োজন হতে পারে।

নির্দিষ্ট Field:

``` powershell
Get-WinEvent -LogName System -MaxEvents 10 |
Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

## ৫. Event ID 4688 --- Process Creation

Event 4688 নতুন Process তৈরি হওয়ার ঘটনা রেকর্ড করে। এটি পাওয়ার জন্য সংশ্লিষ্ট
**Audit Process Creation** policy enabled থাকতে হবে।

Audit policy পরীক্ষা:

``` powershell
auditpol /get /subcategory:"Process Creation"
```

নিজের অনুমোদিত Lab-এ Process Creation Success auditing প্রয়োজন হলে এবং
policy পরিবর্তনের অনুমতি থাকলে:

``` powershell
auditpol /set /subcategory:"Process Creation" /success:enable
```

তারপর policy পুনরায় পরীক্ষা করুন:

``` powershell
auditpol /get /subcategory:"Process Creation"
```

Notepad চালু করুন:

``` powershell
Start-Process notepad.exe
```

সর্বশেষ 4688 Event খুঁজুন:

``` powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 5
```

Event-এর বিস্তারিত:

``` powershell
$event = Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
} -MaxEvents 1

$event | Format-List TimeCreated, Id, Message
```

### Event 4688-এর গুরুত্বপূর্ণ Field

-   New Process Name
-   New Process ID
-   Creator Process ID
-   Subject / Account Information

Event-এ PID hexadecimal format-এ থাকতে পারে। যেমন:

``` text
0x11A8 = 4520
```

PowerShell-এ hexadecimal conversion:

``` powershell
[Convert]::ToInt32("11A8", 16)
```

### গুরুত্বপূর্ণ সীমাবদ্ধতা

-   Audit policy বন্ধ থাকলে 4688 নাও তৈরি হতে পারে।
-   Security Log access permission প্রয়োজন হতে পারে।
-   Command-line information আলাদা policy দিয়ে অন্তর্ভুক্ত করতে হয়।
-   Command-line logging-এ password বা sensitive data রেকর্ড হওয়ার ঝুঁকি
    আছে; প্রয়োজন ও privacy review ছাড়া এটি চালু করবেন না।
-   Event 4688 প্রতিটি keyboard input বা screen activity রেকর্ড করে না।

------------------------------------------------------------------------

# Lesson 06 --- Application Control ও AppLocker

## ১. Application Control কী?

Application Control হলো এমন Security Mechanism, যা policy অনুযায়ী কোন
application execute করতে পারবে তা নিয়ন্ত্রণ করে।

উদাহরণ:

-   Approved browser allow
-   Approved office application allow
-   Unauthorized executable deny
-   নির্দিষ্ট script বা installer নিয়ন্ত্রণ

Application Control এবং Antivirus এক জিনিস নয়। Antivirus malware শনাক্ত ও
প্রতিরোধে কাজ করে; Application Control execution policy প্রয়োগ করে।

## ২. AppLocker কী?

AppLocker হলো Windows-এর Application Control Technology। এটি policy
অনুযায়ী executable, script, installer ও packaged application চালানোর
অনুমতি বা বাধা দিতে পারে।

AppLocker-এর কার্যকারিতা Windows Edition, policy configuration এবং
প্রয়োজনীয় service-এর ওপর নির্ভর করে।

## ৩. AppLocker Rule Condition

### A. Publisher Rule

Digital Signature ও Publisher metadata ব্যবহার করে।

-   Publisher
-   Product
-   File name
-   Version range

সুবিধা: Version update হলেও উপযুক্ত publisher rule কার্যকর থাকতে পারে।

সীমাবদ্ধতা: Unsigned file-এর জন্য publisher rule তৈরি করা যায় না।

### B. Path Rule

File-এর location বা path ব্যবহার করে।

সীমাবদ্ধতা: User-writable folder-কে ভুলভাবে allow করলে security risk তৈরি
হতে পারে। Path rule তৈরি করার আগে folder permissions পরীক্ষা করা জরুরি।

### C. File Hash Rule

নির্দিষ্ট file identity-এর hash condition ব্যবহার করে।

সুবিধা: নির্দিষ্ট file-এর জন্য granular rule।

সীমাবদ্ধতা: File update বা পরিবর্তন হলে নতুন hash rule প্রয়োজন হতে পারে।

> AppLocker File Hash Rule-এর hash calculation এবং PowerShell-এর generic
> SHA-256 output এক নয়।

## ৪. Rule Collection

  Collection                File Type / Application
  ------------------------- -------------------------
  Executable Rules          EXE, COM
  Script Rules              PS1, BAT, CMD, VBS, JS
  Windows Installer Rules   MSI, MSP, MST
  DLL Rules                 DLL, OCX
  Packaged App Rules        Packaged Windows Apps

## ৫. Allow ও Deny

-   Allow: Policy অনুযায়ী application execute করার অনুমতি।
-   Deny: Policy অনুযায়ী application execute করতে বাধা।
-   একই file-এর জন্য Allow ও Deny উভয় rule মিলে গেলে Deny অগ্রাধিকার পায়।
-   কোনো collection-এ rule না থাকলে সেই collection-এর file সাধারণত
    AppLocker দ্বারা unrestricted থাকে; এটি অন্য Windows security control
    বন্ধ থাকার অর্থ নয়।

## ৬. Audit Only বনাম Enforce

  -----------------------------------------------------------------------
  Mode                                আচরণ
  ----------------------------------- -----------------------------------
  Audit Only                          Application চলতে পারে; policy
                                      enforce হলে কী ঘটত তা log হয়

  Enforce Rules                       Policy অনুযায়ী unauthorized
                                      application block হয়
  -----------------------------------------------------------------------

Production environment-এ enforce করার আগে Audit Only-তে policy পরীক্ষা
করা উচিত। ভুল policy legitimate application বন্ধ করে দিতে পারে।

## ৭. AppLocker Service ও Policy পরীক্ষা

Command উপলব্ধ কি না:

``` powershell
Get-Command Get-AppLockerPolicy -ErrorAction SilentlyContinue
```

Application Identity Service:

``` powershell
Get-Service AppIDSvc
```

Effective Policy:

``` powershell
Get-AppLockerPolicy -Effective
```

Local Policy:

``` powershell
Get-AppLockerPolicy -Local
```

AppLocker-related Event Logs:

``` powershell
Get-WinEvent -ListLog *AppLocker*
```

## ৮. AppLocker Event ID

  Event ID   সাধারণ অর্থ
  ---------- ------------------------------------------------------------
  8001       AppLocker policy successfully applied
  8002       EXE/DLL allowed
  8003       Audit mode: EXE/DLL চালানো হয়েছে, enforce হলে block হতো
  8004       EXE/DLL blocked
  8005       Script/MSI allowed
  8006       Audit mode: Script/MSI চালানো হয়েছে, enforce হলে block হতো
  8007       Script/MSI blocked

AppLocker-এর event channel ও event details দেখে নির্দিষ্ট ঘটনার অর্থ নিশ্চিত
করুন।

## ৯. Practical সতর্কতা

-   নিজের Windows PC-তে policy না বুঝে Enforce Mode চালু করবেন না।
-   Default rule ও recovery plan না বুঝে policy পরিবর্তন করবেন না।
-   AppIDSvc-এর status শুধু পর্যবেক্ষণ করুন; এই গাইডে Service বন্ধ বা security
    control bypass করা শেখানো হচ্ছে না।
-   AppLocker পূর্ণাঙ্গ EDR নয়। এটি application execution control-এর একটি
    স্তর।
-   উচ্চ নিশ্চয়তার application control-এর জন্য Microsoft App Control for
    Business (WDAC) বিবেচনা করা যায়।

------------------------------------------------------------------------

# Lesson 07 --- Endpoint Monitoring Blind Spots

## ১. Blind Spot কী?

Monitoring System-এর এমন কোনো জায়গা যেখানে প্রয়োজনীয় activity সম্পর্কে
পর্যাপ্ত telemetry নেই, সেটিকে Blind Spot বলা যায়।

Blind Spot থাকা মানেই Monitoring বন্ধ---এমন নয়। এটি incomplete
collection, configuration, platform support বা data delivery-এর
সীমাবদ্ধতা হতে পারে।

## ২. সাধারণ Monitoring Limitation

### A. Incomplete Process Monitoring

Audit policy বা telemetry configuration অসম্পূর্ণ হলে কিছু Process Event
পাওয়া যাবে না।

উদাহরণ: Process Creation auditing enabled না থাকলে Security Log-এ 4688
নাও পাওয়া যেতে পারে।

### B. Offline Monitoring

Internet connection বিচ্ছিন্ন হলে:

-   Local Agent চলতে পারে।
-   Local event collection চলতে পারে।
-   Central Dashboard নতুন data নাও পেতে পারে।
-   Agent-এর buffering ও configuration অনুযায়ী পরে data upload হতে পারে।

Local Monitoring এবং Centralized Monitoring আলাদা বিষয়।

### C. OS Dependency

Windows ও Linux-এর Process, Service এবং Logging architecture আলাদা।

  Windows             Linux
  ------------------- --------------------------
  Windows Services    systemd Services
  Event Viewer        journalctl
  Task Manager        top / htop
  Windows Event Log   systemd Journal / Syslog

Windows-specific agent অন্য OS-এ একইভাবে কাজ করবে, এমন নিশ্চয়তা নেই।

### D. Encrypted Network Traffic

HTTPS-এর মতো encrypted connection-এর payload সাধারণ network monitoring
থেকে সরাসরি পড়া যায় না। তবে configuration ও protocol অনুযায়ী কিছু metadata
দেখা যেতে পারে:

-   Destination IP
-   Port
-   Connection time
-   Data volume
-   কিছু DNS information

Encrypted Traffic মানেই সম্পূর্ণ invisible traffic নয়।

### E. False Positive

বৈধ activity-কে ভুলভাবে suspicious বলা।

উদাহরণ: Machine Learning model training-এর সময় GPU usage বেশি হওয়ায় ভুল
alert তৈরি হওয়া।

### F. False Negative

সন্দেহজনক activity শনাক্ত করতে ব্যর্থ হওয়া।

কারণ হতে পারে missing telemetry, weak detection logic বা incomplete
configuration।

### G. Log Retention ও Data Loss

Log-এর size limit ও retention configuration-এর কারণে পুরোনো event
overwrite হতে পারে বা প্রয়োজনীয় event আর পাওয়া নাও যেতে পারে।

## ৩. False Positive বনাম False Negative

  বিষয়             অর্থ
  ---------------- ---------------------------------------
  False Positive   বৈধ activity-কে ভুলভাবে suspicious বলা
  False Negative   Suspicious activity শনাক্ত না করা

মনে রাখুন:

-   False Positive = ভুল Alarm।
-   False Negative = Alarm দেওয়া উচিত ছিল, কিন্তু দেওয়া হয়নি।

## ৪. Practical --- Network Adapter দেখা

``` powershell
Get-NetAdapter
```

এতে Network Adapter-এর নাম, description, status ও link speed দেখা যায়।

## ৫. Established TCP Connection দেখা

``` powershell
Get-NetTCPConnection -State Established
```

নির্বাচিত field:

``` powershell
Get-NetTCPConnection -State Established |
Select-Object -First 15 LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess
```

  Field           অর্থ
  --------------- ------------------------
  LocalAddress    Local IP
  LocalPort       Local Port
  RemoteAddress   Remote IP
  RemotePort      Remote Port
  OwningProcess   সংশ্লিষ্ট Process-এর PID
  State           TCP Connection State

## ৬. Network Connection-এর Process শনাক্ত করা

নিজের output থেকে একটি `OwningProcess` PID ব্যবহার করুন:

``` powershell
$targetPid = 4520

Get-Process -Id $targetPid |
Select-Object Id, ProcessName, Path
```

`4520` শুধু উদাহরণ; নিজের computer-এর বাস্তব PID বসাতে হবে।

সতর্কতা:

-   TCP connection মুহূর্তের মধ্যে বন্ধ হতে পারে।
-   Process বন্ধ হয়ে গেলে PID আর পাওয়া নাও যেতে পারে।
-   একটি Process একাধিক Connection তৈরি করতে পারে।
-   এই command TCP connection দেখায়; UDP connection নয়।
-   Connection থাকা বা না থাকা একা কোনো security verdict নয়।

## ৭. Security Log-এর Health পরীক্ষা

``` powershell
Get-WinEvent -ListLog Security |
Format-List LogName, IsEnabled, RecordCount, LogMode, MaximumSizeInBytes
```

এতে Security Log enabled কি না, কত record আছে এবং storage configuration
সম্পর্কে ধারণা পাওয়া যায়।

------------------------------------------------------------------------

# Lesson 08 --- Final Practical Security Investigation

## ১. Investigation Scenario

একটি অনুমোদিত Windows Lab-এ একটি Test Application চালু করা হয়েছে। Analyst
হিসেবে তোমার কাজ:

1.  Application ও Process শনাক্ত করা।
2.  Parent Process পরীক্ষা করা।
3.  Executable Path, Hash ও Signature পরীক্ষা করা।
4.  Event ID 4688 খোঁজা।
5.  Network Connection পরীক্ষা করা।
6.  গুরুত্বপূর্ণ Security Service-এর status দেখা।
7.  Evidence-এর ভিত্তিতে একটি Report তৈরি করা।

## ২. Step 1 --- Test Application চালু ও PID সংগ্রহ

PowerShell-এ:

``` powershell
$startTime = Get-Date

$np = Start-Process notepad.exe -PassThru

Start-Sleep -Seconds 2

$np.Refresh()

$np | Select-Object Id, ProcessName, StartTime
```

PID সংরক্ষণ:

``` powershell
$targetPid = $np.Id
$targetPid
```

কিছু Windows version-এ Notepad packaged/launcher behavior-এর কারণে
returned process এবং দৃশ্যমান application process আলাদা হতে পারে। PID না
মিললে `Get-Process notepad` দিয়ে চলমান Process খুঁজুন।

## ৩. Step 2 --- Process Details

``` powershell
$proc = Get-CimInstance Win32_Process -Filter "ProcessId=$targetPid"

$proc | Format-List Name, ProcessId, ParentProcessId, ExecutablePath, CommandLine
```

সংগ্রহ করুন:

-   Name
-   ProcessId
-   ParentProcessId
-   ExecutablePath
-   CommandLine

CommandLine-এ sensitive information থাকতে পারে; report প্রকাশের আগে
review করুন।

## ৪. Step 3 --- Parent Process

``` powershell
$parentPid = $proc.ParentProcessId

Get-CimInstance Win32_Process -Filter "ProcessId=$parentPid" |
Select-Object Name, ProcessId, ParentProcessId, ExecutablePath
```

Parent process পাওয়া না গেলে সেটি নোট করুন। Process lifecycle ও PID
reuse-এর বিষয় বিবেচনা করুন।

## ৫. Step 4 --- SHA-256 Hash

``` powershell
$exePath = $proc.ExecutablePath

if ($exePath -and (Test-Path -LiteralPath $exePath)) {
    Get-FileHash -LiteralPath $exePath -Algorithm SHA256
}
else {
    Write-Output "Executable path unavailable."
}
```

Hash report-এ সংরক্ষণ করুন।

## ৬. Step 5 --- Digital Signature

``` powershell
if ($exePath -and (Test-Path -LiteralPath $exePath)) {
    $sig = Get-AuthenticodeSignature -FilePath $exePath

    $sig | Select-Object Status, StatusMessage

    $sig.SignerCertificate |
    Select-Object Subject, Issuer, Thumbprint
}
```

Status ও Signer-এর তথ্য নোট করুন।

## ৭. Step 6 --- Event ID 4688

``` powershell
$events = Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
    StartTime = $startTime.AddMinutes(-1)
} -MaxEvents 100 -ErrorAction SilentlyContinue
```

Notepad-related Event খুঁজুন:

``` powershell
$events |
Where-Object { $_.Message -match '(?i)notepad\.exe' } |
Select-Object -First 5 TimeCreated, Id, Message |
Format-List
```

Event না পাওয়া গেলে:

-   Audit Process Creation enabled কি না দেখুন।
-   Security Log access permission পরীক্ষা করুন।
-   Start Time ও Event Time মিলিয়ে দেখুন।
-   Event তৈরি হয়নি---এমন সিদ্ধান্তে যাওয়ার আগে configuration যাচাই করুন।

## ৮. Step 7 --- Network Connection

``` powershell
Get-NetTCPConnection -OwningProcess $targetPid -ErrorAction SilentlyContinue |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State
```

Connection পাওয়া গেলে তার remote endpoint ও state নোট করুন। Connection না
পাওয়া নিজে থেকে নিরাপত্তার প্রমাণ নয়।

## ৯. Step 8 --- Security Services

``` powershell
Get-Service -Name EventLog, AppIDSvc, WinDefend -ErrorAction SilentlyContinue |
Select-Object Name, Status, StartType
```

Service-এর status ও startup type নোট করুন। Windows Edition ও
configuration অনুযায়ী ফল ভিন্ন হতে পারে। কোনো Service বন্ধ বা পরিবর্তন করবেন
না।

## ১০. Investigation Report Template

  Field                      Evidence
  -------------------------- ----------------------------------------------------
  Investigation ID           LAB-008
  Application Name           
  PID                        
  Parent PID                 
  Parent Process Name        
  Executable Path            
  SHA-256                    
  Digital Signature Status   
  Signer                     
  Event ID 4688              Found / Not found / Not verifiable
  Network Connection         Found / Not found / Not checked
  Relevant Service Status    
  Initial Finding            Expected / Requires review / Insufficient evidence

### Finding কীভাবে নির্ধারণ করবেন?

**Expected Activity:** Evidence পরিচিত ও প্রত্যাশিত test activity-এর সঙ্গে
মিলে গেলে।

**Requires Further Investigation:** Evidence-এ অসঙ্গতি বা ব্যাখ্যার প্রয়োজন
থাকলে।

**Insufficient Evidence:** প্রয়োজনীয় log, path, signature বা telemetry
পাওয়া না গেলে।

একটি মাত্র signal দিয়ে malicious activity ঘোষণা করবেন না। Evidence,
context, timestamp ও alternative explanation বিবেচনা করুন।

------------------------------------------------------------------------

# চারটি গল্পের Technical Analysis

এই অংশে চারটি গল্পের দাবি Windows security architecture-এর আলোকে বিশ্লেষণ
করা হয়েছে। এটি কোনো নির্দিষ্ট Obylon product-এর verified capability claim
নয়।

## গল্প ১ --- Portable Browser ও Application Rename

**গল্পের ঘটনা:** Chrome restriction-এর পর Portable Browser চালানো এবং
executable-এর নাম বদলে অন্য application হিসেবে দেখানোর চেষ্টা।

**প্রাসঙ্গিক প্রযুক্তি:**

-   Application Control
-   Executable Identity
-   Publisher Rule
-   Path Rule
-   File Hash Rule
-   Process Monitoring

**বিশ্লেষণ:**

শুধু browser name বা installation path-এর ওপর নির্ভরশীল restriction অসম্পূর্ণ
হতে পারে। Application Control একাধিক identity signal ব্যবহার করে
execution policy প্রয়োগ করতে পারে।

শুধু filename বদলালে file content, hash বা digital signature স্বয়ংক্রিয়ভাবে
বদলায় না।

**শিক্ষা:** Filename হলো পরিচয়ের একটি অংশ, পূর্ণ পরিচয় নয়।

## গল্প ২ --- Alternative OS ও Signal Lost

**গল্পের ঘটনা:** Windows-এর বদলে অন্য OS boot করা হলে Windows-এর
monitoring agent আর আগের মতো চলতে পারে না।

**প্রাসঙ্গিক প্রযুক্তি:**

-   Operating System Isolation
-   Boot Security
-   Secure Boot
-   TPM-based Measured Boot
-   Network Monitoring
-   Agent Health Monitoring

**বিশ্লেষণ:**

Windows-এর ভেতরে চলা Agent অন্য OS-এ স্বয়ংক্রিয়ভাবে Windows process
পর্যবেক্ষণ করতে পারে না। তবে network বা physical security control
আলাদাভাবে কাজ করতে পারে।

Signal Lost সাধারণত agent communication বা health-related alert হতে
পারে। এটি একা প্রমাণ করে না যে computer-এ কী ঘটেছে।

**শিক্ষা:** OS-level monitoring এবং boot/network security আলাদা স্তর।

## গল্প ৩ --- Incognito ও Alt-Tab

**গল্পের ঘটনা:** Incognito ব্যবহার, Alt-Tab করে অন্য Window দেখানো এবং
browser history পরিষ্কার করা।

**প্রাসঙ্গিক প্রযুক্তি:**

-   Browser Privacy
-   Endpoint Telemetry
-   Process Monitoring
-   Event Logging
-   Session Recording

**বিশ্লেষণ:**

Incognito মূলত browser-এর local history ও session data handling পরিবর্তন
করে। এটি school network বা endpoint monitoring বন্ধ করে না।

Alt-Tab foreground application বদলায়; এটি অন্য application-এর process
event মুছে দেয় না।

Event ID 4688 Process Creation record করতে পারে, কিন্তু প্রতিটি keyboard
input বা screen content record করে না। Keystroke capture-এর জন্য আলাদা
monitoring capability ও prior collection প্রয়োজন।

**শিক্ষা:** Browser history, endpoint event এবং keystroke recording তিনটি
ভিন্ন data source।

## গল্প ৪ --- GTA-কে Paint নামে দেখানো

**গল্পের ঘটনা:** Executable-এর নাম ও icon বদলে অন্য application হিসেবে
উপস্থাপন করার চেষ্টা।

**প্রাসঙ্গিক প্রযুক্তি:**

-   File Identity
-   Digital Signature
-   Cryptographic Hash
-   Application Control
-   Process Behavior
-   Resource Telemetry

**বিশ্লেষণ:**

শুধু filename বা icon পরিবর্তন executable-এর content পরিবর্তন করে না।
Publisher ও file integrity যাচাইয়ের মাধ্যমে আরও নির্ভরযোগ্য পরিচয় পাওয়া
যায়।

GPU usage বেশি হলেই নির্দিষ্ট Game চলছে---এমন সিদ্ধান্ত নেওয়া যায় না। Video
editing, rendering ও machine learning-ও GPU intensive হতে পারে।

**শিক্ষা:** Filename, signature, hash ও behavior---প্রতিটি আলাদা evidence;
এগুলো একসঙ্গে বিশ্লেষণ করতে হয়।

------------------------------------------------------------------------

# Common Troubleshooting

## ১. `Get-Process notepad` কোনো ফল দেখাচ্ছে না

সম্ভাব্য কারণ:

-   Notepad বন্ধ।
-   Application packaged/launcher architecture ব্যবহার করছে।
-   Process অন্য নামে বা অন্য process context-এ চলছে।

সমাধান:

``` powershell
Get-Process | Where-Object { $_.ProcessName -like "*note*" }
```

## ২. `ExecutablePath` ফাঁকা

সম্ভাব্য কারণ:

-   Permission limitation।
-   Packaged application architecture।
-   Process ইতিমধ্যে বন্ধ।

Path অনুমান করবেন না। Output-কে unavailable হিসেবে নোট করুন।

## ৩. Event ID 4688 পাওয়া যাচ্ছে না

পরীক্ষা করুন:

``` powershell
auditpol /get /subcategory:"Process Creation"
```

এরপর Security Log permission, audit policy এবং Event timestamp যাচাই
করুন।

## ৪. Security Log পড়তে Access Denied

নিজের অনুমোদিত PC-তে প্রয়োজন হলে PowerShell-কে Run as Administrator দিয়ে
খুলুন। প্রতিষ্ঠানের managed device-এ IT Admin-এর অনুমতি ছাড়া policy পরিবর্তন
করবেন না।

## ৫. AppLocker Command পাওয়া যাচ্ছে না

সম্ভাব্য কারণ:

-   Windows Edition বা feature support ভিন্ন।
-   প্রয়োজনীয় management component অনুপস্থিত।
-   AppLocker policy configured নয়।

এটিকে সরাসরি security failure বলা যাবে না।

## ৬. `Get-NetTCPConnection`-এ কোনো Connection নেই

সম্ভাব্য কারণ:

-   Application কোনো TCP connection তৈরি করেনি।
-   Connection ইতিমধ্যে বন্ধ হয়েছে।
-   নির্দিষ্ট সময়ের মধ্যে Established connection ছিল না।

UDP traffic এই command দিয়ে দেখা যায় না।

------------------------------------------------------------------------

# Viva ও Revision Questions

## Basic

1.  Process কী?
2.  PID কী?
3.  Parent Process কী?
4.  Windows Service কী?
5.  Event Viewer কী?
6.  Application Control কী?
7.  SHA-256 Hash কী?
8.  Digital Signature কী?

## Technical

1.  PID ও Parent PID-এর পার্থক্য কী?
2.  Process Tree কেন গুরুত্বপূর্ণ?
3.  Filename পরিবর্তন করলে Hash পরিবর্তিত হয় কি?
4.  Digital Signature Valid হলেই কি Application নিরাপদ?
5.  Windows Service ও Normal Process-এর পার্থক্য কী?
6.  Service Control Manager কী?
7.  Event ID 4688 কী নির্দেশ করে?
8.  Event ID 4624 ও 4625-এর পার্থক্য কী?
9.  AppLocker-এর Publisher, Path ও Hash Rule কী?
10. Audit Only ও Enforce Mode-এর পার্থক্য কী?
11. False Positive ও False Negative কী?
12. Local Monitoring ও Centralized Monitoring-এর পার্থক্য কী?
13. Encrypted Traffic থেকে কী ধরনের metadata পাওয়া যেতে পারে?
14. Process ও Network Connection কীভাবে correlate করা যায়?
15. একজন Analyst কীভাবে Incident Timeline তৈরি করেন?

## Scenario-based

**Scenario 1:** দুটি executable-এর নাম একই, কিন্তু SHA-256 hash আলাদা। কী
বোঝা যায়?

উত্তর: File content আলাদা হওয়ার প্রমাণ পাওয়া যায়; শুধু filename দেখে একই
application বলা যাবে না।

**Scenario 2:** Security Log-এ Event ID 4688 পাওয়া যাচ্ছে না। এর মানে কি
কোনো Process চালু হয়নি?

উত্তর: না। Audit policy disabled, permission limitation বা log
configuration-এর কারণে Event অনুপস্থিত থাকতে পারে।

**Scenario 3:** একটি application GPU 99% ব্যবহার করছে। এটি কি Malware?

উত্তর: শুধু GPU usage দিয়ে Malware বলা যায় না। আরও evidence প্রয়োজন।

**Scenario 4:** Network Dashboard-এ কোনো update নেই, কিন্তু computer চালু
আছে। Monitoring বন্ধ?

উত্তর: নিশ্চিত নয়। Network disconnection, agent buffering বা server
communication issue হতে পারে।

**Scenario 5:** একটি Process-এর Parent PID পাওয়া গেল, কিন্তু Parent
Process আর চলছে না। কেন?

উত্তর: Parent Process আগে বন্ধ হয়ে যেতে পারে। PID reuse-ও বিবেচনা করতে
হবে।

------------------------------------------------------------------------

# Glossary

  Term                সহজ অর্থ
  ------------------- --------------------------------------------------
  Process             চলমান Program
  PID                 Process-এর ID
  Parent PID          Parent Process-এর ID
  Process Tree        Process-এর সম্পর্কের কাঠামো
  Executable          চালানো যায় এমন Program File
  Hash                File-এর cryptographic fingerprint
  Digital Signature   Publisher ও integrity যাচাইয়ের digital signature
  Windows Service     Background system component
  SCM                 Service Control Manager
  UAC                 User Account Control
  Event Log           Windows-এর ঘটনার রেকর্ড
  Event ID            নির্দিষ্ট Event-এর পরিচিতি নম্বর
  EDR                 Endpoint Detection and Response
  AppLocker           Windows Application Control Technology
  Publisher Rule      Publisher identity-ভিত্তিক execution rule
  Path Rule           File location-ভিত্তিক execution rule
  Hash Rule           File hash-ভিত্তিক execution rule
  Audit Only          Block না করে policy outcome log করা
  Enforce             Policy অনুযায়ী allow/block করা
  False Positive      ভুলভাবে suspicious বলা
  False Negative      Suspicious activity শনাক্ত না হওয়া
  Blind Spot          Monitoring coverage-এর সীমাবদ্ধতা
  Telemetry           System থেকে সংগৃহীত monitoring data
  Log Retention       কতদিন বা কতক্ষণ Log রাখা হবে
  Secure Boot         Trusted boot component যাচাইয়ের ব্যবস্থা
  TPM                 Trusted Platform Module

------------------------------------------------------------------------

# Recommended Official References

নিচের Microsoft documentation থেকে সংশ্লিষ্ট বিষয় আরও গভীরভাবে পড়তে
পারবেন।

1.  [Windows Process and Thread
    Functions](https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads)
2.  [Get-Process ---
    PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process)
3.  [Get-FileHash ---
    PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)
4.  [Get-AuthenticodeSignature ---
    PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-authenticodesignature)
5.  [Windows
    Services](https://learn.microsoft.com/en-us/windows/win32/services/services)
6.  [Windows Security
    Auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/basic-audit-policy-recommendations)
7.  [Event 4688 --- Process
    Creation](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688)
8.  [AppLocker
    Overview](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/applocker-overview)
9.  [AppLocker
    Rules](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/applocker/working-with-applocker-rules)
10. [App Control for
    Business](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/)

------------------------------------------------------------------------

## Final Learning Outcome

এই আটটি Lesson সম্পন্ন করার পর তুমি:

-   Windows Process ও Process Tree বিশ্লেষণ করতে পারবে।
-   PID ও Parent PID-এর সম্পর্ক বুঝতে পারবে।
-   Executable-এর Path, SHA-256 ও Digital Signature পরীক্ষা করতে পারবে।
-   Windows Service ও User Privilege বুঝতে পারবে।
-   Event Viewer ও Security Event ID বিশ্লেষণ করতে পারবে।
-   AppLocker-এর Rule ও Enforcement Mode বুঝতে পারবে।
-   Endpoint Monitoring-এর Blind Spot ও False Alert ব্যাখ্যা করতে পারবে।
-   একাধিক Evidence ব্যবহার করে একটি Basic Windows Endpoint Investigation
    Report তৈরি করতে পারবে।

**মনে রাখবে:** একটি ভালো Security Analyst শুধু Alert দেখে সিদ্ধান্ত নেয় না।
সে Evidence সংগ্রহ করে, Context যাচাই করে, Alternative Explanation
বিবেচনা করে এবং প্রমাণ যতটুকু সমর্থন করে ততটুকুই Conclusion দেয়।
