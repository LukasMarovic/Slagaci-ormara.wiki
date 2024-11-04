# Baza Podataka
## ER dijagram
![ER Dijagram](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/Virtualni%20ormar%20ER%20dijagram.png)
## Relacijski dijagram
![Relacijski dijagram](https://raw.githubusercontent.com/LukasMarovic/Slagaci-ormara/refs/heads/devdoc/Dokumentacija/Virtualni%20ormar%20Relacijski%20dijagram.png)
## Opis tablica
### Ormar
<table>
    <tr>
        <th>atribut</th>
        <th>tip</th>
    </tr>
    <tr>
        <td>sifOrmara</td>
        <td>INT</td>
    </tr>
    <tr>
        <td>nazivOrmara</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>sifKorisnika</td>
        <td>INT</td>
    </tr>
</table>

### Registrirani korisnik
<table>
    <tr>
        <th>atribut</th>
        <th>tip</th>
    </tr>
    <tr>
        <td>sifKorisnika</td>
        <td>INT</td>
    </tr>
    <tr>
        <td>imeKorisnika</td>
        <td>VARCHAR(20)</td>
    </tr>
    <tr>
        <td>geolokacija</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>email</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>lozinka</td>
        <td>VARCHAR(30)</td>
    </tr>
</table>

### Oglašivač
<table>
    <tr>
        <th>atribut</th>
        <th>tip</th>
    </tr>
    <tr>
        <td>sifOglasivaca</td>
        <td>INT</td>
    </tr>
    <tr>
        <td>imeOglasivaca</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>email</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>lozinka</td>
        <td>VARCHAR(30)</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
    </tr>
</table>

### Lokacija
<table>
    <tr>
        <th>atribut</th>
        <th>tip</th>
    </tr>
    <tr>
        <td>brojLokacije</td>
        <td>INT</td>
    </tr>
    <tr>
        <td>sifOrmara</td>
        <td>INT</td>
    </tr>
    <tr>
        <td>vrstaLokacije</td>
        <td>VARCHAR(20)</td>
    </tr>
    <tr>
        <td>sifArtikla</td>
        <td>INT</td>
    </tr>
</table>

### Artikl
<table>
    <tr>
        <th>atribut</th>
        <th>tip</th>
    </tr>
    <tr>
        <td>sifArtikla</td>
        <td>INT</td>
    </tr>
    <tr>
        <td>nazivArtikla</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>slikaArtikla</td>
        <td>BLOB</td>
    </tr>
    <tr>
        <td>opcaKategorija</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>kategorijaGodDoba</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>kategorijaLezernosti</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>glavnaBoja</td>
        <td>VARCHAR(20)</td>
    </tr>
    <tr>
        <td>sporednaBoja</td>
        <td>VARCHAR(20)</td>
    </tr>
    <tr>
        <td>stanjeArtikla</td>
        <td>VARCHAR(50)</td>
    </tr>
    <tr>
        <td>sifOglasivaca</td>
        <td>INT</td>
    </tr>
</table>

### Obuća
<table>
    <tr>
        <th>atribut</th>
        <th>tip</th>
    </tr>
    <tr>
        <td>sifArtikla</td>
        <td>INT</td>
    </tr>
    <tr>
        <td>kategorijaOtvorenosti</td>
        <td>VARCHAR(50)</td>
    </tr>
</table>

### Odjeća
<table>
    <tr>
        <th>atribut</th>
        <th>tip</th>
    </tr>
    <tr>
        <td>sifArtikla</td>
        <td>INT</td>
    </tr>
</table>