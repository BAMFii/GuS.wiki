                                 Welcome to the GuS wiki!



**VIZIUNE:**

   BAMFii isi propune sa dezvolte o aplicatie Web pentru oamenii pasionati de universul celebritatilor, care sa le permita sa isi etaleze cunostintele legate de o varietate de staruri.

**DESCRIERE:** 

   Aplicatia Web GuS (Guess the Star) ofera posibilitatea utilizatorilor de a juca quiz-uri, formate din mai multe intrebari unde trebuie sa ghiceasca numele unor celebritati, cu ajutorul imaginilor. Vor exista doua tipuri de utilizatori: autentificati si neautentificati. Cei autentificati vor beneficia de servicii suplimentare, precum un istoric propriu, adaugarea intr-un clasament si posibilitatea de a vorbi intr-un chat cu alti utilizatori. Atat utilizatorii autentificati, cat si cei neautentificati, vor putea vizualiza istoricul altor utilizatori.

**CERINTE**

   Avem 3 tipuri de utilizator: autentificat, neautentificat si administrator. 
Utilizatorul neautentificat poate accesa aplicatia si sa joace un quiz, format din mai multe intrebari. Poate de asemenea sa vizualizeze istoricul punctajelor pentru alti jucatori, mai putin al sau, precum si sa isi creeze un cont.
   Utilizatorul autentificat are in plus un profil in care este mentionat istoricul punctajelor sale.
Administratorul poate adauga noi quiz-uri sau categorii de quiz-uri, precum muzica, cinematografie, sport etc., precum si sa editeze sau sa stearga quiz-uri intregi sau doar anumite intrebari dintr-un quiz.
   Quiz-urile vor fi grupate dupa categorii. Fiecare intrebare dintr-un quiz va fi insotita de o poza a starului, dar si de detalii minimale despre acesta. Utilizatorul va avea la dispoztie variante de raspuns sau poate ghici pe litere, amintind de jocul “spanzuratoarea”, in functie de tipul de joc pe care il va alege. Pozele vor fi luate de pe Flickr, Instagram sau incarcate local de catre administrator. 
   Clasamentele vor putea fi facute publice atat prin HTML, cat si ca flux de stiri Atom, inclusiv in formatele CSV si JSON.

**LIMBAJE SI TEHNOLOGII**

 - Clientul va fi implementat folosind HTML, CSS, JavaScript (inclusiv tehnologia AJAX).
 - Serverul va fi implementat folosind limbajul PHP, va folosi Oracle API, precum si Flickr/Instagram API. Va utiliza si formatele ATOM, JSON si CSV pentru exportul clasamentelor.
 - Baza de date va fi de tip Oracle.
 - Se va folosi GitHub pentru versionarea codului sursa.

**ARHITECTURA**

![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpf1/v/t35.0-12/11158833_907775252597608_1981536784_o.jpg?oh=f5cd329bcffc157513f7a370d93e5767&oe=55397D51&__gda__=1429780481_2dc7cf3a8d2b936deb347b6164d8621c)

   Componentele principale sunt:
     - clientul
     - serverul aplicatiei
     - serverul de baze de date
 
   Clientul si serverul vor comunica prin protocolul HTTP.
   Serverul aplicatiei se va conecta la Flick/Instagram, de unde va prelua pozele pentru quiz-uri.
   Baza de date va contine tabele pentru utilizatori, punctajele lor, precum si structura quizurilor, cu tot cu poze.
![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpt1/v/t35.0-12/11179825_907772859264514_270702366_o.jpg?oh=9a456b0d947af4655510262c26ecf1d9&oe=553882F8&__gda__=1429752297_fc8ed5ee891b55f0bc2eeaf5a3b5704c)
   In momentul crearii quiz-urilor de catre administrator, se preiau pozele incarcate de pe calculatorul local sau prin Flickr/Instagram si quiz-ul se adauga in baza de date. In momentul in care un client va incepe un joc, intrebarile se vor extrage din baza de date si se vor afisa clientului.

   Functionalitatile oferite:
![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpf1/v/t35.0-12/11159392_952625798095112_704312017_o.jpg?oh=ab47cab11b476d7937c2aa48e8ad8f69&oe=553892E9&__gda__=1429762804_eedf08b05db8151da4202e99fc3d0314)

   Etape:
   - Creare documentatie.
   - Creare Front-end
   - Creare baza de date locala si popularea ei
   - Creare server
   - Crearea jocului si a functionalitatilor care depind de el
   - Creare API pentru aplicatie
   - Creare website de test pentru utilizarea API-ului aplicatiei

**Wireframe:**
![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpf1/v/t35.0-12/11183073_907815645926902_788248112_o.jpg?oh=1183b769bf4bdf3c37b84033ab4989e4&oe=553872BA&__gda__=1429761703_a099a40625340c5607a406d8e2ffa417)
![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpa1/v/t35.0-12/11167492_907816175926849_603750580_o.jpg?oh=41a70d5a1aeee572acbcd52f9f34f377&oe=5538926C&__gda__=1429762803_da9460593a4622ba4eff4d56f5b943d5)
![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpf1/v/t35.0-12/11072005_907816409260159_1862193637_o.jpg?oh=8f387a24a795a80f1c3c1d6e3db4f806&oe=55389F10&__gda__=1429761920_a73adfb32e9a4e3620fb671496c5c9db)
![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpf1/v/t35.0-12/11159025_907816555926811_319137372_o.jpg?oh=e8166e59f6e239f7ed1adfb8e2e544ea&oe=5538868D&__gda__=1429757008_b0c81c9645bbeddbfe0c29d83e085bcd)
![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xta1/v/t35.0-12/11144651_907816625926804_905142983_o.jpg?oh=3a9705b2921f510ae2cb4b681b5357eb&oe=553984D0&__gda__=1429827791_f19006c25844eab25fdcf8bf6b0b1058)
![](https://fbcdn-sphotos-h-a.akamaihd.net/hphotos-ak-xpa1/v/t35.0-12/11171445_907816689260131_1070486589_o.jpg?oh=55aaf957c344f1ff3a4953a6ac4db616&oe=55395BCB&__gda__=1429821675_00f63c5c7b3244c3b8bad1de96998951)



   