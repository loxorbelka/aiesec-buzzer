# AIESEC Jeopardy · Buzzer

Pagina de buzzer pentru telefoane folosită de jocul **AIESEC Jeopardy** (fișierul `AIESEC_Jeopardy.html`, care rulează pe laptopul prezentatorului).

Adresa paginii: https://loxorbelka.github.io/aiesec-buzzer/

## Cum se folosește

1. În joc, pe laptop: **📱 Buzzere → Pornește buzzerele**. Pe ecran apare un cod QR și un cod de 5 litere.
2. Echipele scanează codul QR, își aleg echipa și țin pagina deschisă.
3. Când pornește timpul întrebării, butonul se aprinde. Prima echipă care apasă câștigă, celelalte sunt blocate.
4. Spectatorii scanează același cod și aleg „Sunt spectator”: trimit reacții live, ajută echipele (Ajutorul publicului), votează DA/NU și pot răspunde când întrebarea trece la public.

Telefoanele și laptopul comunică printr-un server MQTT public (broker.emqx.io, cu broker.hivemq.com și test.mosquitto.org ca rezervă). Pagina nu conține întrebările sau răspunsurile jocului.
