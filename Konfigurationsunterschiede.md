Alle Änderungen, die von der Standardkonfiguration abweichen:

```bash
./scripts/diffconfig.sh > .myconfig
```

Wenn man diese Ausgabe später wieder importieren möchte:

```bash
cp -avf .myconfig .config
make defconfig
```
