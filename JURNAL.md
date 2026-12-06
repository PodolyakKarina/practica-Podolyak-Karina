# Jurnalul de practică

O intrare pe săptămână, completată la sfârșitul săptămânii. Scrieți concret și pe scurt.

## Săptămâna 1 (08.10.2026)

- **Ce am făcut:** Identificarea și stabilirea colaborării cu o firmă parteneră pentru efectuarea stagiului de practică. Alegerea temei de practică și stabilirea obiectivelor principale împreună cu coordonatorul. Configurarea mediului de lucru și a repository-ului de pe GitHub pentru caietul de practică în LaTeX.
- **Ce am învățat:** Înțelegerea cerințelor administrative și a pașilor necesari pentru demararea stagiului de practică de specialitate.
- **Ce urmează:** Documentarea inițială pe marginea temei alese și stabilirea planului de lucru pentru săptămânile următoare.
- **Blocaje, întrebări pentru coordonator sau tutore:** Niciun blocaj momentan; urmează să stabilesc detaliile tehnice specifice temei cu tutorele de practică.
- **Instrumente de asistență utilizate (inclusiv AI) și pentru ce:** Git/GitHub (pentru gestionarea proiectului și a documentației). Asistent AI (pentru structurarea documentației inițiale).

## Săptămâna 2 (15.10.2026)

- **Ce am făcut:** Am realizat documentarea inițială pentru etapa E2 privind conceptele fundamentale de Asigurare a Calității (QA) conform standardelor ISTQB. Am structurat planul individual de lucru pe etape (E1–E7) pentru ambele semestre de practică la Ensemble Software SRL. Am actualizat documentația în depozitul de lucru de pe GitHub și am pregătit versiunea de etapă S1-E2.
- **Ce am învățat:** Am aprofundat rolul testării manuale și automatizate (UI/API) în ciclul de viață al dezvoltării software. Am înțeles importanța utilizării instrumentelor moderne de testare și a tehnicilor de prompt engineering asistate de AI pentru optimizarea cazurilor de testare.
- **Ce urmează:** Începerea activității onsite la sediul partenerului Ensemble Software SRL și explorarea inițială a aplicației interne împreună cu tutorele. Trecerea la etapa E3: analiza cerințelor (user stories) și proiectarea șabloanelor pentru cazurile de test.
- **Blocaje, întrebări pentru coordonator sau tutore:** Nu există blocaje tehnice. Urmează să stabilesc detaliile operaționale și setările de acces la aplicația internă odată cu începerea activității la sediul firmei.
- **Instrumente de asistență utilizate (inclusiv AI) și pentru ce:** Asistent AI utilizat pentru revizuirea gramaticală, structurarea textului în format LaTeX și clarificarea exprimării tehnice în documentație.

## Săptămâna 3 (28.10.2026)

- **Ce am făcut:** Am parcurs documentația introductivă de testare software primită în cadrul stagiului („Software testing - Introduction”). Am studiat conceptele fundamentale: ciclul de viață al dezvoltării software (SDLC), metodologiile Agile/Scrum/Kanban, principiile de testare, tipurile și nivelurile de testare (Black-box, Functional, Non-functional, Regresie, Smoke), precum și structura unui defect (bug) și a cazurilor de testare.
- **Ce am învățat:** Am înțeles diferența dintre testarea statică și cea dinamică, importanța detectării timpurii a defectelor și modul corect în care se definesc componentele unui bug (pași de reproducere, comportament actual vs. așteptat).
- **Ce urmează:** Trecerea la partea practică de interacțiune cu aplicația/site-ul web pus la dispoziție pentru testare.
- **Blocaje, întrebări pentru coordonator sau tutore:** Niciun blocaj; concepte teoretice asimilate cu succes.
- **Instrumente de asistență utilizate (inclusiv AI) și pentru ce:** Asistent AI utilizat pentru clarificarea unor termeni tehnici din documentația de referință și structurarea notițelor de curs.

## Săptămâna 4 (04.11.2026)

- **Ce am făcut:** Am realizat o sesiune completă de testare exploratorie și black-box pe site-ul/aplicația alocată. Am interacționat cu toate elementele interfeței (butoane, formulare, meniuri și linkuri) pentru a verifica comportamentul aplicației în scenarii reale de utilizare. Am identificat, izolat și documentat bug-urile găsite, respectând structura standard a unui tichet (titlu, pași de reproducere, severitate și rezultate observate).
- **Ce am învățat:** Am aplicat practic tehnicile de testare black-box, am exersat gândirea critică specifică unui tester (pesticide paradox, defect clustering) și am învățat cum se raportează corect o eroare de software pentru a fi ușor de reprodus de către programatori.
- **Ce urmează:** Finalizarea documentației aferente acestei etape în raportul de practică și pregătirea pentru următoarele sarcini din stagiu.
- **Blocaje, întrebări pentru coordonator sau tutore:** Fără blocaje majore; eventuale clarificări privind prioritatea anumitor bug-uri identificate.
- **Instrumente de asistență utilizate (inclusiv AI) și pentru ce:** Asistent AI utilizat pentru validarea modului de redactare a pașilor de reproducere a defectelor și actualizarea jurnalului în LaTeX.

## Săptămâna 5 (11.11.2026)

- **Ce am făcut:** Am rulat suita de teste a colegei pas cu pas în Google Sheets, am completat rezultatele observate și statusurile alături de rularea inițială, am adăugat un caz de test suplimentar (`TC30`), am documentat diferențele identificate (inclusiv cele generate de modificări în baza de date) și am raportat defectele găsite (`BUG01`–`BUG05`) cu dovezi video în Google Drive.
- **Ce am învățat:** Am înțeles importanța reproductibilității cazurilor de test rulate de o altă persoană, modul în care se separă diferențele cauzate de starea datelor/bazei de date de defectele reale ale aplicației și cum se clasifică severitatea bug-urilor în funcție de impact.
- **Ce urmează:** Continuarea parcurgerii etapelor de practică și trecerea spre înțelegerea nivelului API din spatele aplicației.
- **Blocaje, întrebări pentru coordonator sau tutore:** Fără blocaje; am clarificat clasificarea severității defectelor și modul de evidențiere a diferențelor dintre rulări.
- **Instrumente de asistență utilizate (inclusiv AI) și pentru ce:** Google Sheets și Google Drive (pentru completarea suitei, raportarea bug-urilor și stocarea dovezilor video). Asistent AI (pentru structurarea sintezei diferențelor, verificarea severității bug-urilor și redactarea secțiunilor din jurnal).

## Săptămâna 6 (18.11.2026)

- **Ce am făcut:** Am urmărit și analizat videoclipul tutorial *Postman Beginner's Course - API Testing* (http://www.youtube.com/watch?v=VywxIQ2ZXw4) primit de la colaborator, parcurgând conceptele de bază privind API-urile, comunicarea client–server și lucrul cu cereri/răspunsuri HTTP în Postman.
- **Ce am învățat:** Am înțeles modul în care funcționează metodele HTTP (`GET`, `POST`, `PATCH`, `DELETE`), parametrii (`query` și `path`), antetele de autentificare (`Bearer Token`), formatul JSON, codurile de status (`200`, `201`, `204`, `400`, `401`, `404`), variabilele, aserțiunile de test (`pm.test`, `pm.expect`) și rularea automatizată a colecțiilor.
- **Ce urmează:** Aplicarea practică a noțiunilor de testare API în etapele următoare ale stagiului de practică și actualizarea documentației aferente.
- **Blocaje, întrebări pentru coordonator sau tutore:** Niciun blocaj; conceptele introductive din tutorial sunt clare.
- **Instrumente de asistență utilizate (inclusiv AI) și pentru ce:** YouTube / Postman (pentru parcurgerea tutorialului video și familiarizarea cu fluxurile de testare API). Asistent AI (pentru sinteza conceptelor cheie din tutorial și redactarea intrării în jurnal).

## Săptămâna 7 (25.11.2026)

- **Ce am făcut:** Am început aplicarea practică a testării API în Postman pe site-ul `olx.ro`, identificând request-urile relevante din browser prin DevTools (*Network -> Fetch/XHR*), importându-le în Postman și configurând primele scenarii de căutare și filtrare (căutări pe zona auto, caz fără rezultate și filtru de preț cu verificare de categorii și număr de rezultate), respectând restricția de a folosi doar metodele `GET` și `POST` (fără `DELETE` și `PATCH`).
- **Ce am învățat:** Am văzut concret cum se extrag și se retrimit cererile HTTP observate în trafic, cum se verifică răspunsurile JSON și cum se scriu aserțiuni de bază în `Scripts -> Post-response` pentru validarea codului `200 OK` și a structurii datelor.
- **Ce urmează:** Completarea colecției `Olx API` cu paginare și request de tip `POST`, rularea completă a testelor, exportul fișierului `.json` și actualizarea caietului de practică.
- **Blocaje, întrebări pentru coordonator sau tutore:** Fără blocaje; am clarificat pașii de export a colecției și verificarea răspunsurilor la modificarea parametrilor.
- **Instrumente de asistență utilizate (inclusiv AI) și pentru ce:** Google Chrome DevTools și Postman (pentru captarea request-urilor, configurarea testelor și rularea colecției). Asistent AI (pentru îndrumare pas cu pas la configurarea request-urilor, exportul colecției și redactarea prezentării).

## Săptămâna 8 (02.12.2026)

- **Ce am făcut:** Am extins și finalizat colecția `Olx API` în Postman adăugând request-ul de paginare (`offset=40`) și un request de tip `POST` (`GraphQL`), am verificat trecerea tuturor celor 14 teste la rularea colecției, am exportat colecția în format `.json` și am redactat secțiunile aferente etapei `S1-E5` în caietul de practică.
- **Ce am învățat:** Am consolidat modul în care parametrii de paginare (precum `offset`) deplasează setul de rezultate fără a modifica totalul general al căutării, precum și modul în care se documentează și se exportă o colecție Postman completă pentru predare.
- **Ce urmează:** Continuarea activităților de practică pe următoarele etape din planul de lucru și menținerea la zi a jurnalului și a caietului în depozitul GitHub.
- **Blocaje, întrebări pentru coordonator sau tutore:** Niciun blocaj; colecția și documentația etapei curente sunt pregătite.
- **Instrumente de asistență utilizate (inclusiv AI) și pentru ce:** Postman și LaTeX / GitHub (pentru rularea și exportul colecției `.json` și actualizarea caietului de practică). Asistent AI (pentru formularea sintezei de prezentare, redactarea secțiunilor din caietul de practică și actualizarea jurnalului).