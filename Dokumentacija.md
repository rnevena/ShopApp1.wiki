![Untitled](https://user-images.githubusercontent.com/112506874/187508820-47d2ee2a-e355-4d2c-ad23-306af41d9b31.png)

projekat simulira web prodavnicu za odeću.

# funkcionalnosti:
1. code first pristup rada sa bazom podataka
2. pretraga sa paginacijom
3. registracija korisnika
4. login korisnika upotrebom jwt-a
5. korišćen fluent validator za proveru podataka za endpoint-ove
6. upotreba odgovarajućih statusnih kodova
7. granulacija privilegija na osnovu svakog korisnika pojedinačno
8. zapis slučajeva korišćenja u bazu
9. slanje mejla pri registraciji korisnika
10. kreiranje, izmena, brisanje proizvoda sa upload-om slike
11. kreiranje, izmena, brisanje kategorija
12. kreiranje, izmena, brisanje materijala
13. kreiranje, izmena, brisanje korisnika
14. pravljenje porudžbine 

# privilegije:

anonimni korisnici:
1. registracija
2. pregled svih kategorija 
3. pregled proizvoda jedne kategorije (u slučaju da se izabere roditeljska kategorija biće prikazani svi proizvodi koji sadrže njene podkategorije)
4. pregled svih materijala
5. pregled proizvoda jednog materijala

autorizovani korisnici:
sve što i anonimni osim registracije, pored toga:
1. pravljenje porudžbine
2. pregled sopstvenih porudžbina

administratori:
1. kreiranje, izmena, brisanje proizvoda sa upload-om slike
2. kreiranje, izmena, brisanje kategorija
3. kreiranje, izmena, brisanje materijala
4. kreiranje, izmena, brisanje korisnika
5. pregled svih porudžbina
6. pregled use case logova
7. izmena dozvoljenih use case-ova na nivou korisnika
