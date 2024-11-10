# Dijagram obrazaca uporabe
## Registracija i prijava
![Registracija i prijava](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/use%20case%20dijagrami/Registracija%20i%20prijava.png)

## Pretraživanje artikala
![Pretraživanje](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/use%20case%20dijagrami/Pretrazivanje.png)

## Dodavanje i brisanje ormara
![Dodavanje i brisanje](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/use%20case%20dijagrami/Dodavanje%20i%20brisanje.png)

## Pregled ormara
![Pregled ormara](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/use%20case%20dijagrami/Pregled.png)

## Oglašavanje
![Oglasavanje](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/use%20case%20dijagrami/Oglasavanje.png)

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

### UC 11 - Pregledavanje artikala
* Glavni sudionik: Neregistrirani korisnik, registrirani korisnik, oglašivač
* Cilj: Pregledati karakteristike artikla
* Sudionici: Neregistrirani korisnik, registrirani korisnik, oglašivač, baza podataka
* Preduvjet: /
* Opis osnovnog tijeka:
> 1. Korisnik stišče na artikl
> 2. Prikazuju se podaci o artiklu

### UC 12 - Definiranje strukture ormara
* Glavni sudionik: Registrirani korisnik
* Cilj: Definiranje raspodjele prostora u ormaru
* Sudionici: Registrirani korisnik, baza podataka
* Preduvjet: Korisnik je prijavljen, korisnik dodaje novi ormar
* Opis osnovnog tijeka:
> 1. Korisnik odabire lokacije koje će biti u ormaru
> 2. Kada je zadovoljan, korisnik pritišće Done gumb

### UC 13 - Mijenjanje strukture ormara
* Glavni sudionik: Registrirani korisnik
* Cilj: Mijenjaje raspodjele prostora u ormaru
* Sudionici: Registrirani korisnik, baza podataka
* Preduvjet: Korisnik je prijavljen, korisnik posjeduje barem jedan ormar
* Opis osnovnog tijeka:
> 1. Korisnik odabire gumb za izmjenu ormara
> 2. Korisnik odabire lokacije koje će biti u ormaru
> 3. Kada je zadovoljan, korisnik pritišće Done gumb

### UC 14 - Pretraživanje ormara
* Glavni sudionik: Registirani korisnik
* Cilj: Pretraživanje ormara korisnika za artikle
* Sudionici: Registrirani korisnik, baza podataka
* Preduvjet: Korisnik je prijavljen, korisnik posjeduje barem jedan ormar
* Opis osnovnog tijeka:
> 1. Korisnik odabire ormar
> 2. Korisnik upisuje riječi koje opisuju artikl kojeg traži
> 3. Traženi artikl se pokazuje korisniku

### UC 15 - Prijedlog odjevne kombinacije
* Glavni sudionik: Registrirani korisnik
* Cilj: Aplikacija korisniku predlaže odjevnu kombinaciju na temelju odabranog ormara te vremenskih uvjeta
* Sudionici: Registirani korisnik, baza podataka, weather API
* Preduvjet: Korisnik je prijavljen, korisnik posjeduje barem jedan ormar
* Opis osnovnog tijeka:
> 1. Korisnik odabire ormar
> 2. Korisnik pritišće gumb za prijedlog odjevne kombinacije
> 3. Aplikacija na temelju trenutnih vremenskih uvjeta korisniku pokazuje prikladnu odjevnu kombinaciju

### UC 16 - Definiranje karakteristika artikla
* Glavni sudionik: Registrirani korisnik, oglašivač
* Cilj: Definiranje karakteristika artikla
* Sudionici: Registrirani korisnik, oglašivač, baza podataka
* Preduvjet: Korisnik je prijavljen, korisnik posjeduje barem jedan artikl
* Opis osnovnog tijeka:
> 1. Korisnik definira karakteristike odabranog artikla
> 2. Jednom kada je gotov, korisnik pritišće Done gumb

### UC 17 - Oglašavanje artikala
* Glavni sudionik: Oglašivač
* Cilj: Staviti artikl za oglašivanje u galeriju oglašivača
* Sudionici: Oglašivač, baza podataka
* Preduvjet: Korisnik je prijavljen kao oglašivač
* Opis osnovnog tijeka:
> 1. Korisnik pritišće gumb za oglašavanje artikla
> 2. Korisnik definira sve potrebne karakteristike artikla
> 3. Korisnik označava da je završio definiranje artikla
> 4. Oglas je postavljen

### UC 18 - Brisanje oglasa
* Glavni sudionik: Oglašivač
* Cilj: Pobrisati oglas iz galerije oglašivača
* Sudionici: Oglašivač, baza podataka
* Preduvjet: Korisnik je prijavljen kao oglašivač, korisnik ima barem jedan oglas postavljen
* Opis osnovnog tijeka:
> 1. Korisnik odabire oglas
> 2. Korisnik pritišće gumb za brisanje oglasa
> 3. Oglas je pobrisan

### UC 19 - Pregled galerije artikala
* Glavni sudionik: Oglašivač
* Cilj: Pregled galerije postavljenih oglasa
* Sudionici: Oglašivač, baza podataka
* Preduvjet: Korisnik je prijavljen kao oglašivač
* Opis osnovnog tijeka:
> 1. Korisnik odabire galeriju na svom profilu
> 2. Galerija artikala se prikazuje korisniku

# Sekvencijski dijagrami
### Prijava registriranog korisnika
![Prijava registriranog korisnika](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/Prijava%20sekv.png)
### Dodavanje ormara
![Dodavanje ormara](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/Dodavanje%20ormara.png)