```bash
git fetch upstream
git checkout "fnx/host/<H>"
git merge "v19.07.<N>"

cp -avf .myconfig .config
make defconfig

./scripts/feeds update -a
./scripts/feeds install -a

make menuconfig # Update version!
./scripts/diffconfig.sh > .myconfig

make

git tag "v19.07.<N>-fnx+<H><R>"
git push && git push --tags
# Edit release at GitHub.
```