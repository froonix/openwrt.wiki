Alle Änderungen, die von der Standardkonfiguration abweichen:

```bash
./scripts/diffconfig.sh > .myconfig
```

Wenn man diese Ausgabe später wieder importieren möchte:

```bash
cp -avf .myconfig .config
make defconfig
```

Der am Ende erscheinende Make-Fehler scheint normal zu sein. (Oder bekommt man den irgendwie weg?)