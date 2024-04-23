# Belépés

## LoginView és LoginViewModel tesztek

| Megadott adatok                                   | Elvárt viselkedés                            | Sikeres | Megjegyzés                                   | Lehetséges okok                    |
|---------------------------------------------------|----------------------------------------------|---------|----------------------------------------------|------------------------------------|
| email: admin.@gmail.com, jelszó: 123456_Ab        | Hibaüzenet: Hibás felhasználónév vagy jelszó | Nem     | Hibaüzenet: Unexpected character encountered | Frontend validáción átment a kérés |
| email: admin@gmail.com, jelszó: 123456_Ab         | Hibaüzenet: Hibás felhasználónév vagy jelszó | Igen    | -                                            | -                                  |
| email: "", jelszó: ""                             | Deaktiválva marad a "BELÉPÉS" gomb           | Igen    | -                                            | -                                  |
| email: admin@gmail.com, jelszó: ""                | Deaktiválva marad a "BELÉPÉS" gomb           | Igen    | -                                            | -                                  |
| email: admin.gmail.com, jelszó: 123456_Ab         | Hibaüzenet: Érvénytelen e-mail cím           | Igen    | -                                            | -                                  | 
| email: admin@petrik.hu, jelszó: petrikAdmin1234!_ | Sikeres bejelentkezés                        | Igen    | Regisztrált felhasználói adatok              | -                                  |
| email: admin@petrik.hu, jelszó: petrikAdmin1234!_ | Hibaüzenet: Error: -                         | Igen    | Kikapcsolt szerver esetén                    | -                                  |


# Kezdőlap

## MainWindow, MainViewModel, HomePage és HomeViewModel tesztek

| Megadott adatok                         | Elvárt viselkedés                                              | Sikeres | Megjegyzés            | Lehetséges okok |
|-----------------------------------------|----------------------------------------------------------------|---------|-----------------------|-----------------|
| Sikeres belépés                         | A kezdőoldal megfelelően jelenik meg                           | Igen    | -                     | -               |
| Admin belépés                           | Minden menüpont látszódik                                      | Igen    | -                     | -               |
| Menü gombok használata                  | A MainWindow frame tartalmát a megfelelő oldalra irányítja     | Igen    | -                     | -               |
| Egér a menüpontok neve és ikonja felett | Megfelelően reagál az egérre, a kiválasztott elem megjelenik   | Igen    | -                     | -               |
| HomePage tartalom                       | Responsive és görgethető                                       | Igen    | -                     | -               |
| Felhasználói avatar és név              | Sikeresen megjelenik a jobb felső sarokban                     | Igen    | -                     | -               |
| Start gomb                              | Megfelelően reagál az egér mozgására, megnyitja a GameWindow-t | Igen    | -                     | -               |
| Kilépés gomb                            | Sikeresen bezárja az ablakot és kilépteti a felhasználót       | Igen    | -                     | -               |
| Kilépés gomb (hiba esetén)              | A megfelelő tájékoztató ablakot nyitja meg                     | Igen    | -                     | -               |
| Ablak gombjai                           | Összecsukásra és nagyításra használt gombok funkcionálnak      | Igen    | -                     | -               |
| Ablak gombjai                           | Az X gomb funkciója megegyezik a kilépés gombéval              | Igen    | -                     | -               |
| Menüpontok		                      | A logo és a név megegyezik a gomb tartalmával                  | Igen    | Kivétel               | -               |
| Kérdések menüpont (kivétel)             | A logo és a név megegyezik a gomb tartalmával				   | Nem     | Javítva (2024.04.21.) | Elírás a kódban |

# Felhasználók

## UsersPage, ProfileWindow és UsersViewModel tesztek

| Megadott adatok                        | Elvárt viselkedés                                                 | Sikeres | Megjegyzés | Lehetséges okok |
|----------------------------------------|-------------------------------------------------------------------|---------|------------|-----------------|
| Felhasználók menüpont                  | UsersPage tartalmának megjelenése                                 | Igen    | -          | -               |
| Sikeres adatlekérés                    | Felhasználói adatok betöltődnek                                   | Igen    | -          | -               |
| Hibás adatkérés                        | Tájékoztató üzenet és üres oldal                                  | Igen    | -          | -               |
| Kártyák megjelenése                    | Material Design Toolkit kártyák helyes megjelenítése              | Igen    | -          | -               |
| Kártyák elrendezése                    | WrapPanel helyesen rendezi a kártyákat                            | Igen    | -          | -               |
| Reszponzív dizájn                      | Reszponzív oldal                                                  | Igen    | -          | -               |
| Avatar kijelölése                      | Nem szerinti avatar megjelenése a kártyákon                       | Igen    | -          | -               |
| ProfileWindow megnyitása               | Új ablak nyílik a kiválasztott felhasználó adataival              | Igen    | -          | -               |
| ProfileWindow bezárása                 | ProfileWindow bezárása után UsersPage tartalma frissül            | Igen    | -          | -               |
| Validáció a ProfileWindow-ban          | Üres mezők esetén figyelmeztetés                                  | Igen    | -          | -               |
| Mentés funkció                         | API kérés elküldése adatok kitöltése esetén                       | Igen    | -          | -               |
| Sikeres API válasz                     | Sikeres API kérés esetén tájékoztatás                             | Igen    | -          | -               |
| Hibás API válasz                       | Sikertelen API kérés esetén megfelelő hibaüzenet megjelenik       | Igen    | -          | -               |
| Admin jogosultság checkbox             | is_admin értékének megfelelő állapot inicializáláskor             | Igen    | -          | -               |
| Admin jogosultság checkbox             | A checkbox tartalma alapján frissül a felhasználó is_admin értéke | Igen    | -          | -               |
| Aktiválás/deaktiválás gomb             | User is_active állapotának megfelelő tartalom                     | Igen    | -          | -               |
| Message megjelenítése                  | Hiba esetén piros, sikeres esetén zöld üzenet megjelenése         | Igen    | -          | -               |
| ProfilWindow modalitás                 | ProfileWindow aktív állapotában a MainWindow nem használható      | Igen    | -          | -               |
| ProfilWindow gombok                    | Összecsukás és bezárás gombja megfelelően működik                 | Igen    | -          | -               |

# Témák

## TopicPage, TopicWindow és TopicViewModel tesztek

| Megadott adatok                   | Elvárt viselkedés                                          | Sikeres | Megjegyzés       | Lehetséges okok                   |
|-----------------------------------|------------------------------------------------------------|---------|------------------|-----------------------------------|
| Témák menüpont                    | TopicPage tartalmának sikeres betöltése                    | Igen    | -                | -                                 |
| Sikeres API kérés                 | Összes téma listázódik                                     | Igen    | -                | -                                 |
| Sikeres API kérés, üres tábla     | Tájékoztatás az üres tábláról                              | Igen    | -                | -                                 |
| Sikertelen kérés                  | Hibaüzenet                                                 | Igen    | -                | -                                 |
| Keresési mező használata          | A beírt témát mutatja                                      | Igen    | -                | -                                 |
| Keresési mező kiürítése           | Az összes téma betöltése                                   | Igen    | -                | -                                 |
| Keresési mező "placeholder"       | Keresési mezőben van alapértelmezett tájékoztatás | Nem    |   Nem tünteti fel, hogy mire kell keresni | Nem kezelt logika    |
| Nem létező téma keresése          | Megfelelő tájékoztatás                                     | Igen    | -                | -                                 |
| Egérmozgásra reagáló gombok       | Megfelelő reakció                                          | Igen    | -                | -                                 |
| Keresési gomb használata          | Aktiválja a keresést, a keresőmező tartalmát kinyeri       | Igen    | -                | -                                 |
| Új téma gomb                      | TopicWindow megnyílik, üres TopicName mezővel              | Igen    | -                | -                                 |
| TopicWindow api kérések           | Sikeres és sikertelen válaszok kezelése                    | Igen    | -                | -                                 |
| Téma név validáció                | Nem lehet üres, figyelmeztetés                             | Igen    | -                | -                                 |
| Üzenetek színe                    | Hiba esetén piros, tájékoztatás esetén zöld                | Igen    | -                | -                                 |
| Létező téma megadása              | Nem engedi a hozzáadást                                    | Nem     | Fejlesztés alatt | Nem kezelt kivétel                |
| Dupla téma nevek törlése (hiba)   | A másolatot engedi törölni                                 | Nem     | Fejlesztés alatt | Megtartja az eredeti azonosítóját |
| Törlés gomb állapota				| Törlés gomb disabled új téma felvételekor                  | Igen    | -                | -                                 |
| Téma választása a TopicPage-en    | Megfelelő téma adatokkal tölti be a TopicWindow-t          | Igen    | -                | -                                 |
| Téma módosítása                   | Sikeres API válasz esetén ment és tájékoztat               | Igen    | -                | -                                 |
| Téma módosítása                   | Sikertelen API válasz esetén tájékoztat            | Igen    | -                | -                                 |
| Törlés gomb (létező adat)         | Tájékoztat, ha nem lehet törölni                           | Igen    | -                | -                                 |
| Törlés gomb (sikeres törlés)      | Töröl és tájékoztat                                        | Igen    | -                | -                                 |
| TopicWindow modalitás             | Mainwindowra nem lehet kattintani                          | Igen    | -                | -                                 |
| TopicWindow gombok                | Összecsukás és bezárás megfelelő működése                  | Igen    | -                | -                                 |
| TopicWindow bezárása              | Frissíti az adatokat a TopicPage-en                        | Igen    | -                | -                                 |
| Keresés utáni TopicWindow bezárás | Keresési mezőben marad a téma és csak azt jeleníti meg     | Nem     | Fejlesztés alatt | Nem kezelt kivétel                |


# Kérdések

## QuestionPage, QuestionWindow és QuestionViewModel tesztek

| Megadott adatok             | Elvárt viselkedés                                 | Sikeres | Megjegyzés | Lehetséges okok |
|-----------------------------|---------------------------------------------------|---------|------------|-----------------|
| Kérdések menüpont           | QuestionPage tartalmának sikeres betöltése        | Igen    | -          | -               |
| Sikeres API kérés           | Összes kérdés listázódik                          | Igen    | -          | -               |
| Sikeres API kérés, üres tábla | Tájékoztatás az üres tábláról                     | Igen    | -          | -               |
| Sikertelen kérés            | Hibaüzenet                                        | Igen    | -          | -               |
| Keresési mező használata    | A beírt témához tartozó kérdést mutatja                           | Igen    | -          | -               |
| Keresési mező kiürítése     | Az összes kérdés betöltése                         | Igen    | -          | -               |
| Keresési mező "placeholder" | Keresési mezőben van alapértelmezett tájékoztatás | Nem    |   Nem tünteti fel, hogy mire kell keresni | Nem kezelt logika    |
| Nem létező téma keresése    | Megfelelő tájékoztatás                             | Igen    | -          | -               |
| Egérmozgásra reagáló gombok | Megfelelő reakció                                 | Igen    | -          | -               |
| Keresési gomb használata    | Aktiválja a keresést, a keresőmező tartalmát kinyeri | Igen   | -          | -               |
| Új kérdés gomb              | QuestionWindow megnyílik, üres mezőkkel | Nem  | A válaszok egy alapértelmezett nem üres értéket kapnak  | Fejlesztői mulasztás
| QuestionWindow api kérések  | Sikeres és sikertelen válaszok kezelése           | Igen    | -          | -               |
| Üzenetek színe                     | Hiba esetén piros, tájékoztatás esetén zöld            | Igen    | -                                        | -                     |
| Létező kérdés megadása             | Nem engedi a hozzáadást                                | Nem     | Fejlesztés alatt                         | Nem kezelt kivétel    |
| Törlés gomb állapota               | Törlés gomb disabled új kérdés felvételekor            | Nem     | Tájékoztat, hogy nem tud törölni         | Fejlesztői mulasztás  |
| Kérdés választása a QuestionPage-en| Megfelelő kérdés adatokkal tölti be a QuestionWindow-t | Igen    | -                                        | -                     |
| Kérdés módosítása                  | Sikeres API válasz esetén ment és tájékoztat            | Igen    | -                                        | -                     |
| Kérdés módosítása                  | Sikertelen API válasz esetén tájékoztat         | Igen    | -                                        | -                     |
| Törlés gomb (létező adat)          | Tájékoztat, ha nem lehet törölni                        | Igen    | -                                        | -                     |
| Törlés gomb (sikeres törlés)       | Töröl és tájékoztat                                     | Igen    | -                                        | -                     |
| QuestionWindow modalitás           | Mainwindowra nem lehet kattintani                       | Igen    | -                                        | -                     |
| QuestionWindow gombok              | Összecsukás és bezárás megfelelő működése               | Igen    | -                                        | -                     |
| QuestionWindow bezárása            | Frissíti az adatokat a QuestionPage-en                  | Igen    | -                                        | -                     |
| Keresés utáni QuestionWindow bezárás | Keresési mezőben marad a téma és a megfelelő kérdéseket jeleníti meg | Nem    | Fejlesztés alatt                         | Nem kezelt kivétel    |


# Ranglista

## RankPage és RankViewModel tesztek

| Megadott adatok                      | Elvárt viselkedés                                            | Sikeres | Megjegyzés | Lehetséges okok |
|--------------------------------------|--------------------------------------------------------------|---------|------------|-----------------|
| Sikeres API kérések                  | Betöltődik a ranglista                                       | Igen    | -          | -               |
| Hiba esetén                          | Tájékoztat                                                    | Igen    | -          | -               |
| A ranglista sorrendje csökkenő       | A ranglista helyezettjei helyes sorrendben jelennek meg      | Igen    | -          | -               |
| Az első 3 helyezett színe            | Az első három helyezett megfelelő színnel jelenik meg        | Igen    | -          | -               |
| A többi eredmény színe                | A többi eredmény megfelelő színnel jelenik meg                | Igen    | -          | -               |
| A megfelelő adatok látszódnak         | A rank objektumok adatai helyesen jelennek meg               | Igen    | -          | -               |
| Gombok reagálnak az egérmozgásra      | Gombok megfelelően reagálnak az egér mozgására                | Igen    | -          | -               |
| Frissítés gomb                        | Újra lekéri az adatokat és sorbarendezi                       | Igen    | -          | -               |
| Reset gomb, sikertelen kérés          | Tájékoztat a sikertelen kérésről                              | Igen    | -          | -               |
| Reset gomb, sikeres kérés             | Nullázza a pontszámokat az adatbázisban                       | Igen    | -          | -               |
| Az oldal reszponzív                   | Az oldal minden eszközön megfelelően jelenik meg              | Igen    | -          | -               |
| Reset gomb (2024.04.23.)   | A ranglista nullázása     | Nem     | Adatbázishiba: Hiba a "score" tulajdonság hozzárendelésénél, részletek a hibanaplóban. | Publikálás utáni probléma, nem kezelt null kivétel |


# Játék

## GameWindow és GameViewModel Tesztek

| Teszt eset megnevezése                    | Elvárt viselkedés                                         | Sikeres | Megjegyzés                          |Lehetséges okok                       |
|-------------------------------------------|-----------------------------------------------------------|---------|---------------------------------------|---------------------------------------|
| Sikeres adatfrissítés                     | A kérdések és témák sikeresen frissülnek                  | Igen    | -                                     | -                                     |
| Sikertelen adatfrissítés                  | Hibaüzenet jelenik meg adatfrissítési probléma esetén     | Igen    | Adatfrissítési hiba kezelése helyesen | Hálózati hiba, API hiba               |
| Játék indítása üres kérdéskészlettel      | Hibaüzenet jelenik meg, nem indul el a játék              | Igen    | Kérdések hiányának helyes kezelése    
| Játék indítása sikeresen                  | A játék elindul, a kérdések megjelenítése                 | Igen    | -                                     | -                                     |
| Kérdés megjelenítése                      | A jelenlegi kérdés megjelenik                             | Igen    | -                                     | -                                     |
| Válaszadás helyes válaszra                | A pontszám növekszik és zöld lesz a kiválasztott válasz                                    | Igen    | -                                     | -                                     |
| Válaszadás helytelen válaszra             | Helytelen válasz esetén zöldrer vált a helyes | Igen    | -                                     | -                                     |
| Időzítő elindul                           | A kérdéshez tartozó időzítő elindul                        | Igen    | -                                     | -                                     |
| Időzítő leállítása                        | Az időzítő leáll, ha a felhasználó válaszol               | Igen    | -                                     | -                                     |
| Idő lejárata                             | Idő lejárata után a következő kérdésre ugrás              | Igen    | -                                     | -                                     |
| Felező joker használata                   | Felező joker használatakor két helytelen válasz piros lesz és disabled | Igen    | -                                     | -                                     |
| Telefonos segítség használata             | Telefonos segítség megjelenítése                          | Igen    | -                                     | -                                     |
| Közönség segítség használata              | Közönség segítség eredményeinek megjelenítése             | Igen    | -                                     | -                                     |
| Pontszám frissítése a játék végén         | Pontszám frissítése a játék végén                         | Igen    | -                                     | -                                     |
| Új játék kezdése a játék végén            | Új játék kezdése lehetőség a játék végén                  | Igen    | -                                     | -                                     |
| Játék állapotának helyreállítása          | Játék állapotának helyreállítása kényszerített kilépés után | Igen   | -                                     | -                                     |
| Válaszok validálása                       | A válaszok helyességének ellenőrzése                      | Igen    | -                                     | -                                     |
| Válaszok aktiválása és inaktiválása       | Válaszok aktiválása/inaktiválása válaszadás után          | Igen    | -                                     | -                                     |
| Időzítő folytatása                        | Játék folytatása szünet után az időzítővel                | Igen    | -                                     | -                                     |
| Időzítő szüneteltetése                    | Játék szüneteltetése időzítővel                           | Igen    | -                                     | -                                     |
| Válasz színezésének változtatása          | A válasz helyességétől függően változik a háttérszíne     | Igen    | -                                     | -                                     |



# Api kérések

## QuizApiService tesztek

| Teszt eset megnevezése         | Elvárt viselkedés                                      | Sikeres | Megjegyzés                                        | Lehetséges okok                        |
|--------------------------------|--------------------------------------------------------|---------|---------------------------------------------------|----------------------------------------|
| Sikeres POST kérés             | Az adatokat sikeresen elküldi és megfelelő választ kap | Igen    | -                                                 | -                                      |
| Sikertelen POST kérés          | Megfelelő hibaüzenet megjelenítése                     | Igen    | Hiba kezelése helyesen történik                    | Hálózati hiba, szerveroldali probléma  |
| GET kérés visszaadja az adatokat | Sikeresen lekéri és deszerializálja az adatokat        | Igen    | -                                                 | -                                      |
| Sikertelen GET kérés           | Hibaüzenet megjelenítése sikertelen kérés esetén       | Igen    | A kapott hibaüzenet megfelelő                       | Hálózati hiba, szerveroldali probléma  |
| Sikeres PUT kérés              | Az adatokat sikeresen frissíti                         | Igen    | -                                                 | -                                      |
| Sikertelen PUT kérés           | Megfelelő hibaüzenet megjelenítése                     | Igen    | A válasz megfelelő hibakezelése                     | Adatformátum hiba, hálózati probléma   |
| Sikeres DELETE kérés           | Sikeresen törli az adatokat                            | Igen    | -                                                 | -                                      |
| Sikertelen DELETE kérés        | Hibaüzenet a törlés sikertelenségéről                  | Igen    | A kapott hibaüzenet pontos és releváns             | Hálózati hiba, jogosultsági probléma   |
| Token nélküli kérés            | Hibaüzenet a hitelesítés hiányáról                     | Igen    | A hitelesítés hiányának kezelése megfelelő         | Hiányzó vagy érvénytelen token         |
| Válasz deszerializálási hiba   | Deszerializálási hiba kezelése                         | Igen    | A JSON formátum hibáinak helyes kezelése           | Érvénytelen JSON válasz                |