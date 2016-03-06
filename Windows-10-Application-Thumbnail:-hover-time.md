If you want to change time after taskbar shows window's thumbnails

```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\Advanced]
"ExtendedUIHoverTime"=dword:000005dc
```

000005dc is wroted 1500 in HEX. It's mean, task bar waits 1500ms to show.