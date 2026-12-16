# CI kontrollimine

## Eesm\u00e4rk

Kontrollida GitHub Actionsi automaatse kontrollimise toimimist ning selgitada v\u00e4lja, milliseid programmis esinevaid vigu suudab CI tuvastada.

## Katsete tulemused

| Katse | Oodatav tulemus | Tegelik tulemus (n\u00e4idis) | Selgitus |
|---|---|---|---|
| Korrektne programm | CI \u00f5nnestub | \u2705 Success | Programm ja automaattestid t\u00f6\u00f6tavad korrektselt. |
| S\u00fcntaksiviga | CI eba\u00f5nnestub | \u274c Failure | Python ei suuda vigase s\u00fcntaksiga koodi k\u00e4ivitada. |
| K\u00e4itusaegne viga | CI eba\u00f5nnestub | \u274c Failure | Programmi testimise k\u00e4igus tekib erind, n\u00e4iteks nulliga jagamine. |
| Loogikaviga | CI eba\u00f5nnestub, kui test kontrollib vigast loogikat | \u274c Failure / \u2705 Success | Programm t\u00f6\u00f6tab, kuid annab vale tulemuse. Viga tuvastatakse ainult vastava testi olemasolul. |

## J\u00e4reldus

GitHub Actions v\u00f5imaldab automaatselt kontrollida programmi korrektsust p\u00e4rast muudatuste saatmist kaugrepositooriumisse.

CI suudab tuvastada s\u00fcntaksivigu ja testimise k\u00e4igus ilmnevaid k\u00e4itusaegseid vigu. Loogikavigade tuvastamine s\u00f5ltub aga automaattestide olemasolust ja kvaliteedist.

CI edukas l\u00e4bimine ei t\u00e4henda tingimata, et programm on vigadeta.