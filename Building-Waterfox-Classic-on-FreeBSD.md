## Using [poudriere](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/ports-poudriere.html) to build non-maintained [www/waterfox](https://www.freshports.org/www/waterfox/) 56.2.14

As root, with a 13.0-CURRENT jail named _head_, 2019-09-05 (note, this routine was **invalidated** by subsequent changes to ports): 

1. `cd /usr/local/poudriere/ports/default`
2. `rm -r www/waterfox`
3. `svn checkout svn://svn.freebsd.org/ports/head/www/waterfox@480899 www/waterfox`
4. `echo 'USE_MOZILLA += -vpx' > www/waterfox/Makefile.local`
5. `sed -i '' 's/www\/waterfox/#\ www\/waterfox/' MOVED`
6. `grep 2018-09-29 MOVED`
7. `sed -i '' 's/56\.2\.3/56.2.14/; /PORTREVISION/d' www/waterfox/Makefile`
8. `make makesum -C www/waterfox`
9. **note** any vulnerability – refer to https://vuxml.freebsd.org/freebsd/pkg-waterfox.html
10. `make DISABLE_VULNERABILITIES=yes makesum -C www/waterfox`
11. `mkdir -p www/waterfox/files/setaside/`
12. `find www/waterfox/files \( -name "patch-config-baseconfig.mk" -or -name "patch-bug1384121" -or -name "patch-bug1393235" -or -name "patch-bug1395486" -or -name "patch-bug1433747" -or -name "patch-bug1447519" -or -name "patch-bug1453127" -or -name "patch-bug1466606" \) -exec mv {} www/waterfox/files/setaside/ \;`
13. `ls -hl www/waterfox/files/setaside/`
14. **note** the settting aside of patches
15. `wget --output-document=www/waterfox/files/patch-bug1575876 https://gist.github.com/grahamperrin/b8ac515b57a52a9aaa00d6ecf268fe81/raw/f8393c40d68f86365209ac3bf1eb4d4d802635bc/patch-bug1575876`
16. **patch** `/usr/local/poudriere/ports/default/Mk/bsd.gecko.mk` as shown at https://lists.freebsd.org/pipermail/freebsd-gecko/2019-April/009256.html
17. `poudriere bulk -C -j head www/waterfox`

### Additional patch

`patch-bug1575876`

- Mozilla bug [1575876 - Unbreak build on FreeBSD after libc++ changes](https://bugzilla.mozilla.org/show_bug.cgi?id=1575876)

### Patches set aside

`patch-config-baseconfig.mk`

- https://svnweb.freebsd.org/ports/head/www/waterfox/files/patch-config-baseconfig.mk?view=markup&pathrev=480899
- fails to apply cleanly (56.2.12)

`patch-bug1384121`

- fails to apply cleanly (56.2.14)

`patch-bug1393235`

- Mozilla bug [1393235 - Fix improper usages of string functions](https://bugzilla.mozilla.org/show_bug.cgi?id=1393235)
- https://svnweb.freebsd.org/ports/head/www/waterfox/files/patch-bug1393235?view=markup&pathrev=480899
- https://github.com/MrAlex94/Waterfox/commit/7ded5ffc4822557e04186eb1fb678fe43e99a53a (committed 2019-08-16)

`patch-bug1395486`

- Mozilla bug [1395486 - The .txt files are printed wrong](https://bugzilla.mozilla.org/show_bug.cgi?id=1395486)
- https://svnweb.freebsd.org/ports/head/www/waterfox/files/patch-bug1395486?view=markup&pathrev=480899
- https://github.com/MrAlex94/Waterfox/pull/777 (merged)

`patch-bug1433747`

- Mozilla bug [1433747 - --enable-rust-simd fails to build for -C target-cpu with AVX2](https://bugzilla.mozilla.org/show_bug.cgi?id=1433747)
- https://svnweb.freebsd.org/ports/head/www/waterfox/files/patch-bug1433747?view=markup&pathrev=480899
- bug 1433747 was mentioned at https://github.com/MrAlex94/Waterfox/pull/508#pullrequestreview-110134810 (2018-04-06)
- fails to apply cleanly (56.2.12) – I can't tell why, maybe https://github.com/MrAlex94/Waterfox/pull/1043 (merged) made this patch redundant.

`patch-bug1447519`

- Mozilla bug [1447519 - gfx.webrender.all could imply gfx.canvas.azure.accelerated:true on Linux](https://bugzilla.mozilla.org/show_bug.cgi?id=1447519)
- https://svnweb.freebsd.org/ports/head/www/waterfox/files/patch-bug1447519?view=markup&pathrev=480899
- fails to apply cleanly

`patch-bug1453127`

- intended to address vulnerability [CVE-2018-5156](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-5156)
- https://svnweb.freebsd.org/ports/head/www/waterfox/files/patch-bug1453127?view=markup&pathrev=480899
- set aside to prevent obscure crashing bug https://github.com/MrAlex94/Waterfox/issues/767

`patch-bug1466606`

- Mozilla bug [1466606 - Crash in mozilla::Maybe<T>::ref (from TrackBuffersManager::GetNextRandomAccessPoint)](https://bugzilla.mozilla.org/show_bug.cgi?id=1466606)
- https://svnweb.freebsd.org/ports/head/www/waterfox/files/patch-bug1466606?view=markup&pathrev=480899
- https://github.com/MrAlex94/Waterfox/commit/530933a750573b3bb2fa2f236b7a0376f0b411d6 and https://github.com/MrAlex94/Waterfox/commit/bc0a41faa1c62cb8daf29a12708a02478dd11330 (committed 2019-06-05)

## After installing

Under https://github.com/MrAlex94/Waterfox/blob/11a3012d04715ee371a1d1a5909871f6c26e1e69/modules/libpref/init/all.js#L30 there is no `#ifdef XP_UNIX` so be prepared to manually create user agent overrides (I use [Custom UserAgent String](https://addons.mozilla.org/addon/custom-user-agent-revived/)). 

## Special thanks

Jan Beich, maintainer of www/waterfox (56.0–56.2.3)