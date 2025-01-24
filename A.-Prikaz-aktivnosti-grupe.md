# Dnevnik sastajanja
## 1. Sastanak
* Datum: 18. Listopada 2024.
* Prisustvovali: svi članovi
* Teme sastanka
> * raspodjela poslova
> * shvaćanje zadatka
## 2. Sastanak
* Datum: 24. Listopada 2024.
* Prisustvovali: Toni Bajan, Maja Miličević, Lara Šimić, Dražen Pešut, Filip Vrbanac, Patrik Kapetan
* Teme sastanka
> * Razrada ideje za početnu stranicu
## 3. Sastanak
* Datum: 30. Listopada 2024.
* Prisustvovali: svi članovi
* Teme sastanka
> * poboljšanje ideje za početni stranicu
## 4. Sastanak
* Datum: 3. Studenog 2024.
* Prisustvovali: Lara Šimić, Maja Miličević, Lukas Marović
* Teme sastanka
> * osmišljavanje baze podataka
## 5. Sastanak
* Datum: 4. Studenog 2024.
* Prisustvovali: svi članovi
* Teme sastanka
> * sklapanje svih dijelova u cjelinu
> * popravci završnih detalja
## 6. Sastanak
* Datum: 5. Siječnja 2025.
* Prisustvovali: Filip Vrbanac, Patrik Kapetan, Dražen Pešut 
* Teme sastanka
> * stranica za registriranog korisnika
## 7. Sastanak
* Datum: 9. Siječnja 2025.
* Prisustvovali: Lara Šimić, Lukas Marović, Toni Bajan, Filip Vrbanac, Maja Miličević
* Teme sastanka
> * općeniti dogovori za nastavak rada na projektu
## 8. Sastanak
* Datum: 12. Siječnja 2025.
* Prisustvovali: Lara Šimić, Lukas Marović, Toni Bajan, Filip Vrbanac, Dražen Pešut, Maja Miličević
* Teme sastanka
> * frontend pokazao što su napravili
> * razgovori o tome što još treba napraviti
## 9. Sastanak
* Datum: 13. Siječnja 2025.
* Prisustvovali: Dražen Pešut, Maja Miličević
* Teme sastanka
> * usklađivanje filtera za pretraživanje s bazom
## 10. Sastanak
* Datum: 21. Siječnja 2025.
* Prisustvovali: svi
* Teme sastanka
> * rješavanje problema na front-endu
> * rješavanje problema na back-endu
> * raspodjela ostatka posla


# Izvještaj rada članova
## Lukas Marović
Povezao back-end i front-end, deployao web aplikaciju na render, napravio wiki i doradio dokumentaciju, napravio workflowove za redeployment, dodao funkcionalnost za login/register i prikazivanje 8 nasumičnih artikala na backend, implementirao bazu u back-end. Dodao queryje za bazu kojom se koriste servisi i kontroleri. Dodao i podesio fetch requestove s front-enda na back-end radi komunikacije. Implementirao sessione za autentifikaciju.

## Toni Bajan
Detaljno proučio Spring Boot te napravio prvu inačicu koda za back-end na koju se kasnije nadograđivalo. Izrada Article i Ormar klase, postavljanje ArticleController-a, OrmarController-a i njihovih servisa. Implementirao bazu u back-end i prikazivanje 8 nasumičnih artikala

Rad na backendu. Stvaranje klase za svaku tablicu iz baze podataka, stvaranje servisa i kontrolera za skoro svaku klasu, uređivanje baze podataka da bolje podnosi edge caseove. Također sam napravio Scrapper klasu za povlačenje artikala odjeće i obuće sa interneta kako bi se dodali u bazu podataka, napravio UsersGenerator klasu koja generira 500 jedinstvenih korisnika, oglašivača i registriranih korisnika, također za popunjenje baze i napravio sam ClosetGenerator za stvaranje ormara za registrirane korisnike koji se također popune artiklima koji su dodani sa Scrapperom. Rad na testovima za Servise.


## Maja Miličević
Izrada baze u pgAdminu, izrada inicijalnih korisnika i oglašivača te njihovo dodavanje u bazu, osmišljavanje kategorije za pretraživanje, punjenje baze

Rad i popravci nad bazom podataka. Rjesavanje vecine dokumentacije i uređivanje wiki. Praćenje i bilježenje sastanaka. Ispravak ER dijagrama.  

## Lara Šimić
Osmišljavanje baze podataka, izrada baze u pgAdminu, izrada inicijalnih korisnika i oglašivača te njihovo dodavanje u bazu i osmišljavanje kategorije za pretraživanje. Praćenje rada i sastanaka. Rad na opisu projekta i ER dijagramima.

Rad na većini dokumentacije i uređivanje wiki. Popravak početne dokumentacije, Kreiranje dijagrama. 

## Dražen Pešut
Rad na front-endu: Izrada svih komponenti naslovne stranice osim advertiser i advertiser cards

Napravio stranicu za neregistriranog korisnika sve osim dijela za registricaju oglasivaca, stranica registriranog korisnika sve osim funkcionalnosti otvaranja ormara i dodavanja artikala, stranica za registriranog oglasivaca, stranica za rezultate pretrazivanje artikala, stranica za pregled oglasa od nekog oglasivaca pritiskom na logo.

## Filip Vrbanac
Rad na front-endu: Izrada advertiser i advertiser cards komponenta i stranice za login/register.

Na neregistriranoj stranici kreirao karticu za oglašivača. Na registriranoj stranici implementirao funkcionalnosti koje uključuju generiranje ormara, dodavanje artikala u ormare, pregled artikala unutar ormara te mogućnost izmjene postojećih artikala. Razvio stranice za login i registraciju korisnika.

## Patrik Kapetan
Dizajn stranice za neregistrirane korisnike i stranice za registraciju i login, dokumentacija za arhitekturu sustava

Dizajn stranica za registriranog korisnika, oglašivača, općenitu pretragu artikala, pretragu oglašivača i pretragu artikala pojedinog oglašivaca. Dizajn prikaza ormara i kartica za artikle unutar ormara. Dokumentacija dijagrama za dinamičko ponašanje aplikacije.