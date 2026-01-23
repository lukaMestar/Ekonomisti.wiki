# Dnevnik sastajanja

## 1. sastanak
* Datum: 26. listopada 2025.
* Prisustvovali: L. Salopek, Š. Čović, L. Meštrović, I. Lovrinović, V. Ivanković, N. Mišić
* Teme sastanka:
  * Uspostavljena WhatsApp grupa i Discord server za komunikaciju tima.
  * Podijeljene uloge unutar tima; I. Lovrinović i V. Ivanković zaduženi za backend, N. Mišić za bazu podataka, Š. Čović, L. Meštrović i L. Salopek za frontend.

## 2. sastanak
* Datum: 2. studenoga 2025.
* Prisustvovali: L. Salopek, L. Meštrović, V. Ivanković, N. Mišić
* Teme sastanka:
  * Definiran ER model baze podataka s tablicama za korisnike, klijente i račune.  
  * Odabrani razvojni alati (VS Code, Eclipse)
  * Izrađeni primarni obrasci uporabe

## 3. sastanak
* Datum: 14. studenog 2025.
* Prisustvovali: L. Salopek, N. Mišić, L. Meštrović, V. Ivanković, Š. Čović, I. Lovrinović
* Teme sastanka:
  * Implementiran osnovni layout aplikacije s funkcionalnim navigacijskim izbornikom.

## 4. sastanak
* Datum: 7. prosinca 2025.
* Prisustvovali: L. Salopek, Š. Čović, I. Lovrinović, V. Ivanković, N. Mišić
* Teme sastanka:  
  * Povezana frontend komponenta za dodavanje klijenata s backend servisom
  * Konfiguriran docker-compose.local.yml za automatsko podizanje PostgreSQL baze podataka

## 5. sastanak
* Datum: 19. prosinca 2025.
* Prisustvovali: L. Salopek, Š. Čović, L. Meštrović, V. Ivanković, I. Lovrinović
* Teme sastanka:
  * Dovršena implementacija administratorskog sučelja za upravljanje ulogama korisnika
  * Pripremljene SQL skripte (01-create.sql, 02-addUser.sql)
  * Obavljena revizija dokumentacije

## 6. sastanak
* Datum: 17. siječnja 2026.
* Prisustvovali: L. Salopek, I. Lovrinović, Š. Čović, L. Meštrović, V. Ivanković, N. Mišić
* Teme sastanka:
  * Demonstrirana alfa inačica aplikacije sa svim ključnim funkcionalnostima u Docker okruženju
  * Postavljeno Selenium testno okruženje
  * Finalizirane upute za puštanje u pogon

# Tablica aktivnosti

* Dokumentacija
  * Opis projektnog zadatka: N. Mišić(3h)
  * Analiza zahtjeva: N. Mišić(2h), L. Meštrović(2h), V. Ivanković(2h)
  * Specifikacija zahtjeva sustava: L. Meštrović(2h), Š. Čović(1h), V. Ivanković(3h), N. Mišić(5h), I. Lovrinović(2h), L. Salopek(2h)
  * Arhitektura sustava: L. Meštrović(2h), Š. Čović(1h), V. Ivanković(2h), N. Mišić(2h), I. Lovrinović(1h)
  * Baza podataka: N. Mišić(3h)
  * Arhitektura komponenata i razmještaja: I. Lovrinović(2h)
  * Ispitivanje programskog rješenja: Š. Čović(6h)
  * Tehnologije za implementaciju aplikacije: Š. Čović(1h)
  * Upute za puštanje u pogon: Š. Čović(1h), L. Meštrović(1h)
  * Zaključak i budući rad: Š. Čović(1h)
  * Popis literature: Š. Čović(0.5h)
  * Prikaz aktivnosti grupe: Š. Čović(2h)
* Izrada aplikacije:
  * spajanje s bazom podataka: V. Ivanković(3h), L. Meštrović(3h)
  * baza podataka: N. MIšić(3h), V. Ivanković(0.5h)
  * frontend home page za sve usere: L. Salopek(3h)
  * frontend login page: L. Salopek(2h), V. Ivanković(6h)
  * frontend računovođa: Š. Čović(2h)
  * frontend admin: L. Meštrović(2h)
  * funkcionalnosti računovođe: I. Lovrinović(2h), V. Ivanković(3h), N. MIšić(2h)
  * funkcionalnosti klijenta: L. Salopek(3h), V. Ivanković(2h)
  * funkcionalnosti admina: L. Meštrović(3h)

* Testiranje:
  * razvoj testova: Š. Čović(4h)

* Puštanje aplikacije u pogon:
  * Postavljenje aplikacije: L. Meštrović(4h)

# Dijagram pregleda promjena
![alt](https://github.com/user-attachments/assets/4f0be82b-e26f-4e1d-8942-c3f67a076dca)

![alt](https://github.com/user-attachments/assets/b99afc37-8dd6-4553-92bf-8cf46ee1ecdd)

Slike 12.1 i 12.2: Dijagrami pregleda promjena

# Kjučni izazovi i rješenja

## Zaključno 
Zaključno
Projekt nam je omogućio savladavanje cijelog razvojnog ciklusa, od dizajna baze do automatiziranog testiranja. Najveća naučena lekcija je da uspjeh projekta ovisi o ranoj integraciji komponenti i stalnoj komunikaciji tima, što nam je omogućilo da tehničke prepreke pretvorimo u funkcionalna rješenja.

* Izazov: Konflikti u ažuriranju aplikacije
  * Rješenje: Uvedena je praksa čestog povlačenja promjena (git pull) i komunikacije prije dodavanja novih zavisnosti kako bi se promjene sinkronizirale na vrijeme.

* Izazov: Razvoj frontenda bi stao jer određeni API endpoint na backendu još nije bio gotov
  * Rješenje: Članovi tima su počeli koristiti Mock podatke (lažne podatke) na frontendu kako bi mogli nastaviti s dizajnom sučelja dok se prava logika na backendu ne dovrši.

* Izazov: Konflikti s postojećim Chrome profilima uzrokovali su pad testova
  * Rješenje: Implementirano obavezno gašenje svih instanci preglednika i optimizacija drivera za izolirani rad.



