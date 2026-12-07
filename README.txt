# MY DAY – iPhone PWA v2

## Noutăți în v2
- Sarcini recurente zilnice și săptămânale.
- Zile săptămânale configurate conform programului stabilit.
- Bifarea sarcinilor recurente pe zi, fără resetare manuală.
- Amânarea sarcinilor cu 30 sau 60 de minute.
- Calendar săptămânal generat din programul real al sarcinilor.
- Evidența plăților, status achitat/neachitat și afișarea scadențelor.
- Mementouri pentru plăți cu 3 zile înainte și în ziua scadenței, dacă aplicația poate rula.
- Cerere de permisiune pentru notificări iOS.
- Export și import de backup JSON.
- Migrare automată a sarcinilor și plăților salvate în versiunea v1.

## Program implicit
- Zilnic: verifică ce lipsește din casă, verifică plățile scadente, du gunoiul, fă ordine, pregătește ziua următoare.
- Luni și miercuri: lista de cumpărături.
- Marți, joi și sâmbătă: cumpără alimente și aspiră.
- Luni: verifică plățile personale.
- Miercuri: curăță baia.
- Joi: actualizează evidența plăților.
- Vineri: schimbă lenjeria.
- Sâmbătă: Curățenie generală (o dată pe săptămână).
- Duminică: planificare 15–20 minute, ca zi de organizare ușoară.

## Limitări importante ale notificărilor
Această versiune verifică orele 06:00, 19:15 și 21:00, precum și plățile scadente, în timp ce aplicația este deschisă și rulează. Dacă iOS suspendă sau închide aplicația, JavaScript-ul nu poate garanta declanșarea notificărilor la acele ore.

Pentru notificări garantate când aplicația este închisă, este necesară integrarea Web Push cu un serviciu backend și chei VAPID, apoi abonarea aplicației instalate de pe ecranul principal al iPhone-ului. Aceasta este o etapă tehnică separată și nu este pretinsă ca fiind activă în v2.

## Publicare
Încarcă fișierele din acest pachet în rădăcina repository-ului GitHub, înlocuind versiunile existente, apoi fă Commit changes. GitHub Pages va publica automat noua versiune.

## Backup
Datele se salvează local în browserul instalat pe iPhone. Folosește Setări → Exportă datele mele înainte de modificări importante sau periodic. Nu șterge datele Safari fără backup.

## Gestionarea sarcinilor
În fila Rutina → Responsabilitățile mele poți adăuga sarcini noi și șterge sarcini existente. Ștergerea cere confirmare. Curățenia generală este programată sâmbăta.
