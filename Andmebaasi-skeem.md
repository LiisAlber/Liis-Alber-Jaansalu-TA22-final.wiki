## Andmebaasi skeemi ülevaade

**User:** Sisaldab informatsiooni administraatori kohta. Külalistele sisselogimise ja registreerimise võimalus puudub, mis lihtsustab kasutajakogemust.

* id (int4)
* email (text): Administraatori e-posti aadress.
* is_admin (bool): Näitab, kas kasutaja on administraator.
* password (tekst)


**Booking:** Salvestab kõik külaliste poolt tehtud broneeringud.

* id (int4)
* check_in_date (timestamptz): Broneeringu alguskuupäev.
* check_out_date (timestamptz): Broneeringu lõppkuupäev.
* guest_contact_number (text): Külalise kontakttelefon.
* guest_email (text): Külalise e-posti aadress.
* guest_name (text): Külalise nimi.
* hashed_id (varchar): Broneeringu jaoks genereeritud hashitud identifikaator.
* number_of_guests (int4): Broneeringus sisalduvate külaliste arv.
* payment_status (booking_payment_status_enum): Makse staatus (nt makstud, ootel).
* special_requests (text): Külalise erisoovid.
* status (booking_status_enum): Broneeringu praegune staatus (nt kinnitatud, ootel, tühistatud).
* stripe_payment_intent_id (varchar): Stripe maksetehingu ID maksete töötlemiseks.
* total_price (numeric): Broneeringu koguhind.

**Feedback:** Sisaldab külaliste poolt jäetud tagasisidet.

* id (int4): Iga tagasiside kirje unikaalne identifikaator.
* comment (text): Tagasiside kommentaar.
* date_submitted (atimestamp): Tagasiside esitamise kuupäev.
* rating (int4): Külalise poolt antud hinnang.
* status (feedback_status): Tagasiside staatus (nt ülevaadatud, ülevaatamisel).


**Administraator:** Kuna süsteemis on ainult administraatori kasutaja, on kasutajahaldus lihtne ja otsekohene. See võimaldab keskenduda olulisematele ärifunktsioonidele, vähendades keerukust ja potentsiaalset turvariski.

**Broneeringute jälgimine:** Kõik, mida pean teadma broneeringute kohta, on ühes kohas. See teeb elu lihtsamaks, kuna saan kiirelt vaadata, kes tuleb külla, millal nad tulevad ja mis on nende erisoovid. 

**Tagasiside kogumine:** Tagasiside tabel võimaldab koguda ja analüüsida külaliste arvamusi, mis on väärtuslik kvaliteedi parandamiseks ja positiivse maine kujundamiseks. 