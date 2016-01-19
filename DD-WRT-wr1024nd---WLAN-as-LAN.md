Kromě vypnutí WAN Connection (->disabled) a nastavení WAN portu jako VLAN na té stránce, je potřeba ještě otevřít SSH <sup>**1**</sup> a poslat příkazy:
```bash
swconfig dev switch0 vlan 1 set ports '0 1 2 3 4 5t' 
stopservice lan
startservice lan
```

zobrazení informací:
`swconfig dev switch0 vlan 1 show`


***
1) Přes Command ve web interface set vlan nešel.