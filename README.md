# gabbroad-es

Tartalék kiszolgáló a **GabbRoad Spain** alkalmazás licencellenőrzéséhez.

Az app elsőként a saját tárhelyet kérdezi
(`https://gabbroad.t7hungary.eu/es/`), és **csak annak kiesésekor** fordul ide.
A két hely tartalmának mindig egyeznie kell — ezért a feltöltés egyetlen
parancsból megy: `npm run feltoltes`.

## Mi van itt

| fájl | mi ez |
|---|---|
| `revocation.json` | **aláírt** tiltólista (ECDSA P-256 / SHA-256, IEEE-P1363). A lista `sorszam` mezője monoton nő; az app nem fogad el kisebbet, mint amit már látott, így egy régi lista visszajátszásával nem lehet feltámasztani egy visszavont licencet. |

## Mi NINCS itt, és miért

Az eszközönkénti **kulcsfájlok** (`kulcsok/<AZONOSÍTÓ>.json`) **szándékosan
nem** kerülnek ide. Ez a repó nyilvános, és egy nyilvános repóban a fájlnevek
listázhatók — azzal a teljes ügyfélkör eszközazonosítója kigyűjthető lenne. A
saját tárhelyen a könyvtár nem listázható (`Options -Indexes`), ott ez nem áll
fenn.

Amit ezzel elveszítünk: ha a tárhely kiesik, addig **új eszközt nem lehet
aktiválni**. Amit megtartunk: a már aktivált eszközök tovább dolgoznak, mert a
kötelező online ellenőrzés óráját már az itteni, aláírt tiltólista sikeres
letöltése is előreviszi.

## Ami itt nincs és soha nem is lesz

Aktiváló kód, mesterkulcs, ügyfélnév, e-mail cím. Az aktiváló kódok a kiadó
gép helyi naplójában maradnak.
