# Modules plan – High Noon Saloon

Plan modularnego kitu saloonu z Dzikiego Zachodu. Każdy moduł ma osobną tablicę referencyjną (PNG) w tym folderze, a `00_Overview.png` pokazuje złożony budynek i siatkę.

## Siatka modułowa (snapping UE5)

| Parametr | Wartość |
|---|---|
| Siatka bazowa | 0.5 m  (snap UE5 0.5 m; większe moduły 1 m) |
| Detale / grubości | 0.1 m  (snap UE5 0.1 m) |
| Ściana (moduł) | 2.0 m szer. x 3.0 m wys. x 0.2 m |
| Kondygnacja | 3.0 m + pas międzypiętrowy 0.5 m |
| Cokół / chodnik | 0.5 m (podłoga parteru = góra boardwalku) |
| Fałszywa fasada | 1.5 m boki, 2.0 m środek |
| Ganek / balkon | głębokość 2.0 m, słupy 3.0 m |
| Pivot modułu | lewy dolny przedni narożnik (0,0,0) |

## Lista modułów

| # | Moduł | Wymiary | Opis | Materiały | Osoba |
|---|---|---|---|---|---|
| 01 | SM_Wall_Plain_2x3 | 2 x 0.2 x 3 m | Ściana pełna: Podstawowy moduł ściany bocznej i tylnej z poziomego szalunku (clapboard). | Stare, zwietrzałe deski (drewno), miejscami łuszcząca się farba. | Maksu |
| 02 | SM_Wall_Window_2x3 | 2 x 0.3 x 3 m (otwór 1.0 x 1.5 m) | Ściana z oknem (parter): Ściana z oknem przesuwnym (sash) z obramowaniem i parapetem. | Deski szalunku, drewniana rama okna, szkło (brudne), farba. | Kajetan |
| 03 | SM_Wall_Door_2x3 | 2 x 0.28 x 3 m (otwór 1.0 x 2.25 m) | Ściana z drzwiami (bok/tył): Ściana z pojedynczymi drzwiami wejściowymi od tyłu lub z boku budynku. | Deski szalunku, drewniane drzwi z desek/płycin, metalowe zawiasy i klamka. | Kajetan |
| 04 | SM_Wall_Entrance_4x3 | 4 x 0.28 x 3 m (otwór 2.0 x 2.5 m) | Główne wejście do saloonu: Najważniejszy moduł fasady: szerokie wejście z wahadłowymi drzwiami (batwing) i podwójnymi drzwiami za nimi. | Lakierowane drewno, deski, mosiężne okucia, szkło w drzwiach. | Maksu |
| 05 | SM_Wall_Storefront_2x3 | 2 x 0.3 x 3 m (witryna 1.6 x 1.8 m) | Witryna sklepowa: Duże okno wystawowe parteru po obu stronach wejścia, z niskim panelem pod spodem. | Drewniana rama, szkło, deski, panel z desek pod witryną. | Kajetan |
| 06 | SM_Wall_Corner_3 | 0.25 x 0.25 x 3 m | Narożnik ściany: Listwa narożna zakrywająca łączenie dwóch ścian na rogu budynku. | Drewniane deski narożne, farba. | Maksu |
| 07 | SM_Wall_UpperWindow_2x3 | 2 x 0.3 x 3 m (otwór 0.8 x 1.5 m) | Okno piętra z okiennicami: Okno na piętrze (pokoje nad saloonem) z drewnianymi okiennicami po bokach. | Deski, drewniane okiennice z desek, rama okna, szkło. | Petr |
| 08 | SM_Wall_BalconyDoor_2x3 | 2 x 0.28 x 3 m (otwór 1.0 x 2.3 m) | Drzwi balkonowe piętra: Przeszklone drzwi z piętra na balkon nad gankiem. | Drewno, szkło, deski szalunku. | Petr |
| 09 | SM_Trim_FloorBand_2 | 2 x 0.38 x 0.5 m | Pas międzypiętrowy: Pozioma belka/gzyms oddzielający parter od piętra, maskuje łączenie modułów. | Malowane drewno, deska czołowa. | Kajetan |
| 10 | SM_FalseFront_Parapet_2x1.5 | 2 x 0.4 x 1.5 m | Fałszywa fasada (boki): Charakterystyczna 'false front' wystająca ponad dach, boczne segmenty. | Deski pionowe/poziome, daszek z deski na górze. | Petr |
| 11 | SM_FalseFront_Center_4x2 | 4 x 0.5 x 2 m | Fałszywa fasada (środek z gzymsem): Środkowa, podwyższona część fałszywej fasady z gzymsem i konsolami. | Malowane drewno, profilowany gzyms, konsole (brackets). | Petr |
| 12 | SM_Sign_Saloon_4x1 | 4 x 0.15 x 1 m | Szyld SALOON: Duża tablica z nazwą saloonu na fałszywej fasadzie. | Malowana deska, ramka z listew, napis (tekstura/decal). | Maksu |
| 13 | SM_Roof_Shingle_2x2 | 2 x 2 x 0.13 m | Dach z gontu: Kafel dachu za fałszywą fasadą, kładziony pod lekkim kątem. | Gont drewniany (shingles), deski poszycia. | Petr |
| 14 | SM_Roof_Eave_2 | 2 x 0.45 x 0.3 m | Okap dachu: Krawędź dachu z deską czołową (fascia) na tyle budynku. | Drewno, deska czołowa. | Kajetan |
| 15 | SM_Boardwalk_2x2 | 2 x 2 x 0.5 m | Chodnik z desek (boardwalk): Podniesiony drewniany chodnik przed saloonem, na wysokości podłogi (0.5 m). | Zniszczone deski, legary. | Daniel |
| 16 | SM_Porch_Post_3 | 0.2 x 0.2 x 3 m (+ zastrzały) | Słup ganku: Drewniany słup podpierający balkon/dach nad gankiem, z zastrzałami. | Ciosane drewno, metalowe łączniki. | Daniel |
| 17 | SM_Balcony_Floor_2x2 | 2 x 2 x 0.5 m | Podłoga balkonu / dach ganku: Płyta balkonu nad gankiem – od dołu dach ganku, od góry podłoga balkonu. | Deski, belki, deska czołowa. | Daniel |
| 18 | SM_Balcony_Railing_2x1 | 2 x 0.1 x 1 m | Balustrada balkonu: Drewniana balustrada z tralkami na krawędzi balkonu. | Drewno toczone/ciosane, farba. | Daniel |
| 19 | SM_Stairs_Boardwalk_2 | 2 x 0.6 x 0.5 m | Schodki na chodnik: Dwa stopnie z ulicy na podniesiony boardwalk przed wejściem. | Deski, belki boczne. | Daniel |
| 20 | SM_Foundation_2x0.5 | 2 x 0.3 x 0.5 m | Fundament / cokół: Cokół z kamienia pod ścianami, podnosi budynek na wysokość chodnika (0.5 m). | Kamień / stary mur, zaprawa. | Maksu |
