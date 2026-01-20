#6. Ispitivanje programskog rješenja

#**Ispitivanje komponenti**

##Ispitni slučaj 1 – Redovni slučaj

Funkcionalnost: Prijava računovođe putem OAuth 2.0 i odjava

Ulazni podaci:
OAuth 2.0 prijava (valjani Googleračun)

Očekivani rezultat:
Računovođa je uspješno prijavljen
Prikaz početne stranice za računovođu
Računovođa se uspješno odjavljuje

Dobiveni rezultat: Prolaz

Postupak provođenja ispitivanja:
Odabrati opciju „Prijava se s Auth2.0”
Autentificirati se putem OAuth 2.0 servisa, odabrati Google račun
Nakon prikaza početne stranice odabrati opciju "Odjava"

##Ispitni slučaj 2 – Redovni slučaj

Funkcionalnost: Odabir firme za unos podataka od strane radnika

Ulazni podaci:

Očekivani rezultat:
Radniku se nakon prijave prikazuje stranica s odabirom firme
Nakon odabira firme radniku se prikazuje odgovarajuća stranica (za tu firmu)

Dobiveni rezultat: Prolaz

Postupak provođenja ispitivanja:
Klikom na "Odaberi tvrtku" prikazuje se popis pripadajućih firmi
Radnik klikom bira firmu za koju želi unositi podatke
Radniku se prikazuje stranica s mogućnostima za odabranu firmu

##Ispitni slučaj 3 – Rubni slučaj

##Ispitni slučaj 4 – Rubni slučaj

##Ispitni slučaj 5 - Izazivanje pogreške

##Ispitni slučaj 6 - Nepostojeće funkcionalnosti

#**Ispitivanje sustava**