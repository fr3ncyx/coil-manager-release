# coil-manager-release

Repository dedicata esclusivamente alla distribuzione degli aggiornamenti
automatici di [coil-manager](https://github.com/fr3ncyx/coil-manager).
Non contiene codice: solo questo README. Le nuove versioni si pubblicano
dalla sezione **Releases** di GitHub, non come commit.

## Come pubblicare una nuova release

1. Ogni release ha un tag nel formato `vX.Y.Z` (es. `v0.12.0`), che
   corrisponde alla versione buildata di coil-manager.
2. Gli asset da caricare nella Release (generati durante la build di
   coil-manager) sono sempre questi tre file:
   - l'installer Windows (`coil-manager_X.Y.Z_x64-setup.exe`)
   - la sua firma (`coil-manager_X.Y.Z_x64-setup.exe.sig`)
   - il manifest `latest.json`
3. L'app controlla da sola, a ogni avvio, se la release pubblicata qui e'
   piu' recente della versione installata, e propone di aggiornarla.

**Non caricare mai** la chiave privata di firma (tenuta solo in locale,
fuori da qualunque repository): chi la possiede potrebbe firmare un
aggiornamento falso che l'app installerebbe fidandosi.
