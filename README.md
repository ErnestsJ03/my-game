# my-game
[Spēles nosaukums]

Autors: Ernests Timurs Jegorovs
Klase: 11.6.
Programmēšanas valoda: C++
Žanrs: 2D Point-and-Click Adventure

A. Spēles ideja
Koncepts

 Galvenais tels robots cenšas izbegt no vilciena, kura iestredzis, lai izbegtu no ta viņam vajag pildit puzles sameklet vilciena kabinas priekšmetus, runat ar citiem vilcinā iestregusiem robotiem aks par pakalpojumu var iedot prieksmetu, kas palidz progreset beiags robtotam vajag 

Iedvesmas avoti
machinarium — (https://amanita-design.net/games/machinarium.html) — Sples atmosfēra, industriālisma stils, Point-and-Click kustība.
CyberPunk 2077 —(https://www.cyberpunk.net/pl/en/) — Speles stils, robotu dizains.
Little Nightmares —(https://en.wikipedia.org/wiki/Little_Nightmares) — Speles creepy atmosfera, istabu maiņu.

Speles pasaule 

Spēles darbība notiek lielā, vecā, futūristiskā vilcienā, kas sastāv no vairākiem savstarpēji savienotiem vagoniem.
Plānotās atrašanās vietas:

Pasažieru vagons — sākuma vieta, kur robots pamostas.
Restorana vagons — pilns ar kastēm, slēptiem priekšmetiem un mehānismiem.
Bagažas vagons — tajā atrodas cits roboti, ar kuriem iespējams sarunāties.
Tehniskais vagons — dažādas ierīces, vadi, slēdži un bojātas iekārtas.
Vadības vagons — pēdējā atrašanās vieta, kur atrodas vilciena vadības sistēma.

B. Spēles mērķis un noteikumi
Galvenais mērķis

Spēlētāja galvenais uzdevums ir nokļūt līdz vilciena lokomotīvei un apturēt vilcienu, pirms tas sasniedz nezināmu galamērķi.

Lai to izdarītu, spēlētājam ir jāizpēta vagoni, jāatrod nepieciešamie priekšmeti, jāatrisina mehāniskas un loģiskas mīklas un jāiegūst informācija, un pirekšmeti no citiem vilciena pasažieriem apmaiņā pret palīdzību.

Spēlei nebūs punktu sistēmas. Progress tiks noteikts pēc atrisinātajām mīklām, iegūtajiem priekšmetiem un atbloķētajiem vagoniem. (Chapters)
Spēles noteikumi
Spēlētājs kontrolē galveno tēlu, izmantojot peli.
Lai pārvietotos, spēlētājam jānoklikšķina uz vēlamās vietas ekrānā.
Noklikšķinot uz interaktīva objekta, tēls pieiet pie tā un veic attiecīgo darbību.
Priekšmetus var savākt, apskatīt un izmantot uz citiem objektiem.
Lai pārvietotos starp vilciena vagoniem, jāizmanto ekrāna malās esošās navigācijas bultas.
Dažās vietās pārvietošanās būs ierobežota ar aizslēgtām durvīm vai neatrisinātām mīklām.
Ar noteiktiem NPC var sarunāties, noklikšķinot uz tiem.
Spēles progress tiek saglabāts, un iepriekšējo vagonu stāvoklis nemainās, spēlētājam tos atstājot.

 Spēles cikls
Spēlētājs izpēta pašreizējo vagonu, noklikšķinot uz dažādiem objektiem.
Atrod priekšmetus, kā arī tos dabon no NPC apmaiņā pret palīdzību.
Izmanto priekšmetus, lai atrisinātu mīklas un atbloķētu jaunus ceļus.
Pārvietojas uz citiem vagoniem un vajadzības gadījumā atgriežas iepriekšējos.
Turpina izpēti, līdz sasniedz spēles galveno mērķi.

Uzvara: spēlētājs sasniedz lokomotīvi un veiksmīgi aptur vilcienu.

Zaudējums: spēlē nav paredzēta tradicionāla zaudēšanas sistēma. Spēlētājs var mēģināt risināt mīklas tik ilgi, cik nepieciešams.

C. Vadība	
Pārvietot tēlu	Kreisais peles klikšķis uz brīvas vietas	Robots aiziet uz izvēlēto vietu
Mijiedarboties ar objektu	Kreisais peles klikšķis uz objekta	Robots pieiet pie objekta un mijiedarbojas ar to
Apskatīt objektu	Klikšķis uz objekta	Parādās objekta tuvplāns vai apraksts
Savākt priekšmetu	Klikšķis uz savācama priekšmeta	Priekšmets tiek ievietots inventārā
Izmantot priekšmetu	Klikšķis uz inventāra priekšmeta un pēc tam uz objekta	Mēģina izmantot priekšmetu uz izvēlētā objekta
Runāt ar NPC	Klikšķis uz NPC	izlec dialoga burbulis.
Pāriet uz nākamo vagonu	Klikšķis uz labās navigācijas bultas	Tiek atvērts nākamais vagons
Atgriezties iepriekšējā vagonā	Klikšķis uz kreisās navigācijas bultas	Tiek atvērts iepriekšējais vagons
Atvērt inventāru	Klikšķis uz inventāra ikonas	Parādās savāktie priekšmeti
Pauze	Esc	Atver pauzes izvēlni


D. Spēles objekti un mehānikas
Atslēgas	Atbloķē durvis un skapjus	Var savākt un izmantot atbilstošās slēdzenēs
Mehānismi	Atver ceļus un aktivizē ierīces	Jāremontē vai jāaktivizē pareizā secībā
Priekšmeti	Palīdz atrisināt mīklas	Var savākt inventārā un izmantot citos vagonos
NPC roboti	Sniedz informāciju un norādes	Var uzsākt sarunu, kas palīdz progresēt
Durvis	Savieno vilciena vagonus	Dažas durvis ir aizslēgtas un prasa atrisināt mīklu
Vadības paneļi	Kontrolē vilciena sistēmas	Jāievada pareiza kombinācija vai jāaktivizē slēdži

Galvenās spēles mehānikas
Pārvietošanās: robots staigā pa vidi, un spēlētājs var kontrolēt tā kustību.
Izpēte: spēlētājs var apskatīt objektus un atklāt slēptus priekšmetus.
Inventārs: savāktos priekšmetus var izmantot dažādās vietās un vagonos.
Mīklas: mehāniskas, loģiskas un uz novērošanu balstītas mīklas.
Dialogi: spēlētājs var interactot ar citiem robotiem un iegūt norādes.


E. Spēles ekrāna makets
Spēles skats būs 2D sānskata perspektīvā. Lielāko ekrāna daļu aizņems vagona vide, kurā spēlētājs var pārvietoties.

Plānotie ekrāna elementi:

Robota tēls, kas atrodas uz grīdas un var staigāt.
Vagons ar mēbelēm, durvīm un interaktīviem objektiem.
Bultas ekrāna kreisajā un labajā malā pārvietošanai starp vagoniem.
Inventāra josla ekrāna apakšā.
Dialoga lodziņš, kas parādās, sarunājoties ar NPC.
Priekšmetu un objektu mijiedarbības norādes.
