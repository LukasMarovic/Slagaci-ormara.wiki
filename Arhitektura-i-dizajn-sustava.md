# Baza Podataka
## ER dijagram
![ER Dijagram](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/Virtualni%20ormar%20ER%20dijagram.png)
## Relacijski dijagram
![Relacijski dijagram](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/Virtualni%20ormar%20Relacijski%20dijagram.png)
## Opis tablica
### Registrirani korisnik
* sifKorisnika (primarni ključ)
* imeKorisnika
* geolokacija
* email (sekundarni ključ)
* lozinka

### Oglašivač
* sifOglasivaca (primarni ključ)
* imeOglasivaca
* email (sekundarni ključ)
* lozinka
* logo

### Ormar
* sifOrmara (primarni ključ)
* nazivOrmara

### Lokacija
* sifOrmara (primarni ključ)
* brojLokacije (primarni ključ)
* vrstaLokacije

### Artikl
* sifArtikla (primarni ključ)
* nazivArtikla
* slikaArtikla
* opcaKategorija
* kategorijaGodDoba
* kategorijaLezernosti
* glavnaBoja
* sporednaBoja
* stanjeArtikla

### Odjeća
* sifArtikla (primarni ključ)

### Obuća
* sifArtikla (primarni ključ)
* kategorijaOtvorenosti

### NalaziSeU
* sifOrmara (primarni ključ)
* sifArtikla (primarni ključ)
* brojLokacije

### Posjeduje
* sifOrmara (primarni ključ)
* sifKorisnika

### Objavljuje
* sifArtikla (primarni ključ)
* sifOglašivača

### ImaLokaciju
* sifOrmara (primarni ključ)
* brojLokacije (primarni ključ)