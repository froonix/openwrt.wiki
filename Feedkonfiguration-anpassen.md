Zitat aus der [Dokumentation](https://openwrt.org/docs/guide-developer/feeds):

```
src-git local_feed_name https://example.com/repo_name/something.git;branch_name
src-git local_feed_name https://example.com/repo_name/something.git^commit_hash
```

feeds.conf
==========
Diese Datei ist standardmäßig in `.gitignore` enthalten.

```bash
# Kopieren der Originalfeeds
cp -avi feeds.conf.default feeds.conf

# Anpassen der Feeds
# editor feeds.conf

# Änderungen einlesen
./scripts/feeds update -a
./scripts/feeds install -a

# (optional)
make menuconfig
```

Unbedingt darauf achten, dass es beim Feed-Update keine Fehlermeldung bezüglich nicht gefundener Commits bzw. Branches gibt! Andernfalls wird offenbar der Master-Branch genutzt und Änderungen an der Commit bzw. Branch ID werden ohne `./feeds clean` nicht mehr erkannt.