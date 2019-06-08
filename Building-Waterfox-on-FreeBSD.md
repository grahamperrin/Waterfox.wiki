## Using [poudriere](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/ports-poudriere.html) to build non-maintained [www/waterfox](https://www.freshports.org/www/waterfox/) 56.2.10.1

As root, with a 13.0-CURRENT jail named _head_: 

1. `cd /usr/local/poudriere/ports/default`
2. `rm -r www/waterfox`
3. `svn checkout svn://svn.freebsd.org/ports/head/www/waterfox@480899 www/waterfox`
4. `echo 'USE_MOZILLA += -vpx' > www/waterfox/Makefile.local`
5. `sed -i '' 's/www\/waterfox/#\ www\/waterfox/' MOVED`
6. `grep 2018-09-29 MOVED`
7. `sed -i '' 's/56\.2\.3/56.2.10.1/; /PORTREVISION/d' www/waterfox/Makefile`
8. `make makesum -C www/waterfox`
9. **note** any vulnerability – refer to https://vuxml.freebsd.org/freebsd/pkg-waterfox.html
10. `make DISABLE_VULNERABILITIES=yes makesum -C www/waterfox`
11. `mkdir -p www/waterfox/files/setaside/`
12. `find www/waterfox/files \( -name "patch-bug1395486" -or -name "patch-bug1447519" -or -name "patch-bug1453127" -or -name "patch-bug1466606" \) -exec mv {} www/waterfox/files/setaside/ \;`
13. `ls -hl www/waterfox/files/setaside/`
14. **note** the settting aside of patches
15. **patch** `/usr/local/poudriere/ports/default/Mk/bsd.gecko.mk` as shown at https://lists.freebsd.org/pipermail/freebsd-gecko/2019-April/009256.html
16. `poudriere bulk -C -j head www/waterfox`

### Patches set aside

`patch-bug1395486`

- Mozilla bug [1395486 - The .txt files are printed wrong](https://bugzilla.mozilla.org/show_bug.cgi?id=1395486)
- https://github.com/MrAlex94/Waterfox/pull/777 (merged)

`patch-bug1447519`

- Mozilla bug [1447519 - gfx.webrender.all could imply gfx.canvas.azure.accelerated:true on Linux](https://bugzilla.mozilla.org/show_bug.cgi?id=1447519)
- fails to apply cleanly

`patch-bug1453127`

- intended to address vulnerability [CVE-2018-5156](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-5156)
- set aside to prevent obscure crashing bug https://github.com/MrAlex94/Waterfox/issues/767

`patch-bug1466606`

- Mozilla bug [1466606 - Crash in mozilla::Maybe<T>::ref (from TrackBuffersManager::GetNextRandomAccessPoint)](https://bugzilla.mozilla.org/show_bug.cgi?id=1466606)
- https://github.com/MrAlex94/Waterfox/commit/530933a750573b3bb2fa2f236b7a0376f0b411d6 and https://github.com/MrAlex94/Waterfox/commit/bc0a41faa1c62cb8daf29a12708a02478dd11330 (committed 2019-06-05)

## After installing 56.2.10.1

Under https://github.com/MrAlex94/Waterfox/blob/3d735123dd028d1b306cfb0031a4099e3ed4f87f/modules/libpref/init/all.js#L30 there is no `#ifdef XP_UNIX` so be prepared to manually create user agent overrides. 

## Special thanks

Jan Beich, maintainer of www/waterfox (56.0–56.2.3)