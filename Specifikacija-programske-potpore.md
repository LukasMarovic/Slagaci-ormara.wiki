# Dijagram obrazaca uporabe
![](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/use%20case%20diagram%20users.png)
### UC 1 - Registracija
* Glavni sudionik: Neregistrirani korisnik
* Cilj: Registracija korisnika
* Sudionici: Neregistrirani korisnik
* Preduvjet: Korisnik nije već registriran
* Opis osnovnog tijeka:
> 1. Korisnik pritisne gumb za registraciju
> 2. Korisnik unosi osobne podatke
> 3. Provjerava se jesu li podaci ispravni i unikatni
> 4. Korisnik postaje registriran
### UC 2 - Pretraživanje artikala označenih za dijeljenje
* Glavni sudionik: Neregistrirani i registrirani korisnik
* Cilj: Pretraživanje svih artikala koji su postavljeni za dijeljenje od strane drugih korisnika
* Sudionici: Neregistrirani i registrirani korisnik
* Preduvjet: 
* Opis osnovnog tijeka:
> 1. Prikaz svih artikala na početnoj stranici
### UC 3 - Pretraživanje po karakteristikama
* Glavni sudionik: Neregistrirani i registrirani korisnik
* Cilj: Pretraživanje svih artikala po zadanim kriterijima
* Sudionici: Neregistrirani i registrirani korisnik
* Preduvjet: 
* Opis osnovnog tijeka:
> 1. Unos kriterija za pretraživanje
> 2. Prikaz svih artikala koji zadovoljavaju kriterije
### UC 4 - Dodavanje ormara
* Glavni sudionik: Registrirani korisnik
* Cilj: Dodavanje novog virtualnog ormara na profil korisnika
* Sudionici: Registrirani korisnik
* Preduvjet: Korisnik je prijavljen
* Opis osnovnog tijeka:
> 1. Korisnik stisne gumb za dodaju novog ormara
> 2. Korisnik definira izgled ormara
> 3. Ormar se prikazuje korisniku
### UC 5 - Pregled ormara
* Glavni sudionik: Registrirani korisnik
* Cilj: Pregled ormara iz profila korisnika
* Sudionici: Registrirani korisnik
* Preduvjet: Korisnik je prijavljen, korisnik ima barem jedan ormar
* Opis osnovnog tijeka:
> 1. Korisnik stisne na željeni ormar
> 2. Korisniku se prikazuje ormar s svim njegovim artiklima
### UC 6 - Uklanjanje ormara
* Glavni sudionik: Registrirani korisnik
* Cilj: Brisanje ormara s profila korisnika
* Sudionici: Registrirani korisnik
* Preduvjet: Korisnik je prijavljen, korisnik ima barem jedan ormar
* Opis osnovnog tijeka:
> 1. Korisnik odabere ormar
> 2. Korisnik stisne gumb za brisanje ormara
> 3. Korisnik potvrđuje
> 4. Ormar nestaje s profila korisnika
### UC 7 - Prijava
* Glavni sudionik: Registrirani korisnik, oglašivač
* Cilj: Prijavljivanje korisnika na svoj profil
* Sudionici: Registrirani korisnik, oglašivač
* Preduvjet: Korisnik posjeduje profil
* Opis osnovnog tijeka:
> 1. Korisnik stišče na gumb prijave
> 2. Korisnik unosi podatke
> 3. Podaci se provjeravaju u bazi podataka
> 4. Ako ispravni, korisnik postaje prijavljen
### UC 8 - Dodavanje artikala u ormar
* Glavni sudionik: Registrirani korisnik
* Cilj: Dodavanje artikala u ormar korisnika
* Sudionici: Registrirani korisnik
* Preduvjet: Korisnik je prijavljen, korisnik ima barem jedan ormar
* Opis osnovnog tijeka:
> 1. Korisnik stišče gumb za dodavanje artikla
> 2. Korisnik unosi sve karakteristike artikla
> 3. Artikl dodan u ormar
### UC 9 - Uklanjanje artikla iz ormara
* Glavni sudionik: Registrirani korisnik
* Cilj: Uklanjanje artikla iz ormara korisnika
* Sudionici: Registrirani korisnik
* Preduvjet: Korisnik je prijavljen, korisnik ima barem jedan ormar i barem jedan artikl u njemu
* Opis osnovnog tijeka:
> 1. Korisnik stišče gumb za brisanje artikla
> 2. Korisnik potvrđuje da želi pobrisati artikl
> 3. Artikl nestaje iz ormara
### UC 10 - Dijeljenje artikla
* Glavni sudionik: Registrirani korisnik
* Cilj: Postavljanje korisnikovog artikla da bude vidljiv svim korisnicima
* Sudionici: Registrirani korisnik
* Preduvjet: Korisnik je prijavljen, korisnik ima barem jedan ormar i barem jedan artikl u njemu
* Opis osnovnog tijeka:
> 1. Korisnik stišče na artikl
> 2. Odabire opciju za dijeljenje artikla
> 3. Korisnik potvrđuje
> 4. Artikl postaje javan za gledanje
# Sekvencijski dijagrami
### Prijava registriranog korisnika
![Prijava registriranog korisnika](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/Prijava%20sekv.png)
### Dodavanje ormara
![Dodavanje ormara](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/Dodavanje%20ormara.png)