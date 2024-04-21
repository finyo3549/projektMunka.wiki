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
| Téma módosítása                   | Sikertelen API válasz esetén ment és tájékoztat            | Igen    | -                | -                                 |
| Törlés gomb (létező adat)         | Tájékoztat, ha nem lehet törölni                           | Igen    | -                | -                                 |
| Törlés gomb (sikeres törlés)      | Töröl és tájékoztat                                        | Igen    | -                | -                                 |
| TopicWindow modalitás             | Mainwindowra nem lehet kattintani                          | Igen    | -                | -                                 |
| TopicWindow gombok                | Összecsukás és bezárás megfelelő működése                  | Igen    | -                | -                                 |
| TopicWindow bezárása              | Frissíti az adatokat a TopicPage-en                        | Igen    | -                | -                                 |
| Keresés utáni TopicWindow bezárás | Keresési mezőben marad a téma és csak azt jeleníti meg     | Nem     | Fejlesztés alatt | Nem kezelt kivétel                |
