# AIESEC Jeopardy · Buzzer și telecomandă

Paginile pentru telefoane folosite de jocul **AIESEC Jeopardy** (fișierul `AIESEC_Jeopardy.html`, care rulează pe laptopul prezentatorului).

- Buzzer (echipe și spectatori): https://loxorbelka.github.io/aiesec-buzzer/
- Telecomanda prezentatorului: `remote.html` (se deschide doar din codul QR afișat în joc)

## Cum se folosește

1. În joc, pe laptop: **📱 Buzzere → Pornește buzzerele**. Pe ecran apare un cod QR și un cod de 5 litere.
2. Echipele scanează codul QR, aleg „Intru în echipă” și scriu codul secret al echipei (primit de la prezentator). Un telefon intrat într-o echipă nu mai poate schimba echipa.
3. Spectatorii scanează același cod și aleg „Sunt spectator”: reacții live, ajutorul publicului, întrebări pentru public și clasamentul spectatorilor. Spectatorii cu stea (aleși de prezentator) aleg „Spectator cu stea” și scriu codul primit: doar ei votează DA/NU și doar ei primesc răspunsul oficial în timpul votului.
4. Când pornește timpul întrebării, butonul se aprinde. Câștigă reflexul: fiecare telefon măsoară cât de repede s-a apăsat după ce s-a aprins butonul, iar jocul compară apăsările sosite în aceeași fereastră de 0,3 secunde.
5. Final Jeopardy se joacă de pe telefoane: pariul și răspunsul se trimit în secret.

Telefoanele și laptopul comunică printr-un server MQTT public (broker.emqx.io, cu broker.hivemq.com și test.mosquitto.org ca rezervă). Paginile nu conțin întrebările jocului. Telecomanda primește întrebarea și răspunsul criptate (AES-GCM) cu o cheie care se află doar în codul QR al telecomenzii.
