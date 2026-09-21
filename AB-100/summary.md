# Projektowanie rozwiązań agentowych Microsoft - notatki praktyczne

## 1. Dobór platformy i typu agenta

- **Microsoft Copilot Studio**: rozwiązanie low-code do agentów konwersacyjnych, kanałów, tematów, knowledge sources, akcji/flow i integracji z Dynamics 365. Dobry wybór, gdy proces obsługują użytkownicy biznesowi lub potrzebny jest handoff do człowieka.
- **Microsoft Foundry (Azure AI Foundry)**: wybieraj dla własnych modeli, wielu agentów, zaawansowanej orkiestracji, ewaluacji modeli i podejścia developerskiego (kod, CI/CD, rejestr modeli).
- **Power Platform connectors**: umożliwiają Microsoft 365 Copilot wywoływanie zewnętrznej logiki, także usług hostowanych w Azure.
- **Copilot Studio skills** nie są ogólnym mechanizmem podłączania dowolnej logiki Azure do Microsoft 365 Copilot - w takim scenariuszu właściwe są konektory.
- Agent do procesu z jasno określonym przebiegiem (np. realizacja zamówienia) powinien być nastawiony na **orkiestrację/wykonywanie akcji**; do prognozowania zapasów na analizę danych historycznych użyj agenta/analityki predykcyjnej.
- Dla krótkich, prostych wypowiedzi oraz dla kanału głosowego dobieraj model zgodnie z wymaganiami kanału i bez generative orchestration; nie zakładaj, że jeden „najmocniejszy” model pasuje do wszystkiego.

## 2. Dane, grounding i baza wiedzy

- **Dataverse** to wspólny model danych i SSOT dla aplikacji Power Platform/Dynamics. Sprawdza się jako centralne źródło danych operacyjnych dla agentów.
- W tabelach z niestandardową terminologią mapuj **display names pól jako business terms**. Są biznesowo zrozumiałe i nie wymagają tworzenia nowych słowników; schema names są nazwami technicznymi.
- Dla dokumentacji wewnętrznych procesów w Copilot in-app help and guidance najprostsze źródło wiedzy to **upload pliku** - bez tworzenia tematów agenta.
- **Azure AI Search** stosuj, gdy trzeba przygotować rozproszone dane (Azure SQL, pliki, API, logi) jako przeszukiwalne źródło grounding/RAG. Zapewnij indeks, aktualizację i metadane filtrowania.
- Przed groundingiem zadbaj o jakość danych: usuń/uzupełnij braki i niespójności, wykryj stronniczość, zdefiniuj właściciela danych oraz zakres użycia.
- Dla wielu systemów AI katalog produktów lub dane firmowe powinny pochodzić ze **wspólnego, zarządzanego źródła**, nie z osobnego scrapingu przez każdego agenta.
- Odpowiedź jest tak dobra jak grounding: przy nietrafnych odpowiedziach najpierw zweryfikuj aktualność, kompletność, uprawnienia i trafność źródeł, zamiast „trenować” Copilot Studio od nowa.
- Aby zmniejszyć zużycie tokenów bez utraty jakości: ogranicz kontekst do najbardziej trafnych fragmentów, używaj filtrów/metadanych i zwięzłych promptów; nie przekazuj wszystkich źródeł naraz.

## 3. Prompt engineering i jakość odpowiedzi

- Dobry prompt zawiera: rolę, cel, kontekst, ograniczenia, oczekiwany format, kryteria zakończenia oraz przykłady, gdy są potrzebne.
- Unikaj nieprecyzyjnych instrukcji typu „pomóż najlepiej jak potrafisz”. Zastąp je konkretną definicją zadania, źródeł i oczekiwanego wyniku.
- Testuj prompty na reprezentatywnych i trudnych przypadkach (warianty sformułowań, brak danych, prompt injection, przypadki graniczne).
- Mierz **trafność względem zadania domenowego**, relewancję, poprawność faktyczną, kompletność, spójność i jakość konwersacji. Liczba aktywnych użytkowników nie jest miarą jakości modelu.
- W Foundry można użyć oceny typu **AI quality/NLP** z modelem sędziującym (np. GPT-4o) do numerycznej oceny spójności/jakości odpowiedzi.

## 4. Rozmowa, handoff i kanały

- Projektuj rozmowę z jasnym początkiem, potwierdzeniami, możliwością poprawy danych i zrozumiałym komunikatem o ograniczeniach.
- Jeżeli agent nie potrafi rozwiązać sprawy lub następują kolejne nieudane próby, wykonaj **eskalację do żywego konsultanta**. Handoff wymaga Copilot Studio oraz właściwej integracji/kanału Dynamics 365 Contact Center.
- Dla Microsoft 365 Copilot i danych SharePoint/Teams zapewnij właściwy zakres źródeł oraz uprawnienia - odpowiedzi muszą respektować istniejące uprawnienia użytkownika.

## 5. Responsible AI, bezpieczeństwo i governance

- Podstawowe zasady Responsible AI: rzetelność i bezpieczeństwo, prywatność i ochrona danych, inkluzywność/fairness, przejrzystość oraz rozliczalność.
- Stronniczość ograniczaj przez analizę danych i wyników dla grup, testy fairness, korekty danych/zasad oraz nadzór człowieka. Dobieraj strategię do źródła biasu i dokumentuj jej wpływ.
- **DLP policies** w Power Platform ograniczają dozwolone konektory/usługi i pomagają zapobiec przepływowi danych wrażliwych do niezatwierdzonych miejsc.
- **Microsoft Purview**: klasyfikacja, ochrona informacji, audyt i compliance; przydatny do governance danych i zgodności.
- **Azure Policy**: wymusza dozwolone regiony i stale ocenia zgodność zasobów. Używaj go do wymagań data residency.
- **RBAC** ogranicza dostęp do grounding data i operacji technicznych, np. fine-tuningu, do określonych ról/zespołów.
- Audyt konfiguracji i użycia danych musi być centralny, z możliwością prześledzenia kto/co/kiedy zmienił.

## 6. Monitoring i analityka agentów

- **Copilot Studio Analytics**: podstawowe metryki pojedynczego agenta, np. nierozwiązane pytania, porzucone sesje, eskalacje i błędy knowledge source.
- **Application Insights**: kompleksowa telemetria i wydajność agentów/aplikacji, także w bliskim czasie rzeczywistym. To właściwy wybór dla wielu agentów i kanałów.
- **Power BI**: raportowanie i widoki dla interesariuszy, szczególnie miesięczne raporty adopcji i KPI; nie zastępuje pełnej telemetrii technicznej.
- W ocenie Customer Service śledź resolution rate, deflection, accuracy, escalation rate, czas odpowiedzi i feedback użytkowników. Niska resolution rate wraz z wysoką eskalacją wskazuje problem w jakości/groundingu/orkiestracji.
- Do diagnozy nietrafnych odpowiedzi analizuj transkrypcje, błędy źródeł wiedzy, nierozwiązane pytania oraz wyniki ankiet - nie tylko liczbę sesji.

## 7. Testowanie

- **Testy integracyjne** sprawdzają wymianę danych między aplikacjami (np. Sales i Finance).
- **Testy end-to-end** sprawdzają cały proces użytkownika oraz współdziałanie danych, akcji i systemów.
- **Testy akceptacyjne/UAT** potwierdzają zgodność z workflow i procesem biznesowym.
- W testach agenta uwzględnij: intencję i kontekst odpowiedzi, akcje/flows, grounding, uprawnienia, błędy, eskalację, kanały i regresję po zmianach.
- Przed produkcją waliduj najnowszą wersję agenta oraz cały przepływ, w tym Power Automate desktop flow, jeśli jest częścią orkiestracji.

## 8. ALM, wdrażanie i modele

- Komponenty Copilot Studio, w tym **custom connectors**, umieszczaj w solution i wdrażaj przez **ALM pipelines** między Dev/Test/Prod.
- Produkcja powinna otrzymywać rozwiązania zarządzane; nie edytuj bezpośrednio produkcji. Używaj osobnych środowisk Dev, Test/Staging i Prod.
- Automatyzuj eksport/import, konfigurację connection references i environment variables. Sprawdź, że w każdym środowisku agent wskazuje lokalne tabele Dataverse i indeksy AI Search.
- Dla Foundry używaj repozytorium kodu oraz CI/CD do powtarzalnych, automatycznych wdrożeń po testach.
- **Model registry z historią wersji** wspiera audyt, przeglądy bezpieczeństwa, porównanie wersji i ciągłość działania.
- Przy fine-tuningu wersjonuj dane treningowe, zatwierdzaj zestawy danych i uruchamiaj powtarzalny proces trenowania/evaluacji względem baseline'u.

## 9. ROAI, TCO i adopcja

- ROAI = porównanie kosztów całkowitych z mierzalnymi korzyściami; zacznij od baseline'u obecnego procesu i metryk sukcesu.
- Uwzględnij TCO: licencje/usługi, tokeny/compute, integracje, dane, development, testy, monitoring, utrzymanie, bezpieczeństwo i szkolenia.
- Korzyści: czas zaoszczędzony, mniej błędów, krótsza obsługa, wyższa konwersja, deflection, większa produktywność i lepsze doświadczenie klienta.
- **Horizon-based framework** pozwala ocenić inicjatywy w horyzoncie: krótkoterminowe efekty, rozwój/skalowanie oraz innowacje strategiczne.
- Azure Cost Management i wykrywanie anomalii pomagają kontrolować rzeczywiste koszty i ryzyko przekroczeń budżetu; kalkulatory TCO służą przede wszystkim do estymacji.
- Adopcja jest KPI biznesowym: raportuj aktywne użycie, częstotliwość, ukończone zadania, satysfakcję i trend miesiąc do miesiąca.

## 10. Szybka mapa „wymaganie -> narzędzie”

| Wymaganie | Najbardziej typowe rozwiązanie |
|---|---|
| Migracja infrastruktury do Azure | Microsoft Cloud Adoption Framework for Azure |
| Rozproszone dane jako RAG/knowledge source | Azure AI Search |
| Wspólne dane operacyjne dla aplikacji i agentów | Dataverse |
| Dokumentacja procesu bez nowych tematów | Upload pliku |
| Telemetria wielu agentów | Application Insights |
| KPI i raport dla biznesu | Power BI |
| Polityki dozwolonych konektorów | Power Platform DLP |
| Wymuszanie dozwolonych regionów | Azure Policy |
| Dostęp tylko dla określonych ról | Azure RBAC |
| Automatyczne promotion Dev -> Test -> Prod | Solutions + ALM pipelines / CI/CD |
| Historia i audyt modeli | Central model registry |
| Analiza kosztów bieżących | Azure Cost Management + anomaly detection |

## 11. Dobór właściwej usługi

| Potrzeba biznesowa lub techniczna | Zalecana usługa | Czym różni się od alternatywy |
|---|---|---|
| migracja organizacji z on-premises do Azure | **Cloud Adoption Framework for Azure** | Success by Design - wdrażanie Dynamics/Power Platform |
| wdrożenie Dynamics 365/Power Platform według dobrych praktyk | **Success by Design** | CAF - strategia migracji infrastruktury do Azure |
| dane operacyjne wspólne dla Power Apps/Dynamics/agentów | **Dataverse** | pojedynczy plik lub osobne źródła dla każdego agenta |
| duża, rozproszona wiedza do wyszukiwania semantycznego/RAG | **Azure AI Search** | Dataverse jako magazyn operacyjny |
| plik z procedurą jako szybka wiedza dla in-app help | **File upload** | tworzenie tematów dla każdego dokumentu |
| pełna telemetria wielu agentów, NRT, zależności | **Application Insights** | Power BI i karta Analytics jako główne źródła logów technicznych |
| prosty wgląd w pojedynczego agenta | **Copilot Studio Analytics** | Application Insights - bardziej przekrojowa telemetria |
| dashboard dla kierownictwa | **Power BI** | Application Insights - diagnostyka techniczna |
| ochrona przed użyciem niezatwierdzonych konektorów | **DLP policy** | Dataverse audit - rejestrowanie zdarzeń |
| wymuszenie regionu Azure | **Azure Policy** | Purview - klasyfikacja/compliance danych |
| dostęp do danych/modelu tylko dla roli | **Azure RBAC** | DLP - polityka przepływu danych przez konektory |
| klasyfikacja, etykiety, audyt i compliance danych | **Microsoft Purview** | Azure Monitor - monitoring operacyjny |
| automatyczne przenoszenie rozwiązania Power Platform | **Solutions + pipelines** | ręczne odtwarzanie konfiguracji w Prod |
| wersje modeli i ich porównanie | **Central model registry** | samo repozytorium kodu bez rejestru modeli |

## 12. Copilot Studio - elementy projektu

### Agent, topics, knowledge, actions

- **Topics** opisują sterowaną logikę konwersacji. Są właściwe, gdy rozmowa ma przewidywalną ścieżkę.
- **Knowledge sources** dostarczają grounding do odpowiedzi generatywnych. Używaj ich, gdy pytania są otwarte i odpowiedzi mają bazować na dokumentach/danych.
- **Actions** pozwalają wykonać działanie: wywołać flow, konektor lub API. Odpowiedź językowa nie wystarcza, jeśli wymagane jest wykonanie operacji w systemie.
- **Generative orchestration** dobierze najbardziej odpowiednią akcję/temat w zależności od intencji. Jeśli wymaganie wyraźnie mówi, że nie wolno jej używać, wybieraj konfigurację opartą na prostym, kontrolowanym routingu.

### Kiedy odpowiedź agenta jest słaba

Kolejność diagnozy:

1. Czy źródło jest właściwe, aktualne i dostępne dla użytkownika?
2. Czy indeks/grounding zwraca trafne fragmenty, a nie za dużo kontekstu?
3. Czy prompt precyzuje zadanie i format odpowiedzi?
4. Czy agent wywołuje właściwą akcję/konektor i ma do niej uprawnienia?
5. Czy problem potwierdzają transkrypcje i metryki (unanswered questions, knowledge errors, escalations)?

### Handoff

- Handoff planuj jako **część procesu**, a nie awarię: kryteria eskalacji, kontekst przekazywany konsultantowi, kolejka/umiejętność i informacja dla użytkownika.
- Przykład reguły: dwie nieskuteczne próby odpowiedzi, temat wysokiego ryzyka lub prośba użytkownika -> przełączenie do człowieka.
- Testuj, czy konsultant otrzymuje historię rozmowy oraz potrzebne dane, zamiast zaczynać kontakt od zera.

## 13. Dane i RAG - wskazówki doboru

### Dataverse

Wybierz, gdy dane są rekordami biznesowymi, wymagają relacji, uprawnień, transakcji oraz współpracy z Dynamics 365 i Power Platform. Przykłady: leady, zamówienia, kontakty, statusy spraw.

### Azure AI Search

Wybierz, gdy trzeba ujednolicić wiele źródeł i wyszukiwać fragmenty treści z użyciem metadanych/semantyki. Przykłady: dokumenty, SQL, API, pliki, logi. Pamiętaj o indeksowaniu, synchronizacji i filtrowaniu po uprawnieniach.

### Microsoft Fabric for agents

Rozważ przy analizie i udostępnianiu danych analitycznych/firmowych dla AI; jest szczególnie trafny, gdy wymaganie łączy grounding z analityką na wspólnej warstwie danych.

### Jakość danych

- Sprawdź kompletność, poprawność, spójność, aktualność, unikalność i reprezentatywność.
- Usuwaj duplikaty, standaryzuj formaty i oznaczaj rekordy niepewne.
- Oceń bias nie tylko w całym zbiorze, lecz także dla grup, segmentów i scenariuszy brzegowych.
- Zdefiniuj politykę odświeżania. Najlepszy indeks nie pomoże, jeśli dane źródłowe są stare.

## 14. Security i compliance - praktyczne scenariusze

- **Data residency**: określ lokalizację każdego komponentu: agent, model, dane groundingowe, indeks, konektor i logi. Sam fakt, że Dataverse jest w jednym kraju, nie gwarantuje zgodności, jeśli model/konektor przetwarza dane w innym.
- **Azure Policy** odpowiada na: „czy zasób może być wdrożony tylko w zatwierdzonych regionach?” oraz „czy zgodność jest stale sprawdzana?”.
- **RBAC** odpowiada na: „kto może odczytać dane / fine-tunować model / zarządzać zasobem?”. Stosuj least privilege.
- **DLP** odpowiada na: „czy ten konektor może łączyć dane biznesowe z tym miejscem docelowym?”.
- **Purview** odpowiada na: „jak klasyfikować, chronić, śledzić i wykazać zgodność danych?”.
- **Audyt** to dowód zdarzeń i zmian. Jest ważny w dochodzeniu oraz dla wymagań regulacyjnych, lecz nie zastępuje prewencyjnych kontroli RBAC/DLP/Policy.

## 15. Monitoring - słownik metryk

| Metryka | Co mówi | Gdy wynik jest zły |
|---|---|---|
| Resolution rate | odsetek spraw rozwiązanych przez agenta | popraw grounding, workflow i intencje |
| Deflection rate | odsetek spraw niewymagających obsługi człowieka | sprawdź możliwości agenta i handoff |
| Escalation rate | udział sesji przekazanych do konsultanta | wysoka wartość może oznaczać problemy jakości albo zbyt restrykcyjne reguły |
| Unanswered questions | pytania bez odpowiedzi | uzupełnij knowledge source, topics lub prompt |
| Abandoned sessions | sesje porzucone przez użytkownika | popraw UX, czas odpowiedzi i jasność kolejnego kroku |
| Knowledge source errors | błędy źródła/groundingu | sprawdź indeks, połączenie, uprawnienia i aktualność |
| Accuracy/relevance | zgodność odpowiedzi z faktami/potrzebą użytkownika | testuj prompty, dane i odpowiedzi referencyjne |
| Latency/token usage | szybkość i koszt odpowiedzi | ogranicz kontekst, stosuj retrieval i optymalizuj przepływ |
| User feedback/CSAT | odbiór przez użytkownika | czytaj razem z transkrypcjami, nie w izolacji |

## 16. ALM - rekomendowany wzorzec

1. Buduj w **Dev** w solution; korzystaj z connection references i environment variables.
2. Wykonuj automatyczne testy oraz testy integracyjne/end-to-end w **Test/Staging**.
3. Promuj wersję do **Prod** przez pipeline, po akceptacji i z kontrolą zmian.
4. W produkcji używaj rozwiązania zarządzanego i nie edytuj komponentów bezpośrednio.
5. Wersjonuj kod, prompty, konfigurację, dane treningowe i modele. Utrzymuj baseline metryk.
6. Po wdrożeniu monitoruj KPI, błędy, koszty i regresję jakości; miej plan rollbacku.

**Custom connectors** są komponentami rozwiązania: dodawaj je do solution i wdrażaj w tym samym cyklu ALM. To zapewnia powtarzalność, traceability i brak ręcznych różnic między środowiskami.

## 17. ROAI - model analizy inwestycji

### Krok 1: baseline

Zmierz obecny proces: wolumen, czas na zadanie, koszt pracy, błędy, czas obsługi, backlog, satysfakcję i liczbę eskalacji.

### Krok 2: koszty całkowite

Uwzględnij wdrożenie i utrzymanie: licencje, Azure/compute/tokeny, integracje, przygotowanie danych, rozwój, testy, monitoring, governance, szkolenie i wsparcie.

### Krok 3: mierzalne korzyści

- oszczędność godzin i kosztu pracy,
- skrócenie czasu obsługi/realizacji,
- spadek liczby błędów i kosztu poprawek,
- wzrost produktywności, deflection, konwersji albo przychodu,
- poprawa jakości i satysfakcji - o ile umiesz ją przełożyć na wartość biznesową.

### Krok 4: ryzyka i horyzont czasu

Uwzględnij koszt przekroczeń budżetu, niższą niż oczekiwana adopcję, ryzyko danych i koszt zmian. Framework horyzontowy pozwala nie oceniać inwestycji strategicznej wyłącznie przez szybki zwrot.

## 18. Zasady podejmowania decyzji architektonicznych

- Do pełnej telemetrii i diagnostyki agentów używaj Application Insights, a do komunikacji KPI interesariuszom - Power BI.
- Gdy celem jest ograniczenie prac administracyjnych, wykorzystuj istniejące metadane i funkcje platformy, np. display names jako business terms.
- Wspólne źródło danych dla wielu systemów AI powinno być zarządzane centralnie, zamiast kopiowane osobno dla każdego agenta.
- Azure Policy służy do wymuszania konfiguracji i ciągłej oceny zgodności; Purview do klasyfikacji, ochrony informacji i audytu compliance.
- Powtarzalność między Dev, Test i Prod zapewniają solutions, zarządzane komponenty i pipelines.
- Jeśli decyzja ma istotny wpływ na klienta, bezpieczeństwo lub zgodność, uwzględniaj human-in-the-loop zamiast bezwarunkowej automatyzacji.
- Dobieraj narzędzie do charakteru problemu: dane, wykonanie akcji, monitoring, kontrola dostępu, wdrożenie lub analiza kosztów.

## Checklist wdrożeniowy

1. Dopasuj usługę do dominującej potrzeby: **data**, **security**, **monitoring**, **ALM**, **cost** albo **conversation**.
2. Odróżnij raportowanie biznesowe (Power BI) od telemetrii technicznej (Application Insights).
3. Odróżnij governance danych (Purview/DLP/RBAC/Policy) od operacyjnego monitoringu (Monitor/Application Insights).
4. Przy błędnych odpowiedziach agenta sprawdź najpierw źródła i grounding, potem prompt, akcje i metryki.
5. Przy produkcji wymagaj środowisk, wersjonowania, testów i automatycznego wdrożenia - nie zmian ręcznych na Prod.
