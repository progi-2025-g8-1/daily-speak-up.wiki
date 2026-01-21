## Dnevnik sastanaka

 rbr. | Datum        | Opis                  
------|--------------|-----------------------
 1    |  9.10.2025.  | [1. tjedni sastanak](https://github.com/progi-2025-g8-1/daily-speak-up/issues/24)
 2    | 16.10.2025.  | [2. tjedni sastanak](https://github.com/progi-2025-g8-1/daily-speak-up/issues/23)
 3    | 23.10.2025.  | [3. tjedni sastanak](https://github.com/progi-2025-g8-1/daily-speak-up/issues/30)
 4    |  5.11.2025.  | [4. Tjedni sastanak](https://github.com/progi-2025-g8-1/daily-speak-up/issues/66)
 5    | 12.11.2025.  | [5. Tjedni sastanak](https://github.com/progi-2025-g8-1/daily-speak-up/issues/72)
 6    | 11.12.2025.  | [6. Tjedni sastanak](https://github.com/progi-2025-g8-1/daily-speak-up/issues/92)
 7    | 22.12.2025.  | [7. Tjedni sastanak](https://github.com/progi-2025-g8-1/daily-speak-up/issues/106)
 8    |   8.1.2026.  | [8. Tjedni sastanak](https://github.com/progi-2025-g8-1/daily-speak-up/issues/119)

## Plan rada

| Tjedan | Aktivnost na projektu | Angažirani članovi |
|:------:|----------------------|-------------------|
| **2.** | • Uspostava komunikacije među članovima tima<br>• Uspostava GitHub repozitorija | Emil Popović, Kristijan Bilanović, Mate Jakovljev, Matej Jurašić, Lara Brečić, Lara Desnica, Nika Valić |
| **3.** | • Definiranje funkcijskih i nefunkcijskih zahtjeva<br>• Razrada UML dijagrama<br>• Dizajniranje aplikacije | Emil Popović, Kristijan Bilanović, Mate Jakovljev, Matej Jurašić, Lara Brečić, Lara Desnica, Nika Valić |
| **4.** | • Rad na bazi podataka<br>• Razrada dijagrama baze podataka<br>• Dokumentacija<br>• Funkcionalni login<br>• Onboarding | Mate Jakovljev, Lara Desnica, Nika Valić, Emil Popović, Matej Jurašić, Kristijan Bilanović, Lara Brečić |
| **5.** | • Integracija Gemini API-ja<br>• SuperTokens protokol<br>• Dokumentacija<br>• Deployment | Mate Jakovljev, Emil Popović, Matej Jurašić, Lara Desnica, Nika Valić |
| **6.** | • Dokumentacija<br>• Home page | Lara Brečić, Kristijan Bilanović, Emil Popović, Matej Jurašić, Lara Desnica, Nika Valić |
| **7.** | • Email sustav<br>• S3 wrapper<br>• Pokretanje govora | Emil Popović, Matej Jurašić, Kristijan Bilanović, Lara Brečić|
| **10.** | • Snimanje videa<br>• Sustav prijateljstva | Emil Popović, Kristijan Bilanović, Mate Jakovljev, Matej Jurašić, Lara Brečić, Lara Desnica, Nika Valić |
| **11.** | • Završni radovi na backendu<br>• Završni radovi na frontendu | Emil Popović, Kristijan Bilanović, Mate Jakovljev, Matej Jurašić, Lara Brečić, Lara Desnica, Nika Valić |
| **12.** | • Testiranje<br>• Dokumentacija | Emil Popović, Lara Desnica, Nika Valić |

## Tablica aktivnosti

## Dijagram pregleda promjena
 
## Kjučni izazovi i rješenja

### 1. Migracija s Auth0 na SuperTokens

Auth0 je originalno izabran kao autentifikacijska usluga koju ćemo koristiti zbog jednostavnosti i toga što je *hosted*. To znači da Auth0 upravlja svom infrastrukturom potrebnom za auntentifikaciju korisnika. Tako se postiže sustav u kojem DailySpeakUp (DSU) ne obavlja autentifikaciju interno na aplikacijskom poslužitelju, a osobni podaci korisnika nisu spremljeni na "našoj" infrastrukturi. U takvom se sustavu korisnik prijavljuje tako da ga frontend preusmjerava na stranicu za prijavu koju kontrolira Auth0, te vraća korisniku (frontendu) token korisnika. Taj token klijent onda može poslati poslužitelju koji iz njega dekodira podatke o korisniku.

Tijekom kontinuiranog korištenja aplikacije te u produkciji, takav je sustav jednostavan i elegantan. Problemi počinju tijekom lokalnog razvoja, kada je potrebno kreirati novog korisnika na strani DSU.

DSU je dizajniran tako da netom poslije registracije (prve prijave), autentifikacijski sustav mora poslati zahtjev s podacima o upravo registriranom korisniku na `/users/register` endpoint kako bi bio dodan u bazu podataka. Tu nastaje problem jer backend poslužitelj DSU nije inicijator te interakcije - autentifikacijski sustav (tada Auth0) šalje zahtjev DSU aplikacijskom poslužitelju.

Budući da se ne radi o produkcijskom poslužitelju, već o računalu programera, DSU backend nije dostupan izvan lokalne mreže (tj. u praksi se može koristiti jedino na `localhost`). To znači da nije moguće testirati kreiranje korisnika u lokalnom orkuženju, nego je potrebno sve promjene testirati isključivo u testnom okruženju poslužitelja.

Drugi problem kod Auth0 tijekom razvoja je to što je vrlo nezgrapno svakom programeru omogućiti njegovo osobno razvojno okruženje u autentifikacijskom sustavu. Tako bi svi programeri morali koristiti istu autentifikacijsku bazu korisnika što bi brzo dovelo do kolizija i općeg kaosa tijekom razvoja.

Zbog toga smo odlučili odustati od Auth0 te umjesto njega koristiti SuperTokens (ST). ST je vrlo sličan Auth0, ali ga je potrebno samostalno posluživati kroz Docker. To nam omogućuje da autentifikacijski poslužitelj imamo na istom stroju koji poslužuje i DSU, što znači da uvijek mogu komunicirati preko lokalne ili Docker mreže. Također, budući da je ST *self hosted*, mi mu moramo omogućiti pristup bazi podataka. ST koristi PostgreSQL, tako da može dijeliti bazu s ostatkom DSU. Za razliku od Auth0 okruženja, lako je svakom programeru omogućiti vlastitu bazu podataka. U ovom slučaju svatko dobiva svoju granu Neon baze.

SuperTokens nam daje više kontrole nad autentifikacijom i više fleksibilnosti tijekom razvoja, tako da nije bilo teško odlučiti se ići u ovakvu migraciju.