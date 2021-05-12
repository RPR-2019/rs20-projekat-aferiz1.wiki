# Aplikacija za tehnički pregled vozila

1. Kada evidentiram vozilo, koje podatke treba vozilo aplikacija "čuva" o tom vozilu?
-- Vozilo ima sljedeće podatke: Proizvođač (BMW, Audi, Peugeot, Renault), Model (M3, A4, ...), Gorivo, Broj sjedišta, Broj vrata, Pogon (prednji, zadnji, 4wd - sve četiri točka), Ekološka kategorija, Masa, Vlasnik

2. Da li trebam da imam evidenciju o raspoloživim dijelovima na stanju?
-- Ne. Ne vrši se nikakva zamjena dijelova koji su relevantni za poslovanje.

3. Da li aplikacija treba da ima historiju pregledanih vozila, i ako da koliko u nazad treba da čuva tu historiju?
-- Da. Potrebno je čuvati sve preglede.

4. Koje aplikacija treba da ima ponude servisiranja?
-- Fokusirat ćemo se samo na tehnički pregled putničkih vozila.

5. Da li aplikacija zahtijeva postojanje više korisničkih uloga koje imaju različite korisničke privilegije?
-- Ne. Ovoj aplikaciji samo pristupaju radnici.

6. Koji su mogući statusi koje jedan zahtjev za pregled može imati?
-- Postoje sljedeći statusi: "Na čekanju", "Pregledano - tehnički ispravno", "Pregledano - tehnički neispravno".

7. Da li se tehnički pregled unosi na kraju samog pregleda ili na početku i na kraju?
-- Tehnički pregled se unosi prije pregleda i on tada ima status "Na čekanju". Nakon pregleda se postavlja status "Pregledano - rezultat". Ukoliko vozilo nije tehnički ispravno, potrebno je ostaviti komentar o tome šta nije ispravno na vozilu.

8. Da li platforma ima podršku za pružanje usluga dodatnih dijelova za automobile te srodne usluge?
-- Ne.

9. Da li aplikacija treba da ima opciju za printanje računa?
-- Da.

10. Da li aplikacija treba da radi dnevni/sedmični/mjesečni izvještaj?
-- Da.
