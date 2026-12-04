# TBV Tagdíj – WordPress-bővítmény specifikáció

Tagdíjkezelő modul a Törökbálinti Vívóklub WordPress-oldalához.
Állapot: **tervezet, jóváhagyásra vár** · 2026-12-04

---

## 1. Összefoglaló a döntésekről

| # | Téma | Döntés |
|---|------|--------|
| 1 | Megoldás | Saját WordPress-bővítmény (`tbv-tagdij`) |
| 2 | Számlázó | Számlázz.hu **és** Billingo, beállításban választható |
| 3 | Online fizetés | OTP SimplePay (kártya, QVIK, Apple/Google Pay) |
| 4 | Díjak | Díjkategóriák + vívónként egyedi összeg (felülírás) |
| 5 | Kedvezmények | Fix Ft vagy %, összeadódnak, a díj nem lehet 0 alatt |
| 6 | Testvérkedvezmény | Egyetlen szabály: ha egy szülőhöz ≥2 aktív vívó tartozik, **mindegyik** megkapja |
| 7 | Díjmentes hónapok | Klubszinten (pl. júl–aug), vívónként felülírható |
| 8 | Megújuló fizetés | A szülő választ: automatikus kártyaterhelés **vagy** havi fizetési link |
| 9 | Átutalás | Díjbekérő a számlázóban → a számlázó bankösszekötése párosít → a bővítmény lekérdezi az állapotot. Tartalék: kézi jóváhagyás |
| 10 | Bizonylat típusa | Beállítható (számla / e-nyugta / nyugta + kérésre számla) – a könyvelő dönt |
| 11 | Email-ütemezés | 1-jén értesítés, 15-e határidő, 16-án 1. nógatás + lista az adminnak, 25-én 2. nógatás (másolat admin + edző). Minden állítható |
| 12 | Fiók | Szülői / felnőtt vívói fiók a WP-oldalon, jelszó vagy emailes belépőlink |
| 13 | Készpénz | Admin és edzők rögzíthetik mobilról, edzőnkénti pénzkezelési napló |
| 14 | Indulás | Excel/CSV import mintatáblázatból |
| 15 | Előrefizetés | Beállítható előrefizetési kedvezmény (pl. 5+ hónap −5%, szezon −10%) |
| 16 | Kód helye | `edeznaplo` repó, `tbv-tagdij/` mappa |

---

## 2. Szereplők és jogosultságok

| Szerepkör | WP-szerepkör | Mit tehet |
|-----------|--------------|-----------|
| Admin | `administrator` vagy `tbv_admin` | Mindent: tagok, díjak, kedvezmények, beállítások, jóváhagyások, listák, import |
| Edző | `tbv_edzo` | Vívók keresése, készpénz rögzítése, a saját csoportja nem fizetőinek listája, a nála lévő készpénz |
| Szülő / befizető | `tbv_befizeto` | Saját vívói, tartozások, fizetés, előrefizetés, mentett kártya, számlák |
| Szülő nélküli vívó (veterán, hobbi, felnőtt) | `tbv_befizeto` | Ugyanaz, mint a szülőnek: ő a saját maga befizetője |

**Kulcsgondolat:** a „befizető” egy általános fogalom. Lehet szülő több gyerekkel, vagy maga a felnőtt vívó. A testvérkedvezmény befizetőnként számít.

---

## 3. Adatmodell (saját adatbázistáblák)

```
befizeto (WP user)  1 ──< N  vivo
vivo                N >── 1  dijkategoria
vivo                1 ──< N  vivo_kedvezmeny >── 1 kedvezmeny
vivo                1 ──< N  dijtetel (havi)
befizetes           1 ──< N  befizetes_tetel >── 1 dijtetel
befizetes           1 ──  1  bizonylat (számlázóban)
```

| Tábla | Fő mezők |
|-------|----------|
| `tbv_vivo` | id, befizeto_user_id, név, születési dátum, díjkategória, **egyedi_dij** (null = kategória szerinti), csoport/edző, státusz (aktív/szünetel/kilépett), belépés dátuma, egyedi díjköteles hónapok (null = klubszintű), megjegyzés |
| `tbv_dijkategoria` | id, név (gyerek, felnőtt, veterán, hobbi, versenyző…), havidíj, aktív |
| `tbv_kedvezmeny` | id, név, típus (fix Ft / %), érték, fajta (testvér / egyedi / előrefizetési), feltétel (pl. min. hónapszám) |
| `tbv_vivo_kedvezmeny` | vivo_id, kedvezmeny_id, érvényesség kezdete–vége |
| `tbv_dijtetel` | id, vivo_id, év-hónap, alapdíj, kedvezmények összege, fizetendő, határidő, státusz (nyitott/fizetve/elengedve/sztornó), közleménykód |
| `tbv_befizetes` | id, befizeto_user_id, összeg, mód (kártya/QVIK/átutalás/készpénz), SimplePay-tranzakció, rögzítette (user), időpont, státusz |
| `tbv_befizetes_tetel` | befizetes_id, dijtetel_id, összeg (egy befizetés több hónapot és több vívót is fedezhet) |
| `tbv_bizonylat` | id, befizetes_id / dijtetel_id, rendszer (szamlazz/billingo), típus (díjbekérő/számla/nyugta), külső azonosító, PDF-link, fizetési állapot |
| `tbv_kartya_token` | befizeto_user_id, SimplePay-token(ek), lejárat, automatikus terhelés be/ki |
| `tbv_penzkezeles` | edző, átvett összeg, leadva az adminnak (dátum, összeg) |
| `tbv_email_naplo` | címzett, sablon, díjtétel, időpont, eredmény |

Beállítások (`wp_options`): díjmentes hónapok, határidő napja, email-ütemezés, sablonok, számlázó típusa + API-kulcs, SimplePay-adatok, bizonylattípus, előtag a közleménykódhoz (pl. `TBV`).

---

## 4. Díjszámítás

Egy vívó egy díjköteles hónapra:

```
alapdíj       = vivo.egyedi_dij ?? kategoria.havidij
kedvezmény    = Σ (fix összegek) + Σ (alapdíj × százalék)
                 – testvér: ha a befizetőnek ≥ 2 aktív vívója van ebben a hónapban
                 – egyedi: a vívóhoz rendelt, a hónapban érvényes kedvezmények
fizetendő     = max(0, alapdíj − kedvezmény)
```

- A százalékos kedvezmények mindig az **alapdíjból** számolnak, így nem számít a sorrend.
- **Előrefizetés:** a kiválasztott díjtételek összegére még egy előrefizetési kedvezmény jön (az elérhető legnagyobb, amelynek a hónapszám-feltétele teljesül).
- A díjtétel a létrehozásakor rögzíti az összegét. Későbbi díjváltozás csak az új hónapokra hat, az admin kézzel újraszámolhatja.
- **Díjköteles hónap:** a vívó egyedi beállítása, ha van, különben a klubszintű. Szüneteltetett és kilépett vívóhoz nem készül díjtétel.

---

## 5. Fizetési folyamatok

### 5.1 Online (kártya / QVIK / Apple Pay / Google Pay) – SimplePay
1. A szülő a fiókjában kiválasztja a díjtételeket (több vívó, több hónap, előrefizetés is), vagy az emailben kapott fizetési linkre kattint.
2. A bővítmény elindítja a SimplePay-tranzakciót, és átirányít a fizetőoldalra.
3. A SimplePay visszajelzése (IPN) után: díjtételek kifizetve → bizonylat a számlázóban → visszaigazoló email a befizetőnek, másolat az adminnak.

### 5.2 Automatikus kártyaterhelés (megújuló)
- A szülő az első fizetéskor engedélyezi a kártya mentését (SimplePay ismétlődő fizetés, tokenekkel).
- Minden díjköteles hónap 1-jén (beállítható) a rendszer terheli a díjtételt. Díjmentes hónapban nem terhel, szeptemberben automatikusan folytatja.
- Sikertelen terhelésnél email a szülőnek fizetési linkkel, a tétel nyitva marad, és a nógatás a szokásos módon megy.
- Ha a token lejár, vagy a szülő kikapcsolja az automatikus terhelést, havi fizetési linkes módra vált.

### 5.3 Átutalás
1. A díjtétel létrejöttekor (vagy ha a szülő az átutalást választja) **díjbekérő** készül a számlázóban egyedi azonosítóval. A közlemény és a bankszámlaszám az emailben is szerepel.
2. A szülő utal, a számlázó bankösszekötése párosítja az utalást a díjbekérővel.
3. A bővítmény óránként lekérdezi a nyitott díjbekérők állapotát (Számlázz.hu Agent API / Billingo API v3). Ha fizetve, akkor díjtétel kifizetve → végszámla vagy nyugta (a beállítás szerint) → email.
4. **Tartalék:** az admin egy kattintással kézzel is jóváhagyhatja (pl. ha rossz közleménnyel utaltak).

### 5.4 Készpénz (mobilról)
- Mobilra optimalizált oldal, csak adminnak és edzőnek: **vívó keresése → díjtétel(ek)/hónapok kiválasztása → összeg (előre kitöltve) → Mentés**.
- Mentéskor: kifizetett díjtételek → bizonylat → email a befizetőnek és az adminnak → az összeg bekerül az edző pénzkezelési naplójába.
- Az admin látja edzőnként, mennyi készpénzt vettek át és mennyit adtak le. A leadást egy gombbal rögzíti.
- Tévesen rögzített tétel sztornózható (ez naplózódik, és sztornóbizonylat készül).

---

## 6. Számlázó integráció

Egy közös interfész mögött két illesztés, amelyek között a beállításban lehet választani:

```
interface Szamlazo {
  dijbekero_letrehozasa(dijtetelek, befizeto)
  fizetesi_allapot(kulso_id)
  szamla_kiallitasa(befizetes)      // vagy végszámla a díjbekérőből
  nyugta_kiallitasa(befizetes)
  sztorno(bizonylat)
}
```

- **Számlázz.hu:** Agent API (XML), Agent-kulccsal.
- **Billingo:** REST API v3, API-kulccsal.
- A bizonylatot a számlázó küldi el a befizetőnek, és a PDF a szülő fiókjából is letölthető.
- Bizonylat típusa (könyvelővel egyeztetendő): számla / e-nyugta / alapból nyugta, kérésre számla. Áfakulcs vagy mentesség és a tétel megnevezése szintén beállítható.

> ⚠️ **Fejlesztés előtt ellenőrizendő:** a két API pontosan hogyan adja vissza a díjbekérő fizetési állapotát a bankösszekötés után. Ha valamelyik nem adja vissza megbízhatóan, a kézi jóváhagyás és egy banki CSV-import lesz a tartalék.

---

## 7. Értesítések és nógatás

Alapértelmezett ütemezés (az adminfelületen minden nap, címzett és szöveg módosítható, lépés hozzáadható vagy törölhető):

| Nap | Esemény | Címzett | Kinek szól |
|-----|---------|---------|-----------|
| 1. | Esedékes díj értesítő (összeg, fizetési link, utalási adatok) | befizető | minden díjköteles, akinek nyitott tétele van (automatikus terhelésnél: „terhelni fogjuk” szöveg) |
| 15. | **Fizetési határidő** | – | – |
| 16. | 1. nógatás | befizető | aki nem fizetett |
| 16. | **Nem fizetők listája** (név, vívók, hónapok, összeg, hány napja késik) | admin | – |
| 25. | 2. nógatás | befizető, másolat: admin + a vívó edzője | aki még mindig nem fizetett |

Eseményalapú emailek (azonnal):
- Sikeres befizetés (bármely módon) – befizető + admin
- Készpénzes befizetés rögzítve – befizető + admin (+ ki vette át)
- Sikertelen automatikus terhelés – befizető
- Lejáró mentett kártya – befizető
- Meghívó új fiókhoz (import után) – befizető

Sablonok helyőrzőkkel: `{nev}`, `{vivok}`, `{honapok}`, `{osszeg}`, `{hatarido}`, `{fizetesi_link}`, `{kozlemeny}`, `{bankszamla}`.

**Nem fizetők listája:** az adminfelületen mindig elérhető, szűrhető (hónap, csoport, edző, késés napjai), és CSV-be vagy Excelbe exportálható. Csak ha az admin bekapcsolja: egyedileg elengedhető vagy halasztható egy tétel, és ilyenkor nem megy nógatás.

**Kézbesítés:** SMTP-n vagy tranzakciós email-szolgáltatón keresztül (pl. Brevo, Mailgun), hogy az emailek ne kerüljenek a spambe. Ütemezés: valódi szerver-cron (a WP-Cron csak látogatáskor fut).

---

## 8. Felületek

### Admin (WP-admin → „Tagdíj” menü)
- **Áttekintő:** e havi bevétel, nyitott tartozások, nem fizetők száma, edzőknél lévő készpénz
- **Vívók / Befizetők:** lista, keresés, szerkesztés, vívó hozzárendelése befizetőhöz, kategória, egyedi díj, kedvezmények, díjköteles hónapok, státusz
- **Díjtételek:** havi nézet, kézi létrehozás, újraszámolás, elengedés, kézi jóváhagyás
- **Befizetések:** minden befizetés, szűrés mód szerint, bizonylatok, sztornó
- **Nem fizetők**
- **Készpénz:** edzőnkénti egyenleg, leadás rögzítése
- **Beállítások:** díjkategóriák, kedvezmények, díjmentes hónapok, határidő, email-ütemezés és sablonok, SimplePay, számlázó, bizonylattípus
- **Import:** CSV/Excel feltöltés mintatáblázattal, előnézettel és hibalistával

### Szülői fiók (rövidkód: `[tbv_fiokom]`)
- A vívóim és a havi díjuk (a kedvezmények bontásával)
- Nyitott tartozások → Fizetés
- **Előrefizetés:** hónapok kiválasztása vívónként, a kedvezmény azonnal látszik
- Fizetési mód: automatikus terhelés be/ki, mentett kártya
- Befizetések és bizonylatok letöltése
- Adataim (számlázási név és cím, email, telefon)

### Mobilos készpénzrögzítő (rövidkód: `[tbv_keszpenz]`, csak admin/edző)
Nagy gombok, egy képernyő, a kezdőképernyőre is kitehető.

---

## 9. Import

Mintatáblázat oszlopai: befizető neve, email, telefon, számlázási név/cím · vívó neve, születési dátum, kategória, egyedi díj, kedvezmények, csoport/edző, díjmentes hónapok eltérése · nyitott hátralék (hónap, összeg).
Feltöltés → előnézet és hibák → betöltés → meghívó emailek kiküldése (külön gombbal, hogy ne induljon el véletlenül).

---

## 10. Adatvédelem (GDPR) és biztonság

- Kiskorúak adatai: csak a szükséges adatokat tároljuk, és frissíteni kell az adatkezelési tájékoztatót.
- Kártyaadat **nem** kerül a WP-oldalra, csak a SimplePay-token.
- API-kulcsok a `wp-config.php`-ban vagy titkosítva tárolva.
- Minden pénzügyi művelet naplózva (ki, mikor, mit), a törlés helyett sztornó.
- Megőrzés: a pénzügyi bizonylatokat a számlázó őrzi. A kilépett tag adatai a beállított idő után anonimizálhatók.

---

## 11. Ütemterv (mérföldkövek)

| # | Mérföldkő | Tartalom |
|---|-----------|----------|
| M1 | Alapok | Bővítményváz, táblák, szerepkörök, vívók/befizetők/kategóriák/kedvezmények admin, díjszámítás + tesztek |
| M2 | Havi díjtételek + készpénz | Havi generálás (díjmentes hónapokkal), mobilos készpénzrögzítő, edzői pénzkezelés, visszaigazoló emailek |
| M3 | Értesítések | Email-ütemező, sablonok, nem fizetők listája + export |
| M4 | Szülői fiók | Belépés/belépőlink, áttekintés, előrefizetés kiválasztása |
| M5 | SimplePay | Kártya/QVIK fizetés, IPN, ismétlődő terhelés tokennel |
| M6 | Számlázó | Számlázz.hu + Billingo illesztés, díjbekérő, állapot-lekérdezés, számla/nyugta |
| M7 | Import + élesítés | CSV-import, tesztüzem néhány családdal, éles indulás |

Az M1–M3 után a rendszer már használható készpénzes és kézzel jóváhagyott utalásos befizetésekre, még az online fizetés előtt.

---

## 12. Nyitott kérdések (a fejlesztés közben is ráérnek)

1. Díjkategóriák neve és havidíja, a testvérkedvezmény értéke (Ft vagy %), egyéb kedvezmények
2. Számlázz.hu vagy Billingo – melyik lesz az első, amit élesítünk?
3. A könyvelő döntése: számla vagy nyugta, áfakezelés, tétel megnevezése
4. SimplePay-szerződés megvan-e már (kereskedői azonosító, ismétlődő fizetés engedélyezése)?
5. Csoportok/edzők listája – melyik vívó melyik edzőhöz tartozik (a 25-i másolathoz és az edzői listához)
6. Tárhely: PHP-verzió, van-e szerver-cron, milyen SMTP vagy email-szolgáltató
7. Mikor kezdődik a szezon (melyik hónapban indul az első díjtétel)?
