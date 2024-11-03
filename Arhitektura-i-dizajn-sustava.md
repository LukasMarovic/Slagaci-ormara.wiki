# Baza Podataka
(dodaj sliku)
## Opis tablica
### Registrirani korisnik
* šifraKorisnika (primarni ključ)
* imeKorisnika
* prezimeKorisnika
* geolokacija
* E-mail adresa (sekundarni ključ)
* Šifra

### Oglašivač
* šifraOglašivača (primarni ključ)
* imeOglašivača
* E-mail adresa (sekundarni ključ)
* Šifra

### Ormar
* šifraOrmara (primarni ključ)
* imeOrmara
* strukturaOrmara

### Artikl
* šifraArtikla (primarni ključ)
* nazivArtikla
* slikaArtikla
* općaKategorija
* kategorijaGodišnjegDoba
* kategorijaLežernosti
* glavnaBoja
* sporednaBoja
* stanjeArtikla

### Odjeća
* šifraArtikla (primarni ključ)

### Obuća
* šifraArtikla (primarni ključ)
* kategorijaOtvorenosti

### NalaziSeU
* šifraOrmara (primarni ključ)
* šifraArtikla (primarni ključ)
* lokacijaUOrmaru

### Posjeduje
* šifraOrmara (primarni ključ)
* šifraKorisnika

### Objavljuje
* šifraArtikla (primarni ključ)
* šifraOglašivača