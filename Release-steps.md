# Agent + Server Release

- [ ] update hash modes of hashcat (see below)
- [ ] adjust version number of agent (initialize.py, README.md, changelog.md) 
- [ ] adjust agent release notes (changelog.md)
- [ ] release agent
- [ ] do agent ./build.sh and copy over to server into src/bin/
- [ ] update agent version in hashtopolis.sql and update script
- [ ] insert newest hashcat version (hashtopolis.sql)
- [ ] adjust update scripts (rename)
- [ ] adjust server release notes (changelog.md)
- [ ] rebuild doc pdfs, `pdflatex protocol.tex` and `pdflatex user-api.tex` (if needed)
- [ ] update src/inc/info.php to new version number
- [ ] release server
- [ ] docker release, see below
- [ ] communicate release

### Docker release
```
export version=v0.14.1

docker pull hashtopolis/backend:$version
docker tag hashtopolis/backend:$version hashtopolis/backend:latest
docker push hashtopolis/backend:latest

docker pull hashtopolis/frontend:$version
docker tag hashtopolis/frontend:$version hashtopolis/frontend:latest
docker push hashtopolis/frontend:latest
```


## Post Release

- [ ] add release commit to ci/HashtopolisTest.class.php
- [ ] clean up built entries on archive with wrong version numbers
- [ ] update the HEAD files of agent and server under the stable update track



### Hashcat Modes Diff

Take the sql entries and put into `dbmodes`. Take the hashcat wiki output and put it into `hcmodes`.

```
cat dbmodes | grep -Eo '\([0-9]+,' | tr -d '(,' > dbmodes.num
cat hcmodes | cut -d'|' -f 1 | tr -d ' ' | sort -n > hcmodes.num
comm -32 hcmodes.num dbmodes.num | tee diff
```

### Build, Tag and Push

```
cd server/
docker build -t hashtopolis/backend:latest -t hashtopolis/backend:<version> .
docker push hashtopolis/backend:latest
docker push hashtopolis/backend:<version>

cd web-ui/
docker build -t hashtopolis/frontend:latest -t hashtopolis/frontend:<version> .
docker push hashtopolis/frontend:latest
docker push hashtopolis/frontend:<version>
```

