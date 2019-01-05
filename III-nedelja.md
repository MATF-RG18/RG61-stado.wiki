# Report posle treće nedelje rada na projektu
* - Dodata funkcionalnost za zagrađivanje ovaca ✔️ Funkcija kojom prvo pokušavamo da iscrtamo graničnu liniju zagrađene površine, funkcija koja posle uspešnog iscrtavanja granice proverava eventualno nove zagrađene delove površine i ažurira podatke o njima (za čije potrebe je implementiran novi tip strukture SURFACE u kojoj čuvamo podatke o koordinatama pravougaonog pripadajućeg dela zagrađene površine) i ukupnom procentu zagrađene površine terena(_napomena_: Kada se definiše neophodan procenat zagrađene površine za pobedu u zavisnosti od broja ovaca, biće i dorađena ova funkcija da takođe svaki put pri dodavanju površine ispita da li je igrač pobedio). Time, kada se još malo doradi na preciznosti ovih funkcija, uz definisano merenje vremena u igri imamo gotovu logiku same igre.

   - Izmenjen je položaj kamere, tako da ona sad gleda u objekat koji iscrtava (za sada valjak koji će kasnije možda biti zamenjem nečim reprezentativnijim) i ako se objekat mnogo udalji po z-osi, onda se i ona kreće za njim na nekoj distanci. Ne dopada mi se izgled scene koji se dobije kada je iscrtavajući objekat na nekom od bočnih krajeva terena(duž x-ose), tako da ću još morati da radim na položaju kamere tako da i dalje zavisi od položaja objekta koji iscrtava graničnu liniju, ali ne da gleda baš direktno u njega.

   - Sasvim neočekivano za ovu nedelju. Usled problema kojih sam imala pri implementaciji funkcije zatvaranja, privremeno sam pravila pauzu u radu na tom delu projekta i umesto toga sam geometrijski modelirala ovcu van samog projekta i posle je ubacila u samu igru. Implementirane su tako da zauzimaju približno istu zapreminu kao što su zauzimale kugle da bi i na njih bila primenljiva identična funkcija za detekciju kolizije (čija je implementacija ostala za nostalgične i koja se može aktivirati izborom odgovarajuće opcije iz komandne linije). Implementirano je i njeno kretanje('skakutanje') koje ću morati malo da popravim da bi bilo frekventnije i izgledalo uverljivije. :) 

* Plan za narednu nedelju:

Kao što je već navedeno, popravljanje preciznosti funkcionalnosti za zatvaranje ovaca i rad na položaju kamere. Nadam se da ću stići da uvedem i merenje vremena. Definitivno ću morati da prilagodim brzinu kretanja iscrtavajućeg objekta.

Trenutno stanje programa:
![](https://github.com/MATF-RG18/RG61-stado/blob/master/PrintScreens/Printscreen_3a.png)

Željeni ishod igre :)
![](https://github.com/MATF-RG18/RG61-stado/blob/master/PrintScreens/Printscreen_3d.png)

![](https://github.com/MATF-RG18/RG61-stado/blob/master/PrintScreens/Printscreen_3b.png)
![](https://github.com/MATF-RG18/RG61-stado/blob/master/PrintScreens/Printscreen_3c.png)