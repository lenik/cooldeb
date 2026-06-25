# cooldeb

**Debian packaging workflow** helpers: depends on **`apt-enh`**, **`bash-shlib`**, **`coolmake`**, **`debhelper`**, **`devscripts`**, **`dh-make`**, **`dput`**, **`gnupg`**, **`gnupg-agent`**, **`vcscmds`**.

## Notable behaviour (git)

- **`[trusted=yes]`** list entries, **deb.bodz.net:8100** host updates, **`udeb_filename`** restoration.
- Bash completion: **one command per file**; **`mktemp`** instead of **`tempfile`** (older CentOS).
- Makefile escaping fixes for generated **`Makefile.am`**.

## Links

- Homepage: `http://uni.bodz.net/packaging/cooldeb`
- VCS: `git://git.bodz.net/uni.git` (path `packaging/cooldeb`)
