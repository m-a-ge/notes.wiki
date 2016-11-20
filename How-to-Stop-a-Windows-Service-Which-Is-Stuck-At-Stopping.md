Sometimes there is a need to restart a service and you execute the following command:
```cmd
net stop TermService
```
Tip: you can find out service name in `services.msc` console in its properties.
And you expect that the service will stop properly.

BUT, the service may stuck in 'stopping state' which prevent you to start again.

## Solution
To resolve this you should stop service process manually:
1. Open `cmd.exe` ( as Administrator (if you have to)
2. Execute the following command to find out PID of a process associated with the service:
```cmd
sc queryex servicename
```
3. Then we can kill the process by PID:
```cmd
taskkill /f /pid [PID]
```

After you kill the process you can try to start the service again:
```cmd
net start servicename
```