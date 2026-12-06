# Lab 7 — CLI dojo
Student: Ashkeyev LKazhymurat · Started: 22:45  · Finished: 23:49

| # | Challenge | Command | Time |
|---|-----------|---------|------|
| 1 | Print the full path of the current folder | cd | 21:43 |
| 2 | Create C:\dojo\a\b\c with one command | mkdir C:\dojo\a\b\c | 21:44 |
| 3 | Write today's date into C:\dojo\info.txt | date /t > C:\dojo\info.txt | 21:44 |
| 4 | Append computer name and print file | echo %COMPUTERNAME% >> C:\dojo\info.txt & type C:\dojo\info.txt | 21:44 |
| 5 | Home folder and computer name from env vars | echo %USERPROFILE% %COMPUTERNAME% | 21:51 |
| 6 | List .exe in C:\Windows\System32 starting with net | dir C:\Windows\System32\net*.exe | 21:52 |
| 7 | Count .dll files in System32 | dir /b C:\Windows\System32\*.dll \| find /c /v "" | 21:52 |
| 8 | Show IPv4 and Default Gateway lines | ipconfig \| findstr /i "IPv4 Default Gateway" | 21:52 |
| 9 | Show MAC address | getmac | 21:52 |
| 10 | Ping default gateway twice | ping -n 2 10.0.2.15 | 21:53 |
| 11 | IP of ubuntu.com and answering DNS server | nslookup ubuntu.com | 21:53 |
| 12 | Route to 8.8.8.8 without name lookups | tracert -d 8.8.8.8 | 21:53 |
| 13 | PID listening on port 135 | netstat -ano \| findstr :135 | 21:53 |
| 14 | PID to program name | tasklist /fi "PID eq 576" | 21:54 |
| 15 | Start Notepad then kill by image name | start notepad / taskkill /im notepad.exe /f | 21:54 |
| 16 | svchost.exe with services inside | tasklist /svc /fi "IMAGENAME eq svchost.exe" | 21:55 |
| 17 | Files in C:\Windows\Logs (and below) changed in last 7 days | forfiles /p "C:\Windows\Logs" /s /d -7 | 21:55 |
| 18 | Last boot time (Admin) | systeminfo \| findstr /i "Boot Time" | 21:55 |
| 19 | Mirror C:\dojo to C:\dojo-copy, skip *.txt, log file | robocopy C:\dojo C:\dojo-copy /MIR /XF *.txt /LOG:C:\dojo\robocopy.log | 21:56 |
| 20 | Verify protected system files without repair (Admin) | sfc /verifyonly | 21:56 |

## Read the help
- 17: forfiles /? — `/d -7` selects files modified within the last 7 days (`-n` days).
- 19: robocopy /? — `/MIR` mirrors a directory tree, `/XF` excludes matching files, `/LOG:` writes output to a log file.

## Five hardest
evidence/output-for-five-hardest.txt — output of challenges 7, 13, 17, 18, 19.

## What did not work the first time
19th tasks didn't run. turns out i ran the cmd without administrator permissions

## AI use
none
