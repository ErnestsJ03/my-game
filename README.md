# [Spēles nosaukums]

> **2D point-and-click piedzīvojums** par robotu, kurš iesprūdis vecā, futūristiskā vilcienā.

| Informācija | Detaļas |
|---|---|
| **Autors** | Ernests Timurs Jegorovs |
| **Klase** | 11.6. |
| **Programmēšanas valoda** | C++17 |
| **Žanrs** | 2D point-and-click piedzīvojums |

---

## Saturs

- [A. Spēles ideja](#a-spēles-ideja)
- [B. Spēles mērķis un noteikumi](#b-spēles-mērķis-un-noteikumi)
- [C. Vadība](#c-vadība)
- [D. Spēles objekti un mehānikas](#d-spēles-objekti-un-mehānikas)
- [E. Spēles ekrāna makets](#e-spēles-ekrāna-makets)
- [F. Tehniskais plāns C++](#f-tehniskais-plāns-c)
- [G. MVP un darba plāns](#g-mvp-un-darba-plāns)
- [H. Pārbaudes plāns](#h-pārbaudes-plāns)
- [I. Avoti](#i-avoti)

## A. Spēles ideja

### Koncepts

Galvenais tēls ir robots, kurš iesprūdis vecā vilcienā un cenšas no tā izkļūt. Lai sasniegtu mērķi, spēlētājam jāizpēta vagoni, jāatrod un jāizmanto priekšmeti, jāatrisina mīklas un jāsarunājas ar citiem vilcienā iesprūdušajiem robotiem.

### Iedvesmas avoti

| Spēle | Iedvesma |
|---|---|
| [Machinarium](https://amanita-design.net/games/machinarium.html) | Atmosfēra, industriālais stils, point-and-click vadība un mīklas. |
| [Cyberpunk 2077](https://www.cyberpunk.net/pl/en/) | Futūristiskais stils un robotu dizains. |
| [Little Nightmares](https://en.wikipedia.org/wiki/Little_Nightmares) | Baisā atmosfēra un telpu maiņa. |

### Spēles pasaule

Darbība notiek lielā, vecā, futūristiskā vilcienā, kas sastāv no vairākiem savienotiem vagoniem.

| Vieta | Apraksts |
|---|---|
| **Pasažieru vagons** | Sākuma vieta, kur robots pamostas. |
| **Restorāna vagons** | Kastes, paslēpti priekšmeti un mehānismi. |
| **Bagāžas vagons** | Šeit atrodas citi roboti, ar kuriem iespējams sarunāties. |
| **Tehniskais vagons** | Ierīces, vadi, slēdži un bojātas iekārtas. |
| **Vadības vagons** | Vilciena vadības sistēma un spēles noslēgums. |

## B. Spēles mērķis un noteikumi

### Galvenais mērķis

Spēlētājam jānokļūst līdz vilciena lokomotīvei un jāaptur vilciens, pirms tas sasniedz nezināmu galamērķi. Lai to paveiktu, jāizpēta vagoni, jāatrod nepieciešamie priekšmeti, jāatrisina mehāniskas un loģiskas mīklas un jāiegūst informācija no citiem robotiem.

Spēlē nebūs punktu sistēmas. Progress būs atkarīgs no atrisinātajām mīklām, iegūtajiem priekšmetiem un atbloķētajiem vagoniem.

### Spēles noteikumi

- Spēlētājs kontrolē galveno tēlu ar peli.
- Lai pārvietotos, spēlētājs noklikšķina uz vēlamās vietas.
- Noklikšķinot uz interaktīva objekta, robots pieiet pie tā un veic attiecīgo darbību.
- Priekšmetus var savākt, apskatīt un izmantot uz citiem objektiem.
- Pārvietošanās starp vagoniem notiek, izmantojot ekrāna malās esošās navigācijas bultas.
- Dažās vietās pārvietošanos ierobežo aizslēgtas durvis vai neatrisinātas mīklas.
- Ar noteiktiem NPC var sarunāties, noklikšķinot uz tiem.
- Spēles progress tiek saglabāts, un iepriekšējo vagonu stāvoklis nemainās, kad spēlētājs tos atstāj.

### Spēles cikls

1. Izpēti pašreizējo vagonu un apskati objektus.
2. Atrodi priekšmetus vai iegūsti tos no NPC, palīdzot viņiem.
3. Izmanto priekšmetus, lai atrisinātu mīklas un atbloķētu jaunus ceļus.
4. Pārvietojies uz citiem vagoniem un, ja nepieciešams, atgriezies iepriekšējos.
5. Turpini izpēti, līdz sasniedz spēles galveno mērķi.

| Rezultāts | Nosacījums |
|---|---|
| **Uzvara** | Spēlētājs sasniedz lokomotīvi un veiksmīgi aptur vilcienu. |
| **Zaudējums** | Tradicionāla zaudēšanas nosacījuma nav — spēlētājs var risināt mīklas tik ilgi, cik nepieciešams. |

## C. Vadība

| Darbība | Vadība | Rezultāts |
|---|---|---|
| Pārvietot tēlu | Kreisais klikšķis uz brīvas vietas | Robots aiziet uz izvēlēto vietu. |
| Mijiedarboties ar objektu | Kreisais klikšķis uz objekta | Robots pieiet pie objekta un mijiedarbojas ar to. |
| Apskatīt objektu | Klikšķis uz objekta | Parādās objekta tuvplāns vai apraksts. |
| Savākt priekšmetu | Klikšķis uz savācama priekšmeta | Priekšmets tiek ievietots inventārā. |
| Izmantot priekšmetu | Klikšķis uz inventāra priekšmeta, pēc tam uz objekta | Mēģina izmantot priekšmetu uz izvēlētā objekta. |
| Runāt ar NPC | Klikšķis uz NPC | Parādās dialoga burbulis. |
| Pāriet uz nākamo vagonu | Klikšķis uz labās navigācijas bultas | Tiek atvērts nākamais vagons. |
| Atgriezties iepriekšējā vagonā | Klikšķis uz kreisās navigācijas bultas | Tiek atvērts iepriekšējais vagons. |
| Atvērt inventāru | Klikšķis uz inventāra ikonas | Tiek parādīti savāktie priekšmeti. |
| Pauze | `Esc` | Tiek atvērta pauzes izvēlne. |

## D. Spēles objekti un mehānikas

### Spēles objekti

| Objekts | Nozīme | Mijiedarbība |
|---|---|---|
| **Atslēgas** | Atbloķē durvis un skapjus. | Savāc un izmanto atbilstošajās slēdzenēs. |
| **Mehānismi** | Atver ceļus un aktivizē ierīces. | Salabo vai aktivizē pareizā secībā. |
| **Priekšmeti** | Palīdz atrisināt mīklas. | Savāc inventārā un izmanto dažādos vagonos. |
| **NPC roboti** | Sniedz informāciju un norādes. | Sāc sarunu, lai iegūtu informāciju un virzītos uz priekšu. |
| **Durvis** | Savieno vilciena vagonus. | Dažas durvis ir aizslēgtas, un to atvēršanai jāatrisina mīkla. |
| **Vadības paneļi** | Kontrolē vilciena sistēmas. | Ievadi pareizo kombināciju vai aktivizē slēdžus. |

### Galvenās mehānikas

- **Pārvietošanās:** robots pārvietojas pa vidi, un spēlētājs kontrolē tā kustību.
- **Izpēte:** spēlētājs apskata objektus un atklāj paslēptus priekšmetus.
- **Inventārs:** savāktos priekšmetus var izmantot dažādās vietās un vagonos.
- **Mīklas:** mehāniskas, loģiskas un uz novērošanu balstītas mīklas.
- **Dialogi:** spēlētājs sarunājas ar citiem robotiem un iegūst norādes.

## E. Spēles ekrāna makets

Spēles skats būs 2D sānskata perspektīvā. Lielāko ekrāna daļu aizņems vagona vide, kurā spēlētājs varēs pārvietoties.

Plānotie ekrāna elementi:

- Robota tēls, kas pārvietojas pa grīdu.
- Vagons ar mēbelēm, durvīm un interaktīviem objektiem.
- Bultas ekrāna kreisajā un labajā malā pārvietošanai starp vagoniem.
- Inventāra josla ekrāna apakšā.
- Dialoga lodziņš sarunām ar NPC.
- Norādes par priekšmetiem un objektu mijiedarbību.

![Robota tēla makets](ROBOT.png)

## F. Tehniskais plāns C++

### Izstrādes tehnoloģijas

Spēle tiks programmēta **C++17**, neizmantojot gatavu spēļu dzinēju. Tiks veidota vienkāršota 2D spēles sistēma, kas nodrošinās loga izveidi, grafikas attēlošanu, peles un tastatūras ievadi, animācijas un spēles loģiku.

Grafikas attēlošanai un loga pārvaldībai tiks izmantotas operētājsistēmas vai zema līmeņa grafikas saskarnes. To precīza izvēle būs atkarīga no izstrādes datora un operētājsistēmas.

Mākslīgais intelekts tiks izmantots kā palīgs koda izstrādē, kļūdu meklēšanā un spēles mehāniku plānošanā.

### Plānotie mainīgie

| Mainīgais | Datu tips | Uzdevums |
|---|---|---|
| `playerX` | `float` | Robota horizontālā pozīcija. |
| `playerSpeed` | `float` | Robota pārvietošanās ātrums. |
| `currentRoom` | `int` | Pašreizējā vagona numurs. |
| `inventory` | `vector` | Spēlētāja savāktie priekšmeti. |
| `doorUnlocked` | `bool` | Norāda, vai konkrētās durvis ir atbloķētas. |
| `dialogueActive` | `bool` | Norāda, vai pašlaik tiek rādīts dialogs. |

### Plānotā programmas struktūra

| Fails | Atbildība |
|---|---|
| `main.cpp` | Programmas sākums un galvenais spēles cikls. |
| `Renderer.cpp` | Grafikas un objektu attēlošana. |
| `Input.cpp` | Tastatūras un peles vadība. |
| `Character.cpp` | Robota kustība un animācijas. |
| `Room.cpp` | Vagonu un to objektu pārvaldība. |
| `Inventory.cpp` | Priekšmetu savākšana un izmantošana. |
| `Puzzle.cpp` | Mīklu loģika. |
| `Dialogue.cpp` | NPC sarunas. |

## G. Minimālā spēlējamā versija (MVP) un darba plāns

### MVP funkcijas

Pirmajā spēlējamajā versijā paredzēts:

- Darbojošs spēles logs un 2D grafikas attēlošana.
- Viens kontrolējams robots ar staigāšanas animāciju.
- Vismaz trīs savienoti vilciena vagoni.
- Interaktīvi objekti un inventāra sistēma.
- Vismaz divas atrisināmas mīklas un viena NPC saruna.
- Sasniedzams spēles beigu punkts, kur robots aptur vilcienu.

### Izstrādes posmi

| Posms | Darbi | Rezultāts |
|---|---|---|
| **1. Spēles pamati** | Izveidot C++ spēles logu un galveno ciklu, 2D grafikas attēlošanu, peles un tastatūras ievadi un robota pārvietošanos. | Darbojas viens vagons ar kontrolējamu robotu. |
| **2. Izpēte un mijiedarbība** | Izveidot vairākus vagonus, pārvietošanos starp tiem, interaktīvus objektus, inventāru, priekšmetu izmantošanu un pirmās mīklas. | Spēlētājs var izpētīt vairākus vagonus un risināt mīklas. |
| **3. Dialogi un spēles pabeigšana** | Pievienot NPC un dialogus, pārējās mīklas, vilciena vadības telpu un spēles beigu nosacījumu; pārbaudīt spēli un izlabot kļūdas. | Spēle ir pabeidzama un pārbaudīta. |

## H. Pārbaudes plāns

| Situācija | Spēlētāja darbība | Sagaidāmais rezultāts |
|---|---|---|
| Robots atrodas vagona vidū. | Noklikšķina uz citas brīvas vietas. | Robots noiet līdz izvēlētajai vietai. |
| Ekrānā ir interaktīvs objekts. | Noklikšķina uz objekta. | Robots pieiet pie objekta un mijiedarbojas ar to. |
| Spēlētājs atrod savācamu priekšmetu. | Noklikšķina uz priekšmeta. | Priekšmets tiek pievienots inventāram. |
| Spēlētājam ir nepieciešamais priekšmets. | Izvēlas priekšmetu inventārā un noklikšķina uz atbilstošā objekta. | Priekšmets tiek izmantots, un mīkla tiek atrisināta. |
| Vagonā atrodas NPC robots. | Noklikšķina uz NPC. | Sākas dialogs, un parādās dialoga teksts. |
| Spēlētājs vēlas pāriet uz citu vagonu. | Noklikšķina uz navigācijas bultas. | Tiek atvērts blakus esošais vagons. |
| Spēlētājs atrisina pēdējo mīklu. | Noklikšķina uz vilciena vadības paneļa. | Tiek aktivizēta spēles beigu secība. |

## I. Avoti

### Iedvesmas spēles

- [Machinarium — Amanita Design](https://amanita-design.net/games/machinarium.html) — point-and-click vadība, priekšmetu izmantošana un loģiskās mīklas.
- [Little Nightmares](https://en.wikipedia.org/wiki/Little_Nightmares) — atmosfēra, vides dizains un vizuālā stāstniecība.
- **Rusty Lake** — noslēpumainas mīklas un mijiedarbība ar apkārtējo vidi.
- **Samorost 3 — Amanita Design** — neparasti tēli un radošas vides mīklas.
- [Cyberpunk 2077](https://www.cyberpunk.net/pl/en/) — futūristiska vide un tehnoloģiju dizains.

### Tehniskie avoti

- C++ dokumentācija — C++ programmēšanas valodas dokumentācija.
- GitHub Markdown dokumentācija — README faila noformēšana.
