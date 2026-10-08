# AZ-104 — Kompendium wiedzy administratora Azure

---
## 1. Azure RBAC: rola i zakres

Przypisanie RBAC łączy principal (użytkownik, grupa, service principal lub managed identity), rolę i scope. Rola odpowiada „co wolno”, scope „gdzie”. Uprawnienia dziedziczą się z góry w dół; przypisanie na VM nie pozwala zarządzać całym RG.

| Rola | Co daje | Ograniczenia |
| --- | --- | --- |
| Reader | Odczyt konfiguracji zasobów | Nie daje odczytu blobów ani zmiany konfiguracji. |
| Contributor | Zarządzanie zasobami | Nie daje prawa nadawania ról RBAC. |
| Owner | Zarządzanie zasobami i dostępem | Jest szersza niż potrzebna, gdy chodzi tylko o przydzielanie ról. |
| User Access Administrator | Zarządzanie dostępem RBAC | Nie jest ogólną rolą do tworzenia infrastruktury. |
| Network Contributor | Zarządzanie zasobami sieciowymi | Nie daje zarządzania dostępem ani dyskami VM. |
| Virtual Machine Contributor | Zarządzanie VM i określonymi zależnościami | Nie daje automatycznie prawa logowania do systemu ani tworzenia dowolnych zasobów. |
| Virtual Machine User Login | Logowanie użytkownika przez Entra | Nie daje zarządzania VM przez ARM. |
| Virtual Machine Administrator Login | Logowanie z uprawnieniami administratora | Nie zastępuje uprawnień zarządzania zasobem. |

Nadanie Reader komuś innemu wymaga roleAssignments/write. User Access Administrator i Role Based Access Control Administrator służą zarządzaniu dostępem. Owner również umożliwia nadawanie ról, lecz obejmuje dodatkowo zarządzanie zasobami. Zasada least privilege oznacza najwęższą wystarczającą rolę na odpowiednim scope.

Uprawnienia zwykle się sumują. Reader na RG nie ogranicza Owner odziedziczonego z subscription. „Bezpośrednio przypisany Owner” to co innego niż „ma efektywnie Owner”.

RBAC dla zasobów Azure i role katalogowe Entra to dwa systemy. Global Administrator nie staje się automatycznie Owner subskrypcji. Role w pierwotnym tenant nie przechodzą automatycznie do nowego tenant.

---
## 2. Role niestandardowe i ABAC

Custom role definiuje operacje i miejsca, w których można ją przypisywać. Samo umieszczenie subscription w assignableScopes nie nadaje nikomu roli. Nadal potrzebne jest role assignment.

| Pole | Znaczenie |
| --- | --- |
| Actions | Operacje management plane, np. odczyt konfiguracji lub utworzenie VM. |
| NotActions | Wyłączenia z Actions w tej konkretnej roli. |
| DataActions | Operacje data plane, np. odczyt blobów lub logowanie do VM. |
| NotDataActions | Wyłączenia z DataActions w tej roli. |
| AssignableScopes | Zakresy, w których wolno przypisać rolę. |

NotActions nie jest globalnym Deny. Jeśli inna rola daje wyłączoną operację, użytkownik nadal może ją wykonać.

Wildcard oznacza szeroki zbiór operacji. Microsoft.Network/virtualNetworks/* obejmuje odczyt, zapis i usuwanie. Microsoft.Storage/storageAccounts/read umożliwia odczyt konfiguracji konta storage; odczyt bloba należy do data plane.

Rolę można udostępnić w kilku subskrypcjach tego samego tenant przez odpowiednie assignableScopes. Role z DataActions mają dodatkowe ograniczenia assignableScopes, w szczególności dotyczące management groups.

Azure ABAC to warunki przy przypisaniu RBAC. Warunki mogą ograniczać dozwolone operacje na blobach według kontenera, ścieżki lub blob index tags. Warunki dotyczą Blob i Queue, nie ogólnej kontroli Azure Files lub Table.

Warunek ograniczający write nie musi ograniczać read. Condition działa na operacje wskazane w jego definicji. Druga, bezwarunkowa rola może zapewnić dodatkową drogę dostępu.

Storage Blob Data Reader również obsługuje warunki. Dobór roli zależy od wymaganych operacji: sam odczyt nie wymaga Contributor ani Owner.

---
## 3. Entra: użytkownicy, grupy i synchronizacja

Member i Guest opisują typ użytkownika w katalogu. Cloud-only i synchronized opisują źródło zarządzania kontem. Nie są to zamienne pary pojęć.

Dla użytkownika synchronizowanego część atrybutów, np. JobTitle w klasycznej konfiguracji Entra Connect, jest zarządzana w lokalnym AD. Ich zmiana odbywa się w katalogu zarządzającym atrybutem. UsageLocation jest atrybutem zarządzanym w chmurze i jest ważny przy licencjonowaniu.

| Rodzaj grupy / członkostwa | Zastosowanie |
| --- | --- |
| Security group | Dostęp i przypisywanie uprawnień. |
| Microsoft 365 group | Współpraca: m.in. SharePoint i powiązane zasoby. |
| Assigned | Członkostwo zmieniane ręcznie przez uprawnioną osobę. |
| Dynamic user | Reguła oparta na atrybutach użytkownika. |
| Dynamic device | Reguła oparta na atrybutach urządzenia; dotyczy security groups. |

Dynamiczne członkostwo minimalizuje ręczne dodawanie. Reguła dla Marketing we Francji wymaga obu warunków, np. (user.department -eq "Marketing") -and (user.country -eq "France"). OR wpuściłby także inne osoby.

Nie można ręcznie dopisać urządzenia do dynamic device group. W assigned group właściciel grupy może zarządzać członkostwem w granicach konfiguracji. Cloud Device Administrator nie oznacza automatycznie administratora grup.

Obsługa zagnieżdżania grup zależy od konkretnej funkcji. Zagnieżdżenie security groups może mieć znaczenie dla dostępu RBAC, ale group-based licensing obejmuje tylko bezpośrednich użytkowników. Microsoft 365 groups nie obsługują zwykłego zagnieżdżania grup tak jak security groups.

Naming policy dla Microsoft 365 groups może używać Department jako prefiksu. Group expiration dotyczy Microsoft 365 groups, również grup z dynamic user membership, a nie zwykłych security groups.

Custom security attributes mają odrębne role. Attribute Definition Administrator definiuje atrybuty; Attribute Assignment Administrator przypisuje wartości. Global Administrator nie otrzymuje automatycznie pełnego dostępu do tych atrybutów.

---
## 4. Goście, licencje, SSPR i governance tożsamości

Tworzenie B2B guests odbywa się przez invitation workflow: Bulk invite users lub New-MgInvitation. Bulk create users i New-MgUser nie zastępują procesu zapraszania zewnętrznej tożsamości. Zarządzanie zaproszeniami w PowerShell obsługuje Microsoft Graph.

External collaboration settings > Collaboration restrictions pozwala ograniczyć zaproszenia do dozwolonych domen przez allowlistę. Guest access restrictions ograniczają widoczność katalogu po zaproszeniu. Cross-tenant access settings regulują inne aspekty dostępu i zaufania między tenantami.

Group-based licensing obejmuje bezpośrednich user members, nie użytkowników ukrytych w nested groups. Cofnięcie przypisania bezpośredniego nie usuwa licencji odziedziczonej z grupy. Usunięcie licencji odziedziczonej wymaga zmiany członkostwa lub przypisania licencji do grupy. Usunięcie użytkownika zwalnia jego przypisania. Usunięcie grupy z przypisanymi licencjami wymaga wcześniejszego usunięcia tych przypisań.

SSPR: tryby None, Selected, All. Selected obejmuje wskazaną grupę; użytkownik zostaje objęty SSPR przez członkostwo w grupie. Metody uwierzytelniania konfiguruje się obecnie przez Authentication methods policy. Dla hybrydowego resetu hasła znaczenie ma password writeback.

Utworzenie nowego tenant: twórca zostaje początkowym Global Administrator w nowym katalogu. Pozostali administratorzy starego tenant nie otrzymują tam praw automatycznie.

Access review umożliwia okresowy przegląd zasadności dostępu. Definicja obejmuje scope, typ użytkowników, reviewers i sposób zastosowania wyników. Samo wykonanie review nie oznacza automatycznego odebrania dostępu.

Access package: kto może wnioskować, do jakich resources daje dostęp i kiedy wygasa. Wygaśnięcie przypisania i usunięcie konta guest to różne daty. Jeżeli assignment trwa 365 dni, a guest lifecycle usuwa konto po kolejnych 30, wynik wynosi 395 dni, o ile użytkownik nie ma innych przesłanek zachowania konta.

Ograniczenie dostępu do Entra administration portal dotyczy interfejsu katalogowego. Nie odbiera praw przez Graph/PowerShell i nie blokuje całego Azure portal. isAssignableToRole dotyczy przypisywania ról katalogowych Entra, a nie ogólnego prawa grupy do otrzymania Azure RBAC.

---
## 5. Policy, locks, tags i organizacja subskrypcji

Azure Policy ocenia lub wymusza zgodność konfiguracji. RBAC określa, kto może wykonać operację. Lock zabezpiecza przed określonymi zmianami management plane. To trzy różne mechanizmy.

| Mechanizm | Reguła do zapamiętania |
| --- | --- |
| CanNotDelete lock | Pozwala czytać i zmieniać; blokuje usuwanie. |
| ReadOnly lock | Blokuje zmiany management plane, również część operacji realizowanych jako POST. |
| Tags | Nie dziedziczą się automatycznie z RG na zasoby. |
| Policy assignment | Scope określa objęte zasoby; notScopes wyłącza podzakresy. |
| Policy remediation | Naprawa istniejących zasobów wymaga właściwej polityki i zadania naprawczego. |

Lock dziedziczy się do zasobów podrzędnych. Owner nie ignoruje locka tylko dlatego, że ma pełną rolę; uprawniona osoba może najpierw usunąć lock. Lock nie jest ogólną blokadą operacji data plane, np. wszystkich zapisów blobów.

Efekty Policy: Audit raportuje niezgodność; Deny blokuje niezgodny request; Append dodaje pola do requestu; Modify może zmieniać pola i obsługuje remediation; DeployIfNotExists wdraża brakującą konfigurację przy spełnieniu warunków. Append nie uzupełnia automatycznie istniejących zasobów.

Przypisanie roli zarządzania dostępem na root management group może objąć istniejące i przyszłe subskrypcje pod tą hierarchią. Policy również może działać na management group. RG location nie narzuca regionu wszystkim zasobom w grupie.

Koszty: budget służy monitorowaniu kosztów i uruchamianiu powiadomień/akcji; sam nie jest automatycznym twardym limitem wyłączającym wszystkie usługi. Azure Advisor podpowiada optymalizacje. Cost analysis pomaga znaleźć źródło wydatków.

---
## 6. Storage: management plane, data plane i SAS

Najważniejsze rozróżnienie: zarządzanie kontem storage nie jest tym samym co odczyt jego danych.

| Potrzeba | Mechanizm |
| --- | --- |
| Odczytać bloby przez Entra | Storage Blob Data Reader. |
| Czytać, zapisywać i usuwać bloby | Storage Blob Data Contributor. |
| Zarządzać blob data i określonymi prawami danych | Storage Blob Data Owner; odrębna rola od Owner konta. |
| Obejrzeć konto w portalu | Reader na odpowiednim scope. |
| Listować i regenerować access keys | Storage Account Key Operator Service Role. |
| Tymczasowy ograniczony dostęp | SAS o minimalnym zakresie i czasie. |

Do uploadu przez portal z Entra typowy zestaw to Reader plus Storage Blob Data Contributor. Reader daje nawigację po management plane, data role daje zapis. Storage Account Contributor nie jest bezpośrednią rolą do blob data, lecz może dawać dostęp do kluczy, a przez nie pośrednio do danych, jeśli Shared Key jest dozwolony.

Access key daje szeroki dostęp do danych konta, niezależnie od indywidualnych ról danych. Jeśli Shared Key access jest wyłączony, klucz nie zadziała jako metoda autoryzacji; SAS podpisane kluczem też podlegają tej blokadzie dla objętych usług.

SAS ogranicza usługę, zasób, permissions, czas, protokół, opcjonalnie IP. Dla account SAS: resource types Service, Container, Object są odrębnymi poziomami. Listowanie kontenera wymaga zakresu pozwalającego na tę operację. Pobranie znanego bloba nie wymaga List.

Rodzaje SAS: account SAS, service SAS i user delegation SAS. User delegation SAS dla Blob opiera się na Entra; service/account SAS opiera się na access key. Stored access policy może sterować powiązanym service SAS, ale nie zastępuje tokenu. Kontener obsługuje maksymalnie 5 stored access policies.

SAS expiry policy: ustawienie limitu 7 dni jest czymś innym niż lifecycle danych. Obecna konfiguracja obsługuje Log oraz Block dla naruszeń. Ostrzeżenie w kreatorze nie oznacza blokowania użycia tokenu poza limitem.

---
## 7. Azure Files i dostęp hybrydowy

Azure Files to zarządzany file share. Blob container to magazyn obiektowy. Share nie jest folderem w kontenerze blob.

SMB identity-based access wymaga prawidłowego źródła uwierzytelniania, uprawnień share-level i uprawnień do katalogów/plików. Dla share-level używa się ról Storage File Data SMB Share Reader, Contributor lub Elevated Contributor. Elevated Contributor pozwala także modyfikować określone uprawnienia plików.

| Warstwa | Wymaganie |
| --- | --- |
| Authentication | Czy konto jest skonfigurowane dla AD DS, Entra Domain Services lub właściwego wariantu Entra Kerberos? |
| Share authorization | Czy identity ma rolę SMB share lub właściwe default share-level permission? |
| Directory/file permissions | Czy NTFS ACL pozwala na operację? |
| Network | Czy klient ma łączność, DNS i dostęp do SMB? |

W scenariuszu opartym na on-prem AD DS z indywidualnymi przypisaniami RBAC liczy się synchronizacja tożsamości do Entra. Użytkownik z niesynchronizowanego OU nie uzyskuje automatycznie poprawnego przypisania tylko dlatego, że jego grupa została zsynchronizowana.

Default share-level permissions dotyczą uwierzytelnionych identity właściwego źródła, nie dowolnego cloud-only użytkownika. Wymagania synchronizacji użytkowników zależą od wariantu uwierzytelniania i wykorzystania default permissions.

RBAC-based SMB access wymaga konfiguracji identity-based authentication konta storage. Private Endpoint zapewnia sieć, HNS zapewnia model przestrzeni nazw, SAS zapewnia inną metodę delegacji. Żaden z nich nie zastępuje wymaganej konfiguracji uwierzytelniania SMB.

Hierarchia: Azure Files ma katalogi i podkatalogi. Blob może mieć nazwy z „/”, ale prawdziwą hierarchiczną przestrzeń nazw Azure Data Lake Storage Gen2 zapewnia HNS. HNS nie jest potrzebny do katalogów Azure Files.

---
## 8. Redundancja i replikacja storage

Redundancja chroni przed awarią infrastruktury. Nie zastępuje backupu po usunięciu lub uszkodzeniu danych.

| Opcja | Gdzie są kopie | Odczyt secondary bez failover |
| --- | --- | --- |
| LRS | Trzy kopie w jednej lokalizacji regionu | Nie dotyczy. |
| ZRS | Trzy availability zones w primary region | Nie dotyczy. |
| GRS | Primary lokalnie, asynchronicznie do secondary region | Nie. |
| RA-GRS | GRS z read access do secondary | Tak, dla obsługiwanych usług. |
| GZRS | Primary między zones, asynchronicznie do secondary region | Nie. |
| RA-GZRS | GZRS z read access do secondary | Tak, dla obsługiwanych usług. |

Primary replication jest synchroniczna w obrębie właściwego lokalnego lub strefowego modelu; geo replication jest asynchroniczna. Failover może więc wiązać się z utratą najnowszych niezreplikowanych danych. RA oznacza dodatkowy odczyt, nie aktywny zapis do obu regionów.

GRS wybiera secondary według modelu Azure, nie dowolnego regionu wskazanego przez klienta. Replikacja block blobs do wskazanego regionu jest możliwa przez object replication pomiędzy właściwymi kontami i kontenerami.

Object replication jest asynchroniczną replikacją block blobs. Wymaga wspieranych typów kont i konfiguracji, m.in. versioning; change feed po stronie source. BlobStorage i premium BlockBlobStorage to różne typy kont. General-purpose v2 i premium BlockBlobStorage to właściwe typy dla object replication.

Konwersja redundancy zależy od typu konta, regionu i aktualnej konfiguracji. Przejście LRS > ZRS zależy od wsparcia direct conversion/live migration dla danego konta. Dla kont geo-redundant może być potrzebna zmiana pośrednia.

Archive nie jest dostępny we wszystkich kombinacjach redundancy. Klasyczny Archive dla standard block blobs obsługuje LRS, GRS, RA-GRS, a nie ZRS/GZRS/RA-GZRS. Premium BlockBlobStorage nie jest ogólnym wyborem do Hot/Cool/Archive tiering.

---
## 9. Blob tiers, lifecycle i ochrona danych

Hot: częsty dostęp. Cool: rzadszy. Cold: jeszcze rzadszy dostęp online. Archive: najtańsze przechowywanie dla odpowiednich danych, ale offline i wymagające rehydration przed odczytem. Tańszy storage może oznaczać droższy odczyt i opłaty za zbyt wczesne usunięcie.

Lifecycle management działa na podstawie warunków wieku i filtrów, a nie ręcznej oceny wartości pliku. Konfiguracja lifecycle rozdziela baseBlob, version i snapshot. Rule dotycząca versions nie obejmuje automatycznie snapshots.

| Wymaganie | Właściwe pole / decyzja |
| --- | --- |
| Nie zmieniano od N dni | Warunek od last modification. |
| Wersja starsza niż N dni | Warunek od creation dla wersji. |
| Odroczenie archiwizacji po rehydration | Warunek od last tier change, jeśli obsługiwany w regule. |
| Tylko container1 | prefixMatch zawierający container1/. |
| Nazwy zaczynające się finance | prefixMatch np. container1/finance. |

Kilka reguł może obejmować jeden blob. Jeżeli kilka akcji jest równocześnie dopuszczalnych, preferowana jest najtańsza: Delete > Archive > Cold > Cool. Blob nie musi przechodzić kolejno przez wszystkie tiers. Inna reguła może usunąć go wcześniej.

Soft delete pozwala odtworzyć usunięte dane w okresie retencji. Versioning zachowuje wersje blobów. Snapshot jest kopią stanu w konkretnym momencie. Point-in-time restore ma własny okres i warunki; retencja 6 dni nie daje prawa powrotu o 7 dni.

Blob inventory służy tworzeniu raportu zasobów, np. codziennego CSV. Filtr prefixMatch i blobTypes odpowiadają, co trafia do raportu. Inventory nie jest backupem ani lifecycle rule.

---
## 10. Encryption, immutability i klucze storage

Encryption at rest chroni dane w spoczynku. TLS chroni transport. SAS steruje delegowanym dostępem. Żaden z tych mechanizmów nie jest zamiennikiem pozostałych.

Microsoft-managed keys są zarządzane przez platformę. Customer-managed keys pozwalają klientowi kontrolować właściwy klucz w Key Vault lub Managed HSM. Dla Azure Storage CMK obsługiwane są RSA/RSA-HSM 2048, 3072 i 4096 bitów; EC nie jest właściwym wyborem.

Encryption scope umożliwia inne ustawienia szyfrowania dla kontenera lub pojedynczych blobów wewnątrz konta. Encryption scope musi istnieć przed konfiguracją jego użycia. Encryption scopes dotyczą Blob, nie Files, Queues czy Tables.

| Mechanizm niezmienności | Jak działa |
| --- | --- |
| Time-based retention | Chroni przez zdefiniowany czas. |
| Legal hold | Chroni do czasu zdjęcia hold; nie zależy wyłącznie od wieku danych. |
| Soft delete | Możliwość odzyskania po usunięciu, a nie zakaz modyfikacji. |

Na poziomie kontenera w omawianym modelu mogą współistnieć legal hold i time-based retention. Version-level WORM jest osobnym modelem konfiguracji immutability.

Storage ma dwa access keys, żeby umożliwić rotację bez jednoczesnego odcięcia wszystkich aplikacji. Rotacja polega na przełączeniu klientów na drugi klucz, regeneracji pierwszego i aktualizacji sekretów, a następnie analogicznej rotacji drugiego klucza. Samo zapisanie klucza w Key Vault nie tworzy automatycznego harmonogramu regeneracji.

Rotację storage access keys można zautomatyzować z Event Grid, Azure Function i aktualizacją sekretu w Key Vault. Sam Key Vault nie regeneruje wszystkich access keys bez skonfigurowanego mechanizmu rotacji.

Dostęp aplikacji do Key Vault: identity > permissions > sieć/DNS > odczyt. Vault nie musi znajdować się w tym samym RG lub regionie co Container App, o ile dostęp jest prawidłowo skonfigurowany.

---
## 11. Narzędzia transferu i pracy z danymi

AzCopy to CLI do transferu danych. Azure Storage Explorer to aplikacja graficzna do pracy z istniejącymi kontami i ich zawartością. Obydwa są dostępne dla Windows, Linux i macOS.

| Potrzeba | Wybór |
| --- | --- |
| Upload lokalnego folderu do Blob | azcopy copy z --recursive=true. |
| Synchronizacja zawartości | azcopy sync, ze zrozumieniem opcji usuwania. |
| Kopia blob-to-blob po stronie usługi | Odpowiednie operacje server-side copy. |
| GUI do blobów, shares, queues, tables | Storage Explorer. |
| Transfer przez wysłanie dysków | Azure Import/Export w scenariuszu obsługiwanym przez usługę. |

Składnia: azcopy copy './folder' 'https://konto.blob.core.windows.net/container?<SAS>' --recursive=true. SAS w URL stanowi sekret umożliwiający dostęp w granicach tokenu.

az storage blob copy realizuje kopiowanie z obiektu źródłowego, a nie upload lokalnego pliku. copy i sync mają inne cele; sync może porównywać stan i opcjonalnie usuwać zawartość destination.

Uwierzytelnianie AzCopy zależy od pary usług i rodzaju operacji. Obsługiwane metody autoryzacji Azure Files zależą od rodzaju operacji. Przy blob-to-file copy obie strony muszą używać metod uwierzytelniania obsługiwanych dla tej operacji.

Import/Export przy imporcie obsługuje Blob Storage i Azure Files. Nie importuje bezpośrednio do SQL Database, Cosmos DB, VM ani Storage Sync Service. Azure Data Lake Storage Gen1 i Blob z HNS (Gen2) to różne rozwiązania; możliwości transferu zależą od konkretnej usługi.

Storage Explorer potrafi tworzyć zasoby wewnątrz istniejącego konta, np. containers i shares. Nie jest narzędziem do provisioningu nowego storage account. Provisioning konta obsługują ARM/Bicep, CLI, PowerShell i portal.

---
## 12. Virtual Machines: host, rozmiar i zależności

Redeploy przenosi VM na inny host Azure, zachowując właściwą konfigurację i persistent disks. Powoduje przerwę; dane temporary disk mogą zostać utracone. Reapply ponownie stosuje stan konfiguracji VM. One-time update instaluje aktualizacje i nie jest poleceniem migracji hosta.

Zmiana subskrypcji lub RG zmienia organizację zasobów, a nie jest sposobem natychmiastowego opuszczenia hosta objętego maintenance. Przeniesienie do innego regionu jest inną operacją niż zwykły ARM move.

Zmiana rozmiaru VM zależy od dostępności SKU, quota, regionu i hardware cluster. Gdy rozmiar nie jest dostępny na aktualnym klastrze, deallocate może odblokować inne opcje. Dla availability set może być potrzebna deallocation wszystkich VM w tym set. Shutdown w gościu nie jest tym samym co Azure Stop (deallocate).

| Pojęcie | Rola |
| --- | --- |
| Availability set | Rozdział VM na fault domains i update domains. |
| Availability zones | Rozdział między fizycznie odseparowanymi zones w regionie. |
| VM scale set | Zarządzanie i skalowanie grupy VM. |
| Proximity placement group | Bliskość fizyczna dla niskiej latencji; sama nie daje HA. |

PPG musi pasować regionem do compute. Łączenie niskiej latencji z odpornością strefową wymaga świadomego projektu; bliskość i rozproszenie nie oznaczają tego samego.

NIC musi być w tej samej subskrypcji i regionie co VM; może być w innym RG. Przy wielu NIC obowiązują dodatkowe ograniczenia, m.in. obsługiwany rozmiar VM i wspólny VNet. Możliwość dodania NIC nie wynika tylko z pasującego RG.

Move do innej subskrypcji wymaga uwzględnienia zależności i wsparcia przenoszenia dla każdego zasobu. Typowy zestaw zależności VM z managed disks obejmuje VM, disks, NIC i powiązany VNet; storage account jest zależnością przy odpowiednich konfiguracjach unmanaged disks, a nie automatycznie przy każdym managed disk.

---
## 13. Dyski, obrazy i szyfrowanie VM

Managed disk jest zasobem Azure zarządzanym przez platformę. Ephemeral OS disk ma odmienny model trwałości i nie jest ogólnym wyborem dla VM wymagającej zachowania lokalnych zmian OS po reimage.

| Szyfrowanie | Warstwa |
| --- | --- |
| Server-side encryption (SSE) | Szyfrowanie managed disks w usłudze storage. |
| Encryption at host | Szyfrowanie na hoście, także temporary disks i caches w obsługiwanych konfiguracjach. |
| Azure Disk Encryption (ADE) | BitLocker / DM-Crypt w systemie gościa; integracja z Key Vault. |

Encryption at host jest ważnym mechanizmem ochrony VM. Azure Disk Encryption (ADE) jest zaplanowane do wycofania 15 września 2028. Microsoft kieruje nowe VM do encryption at host. ADE nie jest docelowym mechanizmem dla nowych standardowych wdrożeń VM.

ADE z KEK: klucz RSA w Key Vault, konfiguracja vault do volume encryption i extension, np. Set-AzVMDiskEncryptionExtension. Secret i key nie są zamienne. Wsparcie ADE zależy od dysków, OS i funkcji; ograniczenia obejmują m.in. ephemeral OS disks, niektóre konfiguracje Write Accelerator oraz dynamic volumes.

Read-only host caching może poprawiać odczyt. Read/write caching wprowadza inne właściwości trwałości i nie zawsze nadaje się do danych krytycznych. Cache i redundancy pełnią różne funkcje.

Dobór dysku: workload, IOPS, throughput, latency, rozmiar i zgodność VM. Premium SSD może być właściwy w podanych opcjach, lecz zdanie „najwyższa wydajność zawsze Premium SSD” jest błędne; istnieją Premium SSD v2 i Ultra Disk. ZRS na obsługiwanym dysku służy odporności strefowej.

Azure Compute Gallery wymaga zgodności OS, architecture, Hyper-V generation i OS state. Specialized zawiera skonfigurowany stan systemu; Generalized wymaga przygotowania obrazu. Gen2 source nie pasuje do definicji Gen1. Recommended vCPU range w definicji jest wskazówką, nie automatycznym zakazem użycia innej liczby vCPU.

---
## 14. ARM i Bicep: czytanie deploymentu

Deployment scope określa poziom, na którym wykonywane jest wdrożenie. Resource groups są zasobami subscription-level. Jeżeli template tworzy RG, a następnie storage w tym RG, uruchom deployment na poziomie subscription.

| Scope | PowerShell / Azure CLI |
| --- | --- |
| Resource group | New-AzResourceGroupDeployment / az deployment group create. |
| Subscription | New-AzSubscriptionDeployment (alias New-AzDeployment) / az deployment sub create. |
| Management group | New-AzManagementGroupDeployment / az deployment mg create. |
| Tenant | New-AzTenantDeployment / az deployment tenant create. |

New-AzDeployment i New-AzSubscriptionDeployment są nazwami cmdletu/aliasu dla deploymentu subscription, a nie dwiema różnymi warstwami.

Location deploymentu na subscription scope określa miejsce metadanych wdrożenia. Nie nadpisuje location zasobów z template. RG location również nie narzuca automatycznie regionu VM lub kont storage. resourceGroup().location odczytuje region konkretnej grupy.

copyIndex() zaczyna od 0, chyba że podano offset. Count 3 oznacza indeksy 0, 1, 2. Liczba zasobów w pętli, liczba wszystkich resources i liczba nowo utworzonych zasobów są odrębnymi wielkościami. Utworzenie RG przez osobne polecenie zwiększa liczbę zasobów powstałych w całym scenariuszu.

Parameters przychodzą z zewnątrz; variables są obliczane w template. Variable nie może być przekazana jako deployment parameter bez zmiany template. resourceId() bez wskazanego innego RG zwykle odnosi się do aktualnego scope.

Zależności: VNet > NIC > VM > VM extension. VM references NIC; NIC może potrzebować VNet, NSG i Public IP. dependsOn wskazuje istniejącą zależność, nie nadaje permissions. Bicep często wywnioskuje dependency z odwołania do symbolu.

W Bicep targetScope określa poziom deploymentu, a scope na module kieruje wdrożenie do odpowiedniego RG/subscription. Cross-scope deployment konta storage zwykle wymaga module. Dopuszczalność scope na resource zależy od typu zasobu.

Incremental zachowuje zasoby spoza template. Historyczny Complete na RG usuwa kwalifikujące się zasoby pominięte w template; lock może uniemożliwić usunięcie. what-if przedstawia prognozowane zmiany wdrożenia. Deployment stacks obsługują zarządzanie grupą zasobów i kontrolę usuwania zasobów przestających być zarządzane.

---
## 15. ACR: obrazy, identity i funkcje Premium

Azure Container Registry przechowuje obrazy i artefakty. Rejestr nie uruchamia aplikacji. Container Instance, Container App lub AKS pobiera obraz własną tożsamością.

| Potrzeba | Wybór |
| --- | --- |
| Utworzyć registry | az acr create. |
| Wysłać lokalny obraz | Tag zgodny z login server, login i docker push. |
| Pobierać obrazy w klasycznym trybie RBAC | AcrPull na identity pobierającego. |
| Geo-replication | Premium. |
| Private Endpoint | Premium. |
| Dedicated data endpoints | Premium. |
| ACR Tasks | Dostępne w Basic, Standard i Premium z różnymi limitami. |

Image reference, authentication, authorization i network są odrębnymi warunkami skutecznego pobierania obrazu. Nadanie AcrPull zasobowi ACR Tasks nie rozwiązuje braku uprawnień identity używanej przez ACI. Private Endpoint nie zastępuje loginu. Dedicated endpoint nie nadaje dostępu.

Admin user zapewnia username/password; username jest nazwą registry, hasło jednym z admin credentials. Managed identity i właściwe role pozwalają workload uwierzytelniać się bez współdzielonych credentials.

W ACR z trybem RBAC + ABAC Repository Permissions dobór ról repozytorium jest inny niż klasyczne AcrPull/AcrPush. Tryb uprawnień registry decyduje o tym, które role są honorowane.

W trybie ABAC rolą do pull jest Container Registry Repository Reader; Writer daje również zapis, a Contributor także usuwanie zawartości. Catalog Lister jest osobnym prawem do listowania repozytoriów. Bez warunku ABAC nowa rola może obejmować całe registry.

Podpisywanie obrazu zapewnia weryfikację pochodzenia i integralności. CMK dotyczy szyfrowania danych registry, nie podpisania obrazu. Token dotyczy dostępu, nie automatycznego podpisu.

Docker Content Trust jest starszym mechanizmem podpisywania obrazów dla Premium registry. Od 31 maja 2026 nie można go włączać na nowych lub dotąd niewłączonych registry; usunięcie zaplanowano na 31 marca 2028. Nowy kierunek to Notary Project / Notation.

---
## 16. ACI i Container Apps

| Usługa | Najważniejsza cecha |
| --- | --- |
| ACI | Uruchomienie container group bez zarządzania VM; brak wbudowanego automatycznego skalowania grup jak w Container Apps. |
| Container Apps | Managed environment, revisions, ingress i autoscaling, w tym event-driven KEDA i scale-to-zero przy odpowiedniej konfiguracji. |
| App Service containers | Hosting aplikacji web na planie App Service; funkcje i skalowanie zależą od planu. |

ACI obsługuje Windows i Linux. Wielokontenerowy container group w omawianym modelu wspierany jest dla Linux; Windows group ogranicza się do pojedynczego kontenera. Container Apps uruchamia Linux containers.

W ACI request oznacza przydział zasobów, a limit dopuszczalną maksymalną konsumpcję w ramach dostępnych zasobów grupy. Limit nie może być niższy niż request. Jeżeli nie ustawisz limitu, efektywny maksymalny przydział dla kontenera odpowiada request. Usunięcie explicit limit ogranicza wykorzystanie do request; nie zwiększa fizycznych zasobów grupy.

Public DNS name label w ACI wymaga public networking. Private networking nie tworzy publicznego endpointu tylko dlatego, że podano label scope reuse.

Container Apps environment z własnym VNet potrzebuje dedykowanej subnet. Rozmiar zależy od rodzaju environment, nie samego słowa „Consumption”. Consumption-only environment: minimum /23. Workload profiles environment: minimum /27, także gdy używa Consumption workload profile. Są różne reguły delegacji i rezerwacji IP.

Dostępna przestrzeń adresowa zależy od istniejących subnets i fragmentacji. Fakt, że VNet ma szeroki CIDR, nie oznacza, że zostało ciągłe wolne /23. Container Apps rezerwuje dodatkowe adresy ponad zwykłe 5 Azure IP.

Koszty: revisions reprezentują wersje konfiguracji aplikacji; single/multiple revision mode wpływa na ruch i rollout. Autoscaling jest konfigurowany przez min/max replicas i reguły. Scale-to-zero zależy od triggerów; nie jest bezwarunkową obietnicą dla każdego workload.

---
## 17. App Service: plan, autoscale, DNS i backup

App Service plan określa OS, region, compute i SKU. Kilka apps może dzielić plan i jego zasoby. Różne runtime nie oznaczają automatycznie osobnego planu, ale wymagania OS mogą wymusić rozdział.

ASP.NET .NET Framework wymaga Windows. Python w standardowym zarządzanym runtime wymaga Linux. PHP jest obecnie wspierane na Linux; PHP na Windows straciło wsparcie w listopadzie 2022. Dostępność Ruby zależy od oferty runtime lub konfiguracji własnego kontenera.

| Sytuacja | Mechanizm |
| --- | --- |
| Więcej CPU/RAM na instancję | Scale up. |
| Więcej instancji | Scale out. |
| CPU >80% | Rules-based autoscale z metric rule. |
| Traffic-driven scaling | App Service Automatic scaling w obsługiwanym planie. |
| TLS binding własnego certyfikatu | Właściwy private certificate, zwykle PFX/PKCS#12. |

Minimum, maximum, default instance count, metric aggregation, time window, step i cooldown mają oddzielne znaczenia. Przy utrzymującym się obciążeniu autoscale może ponownie zwiększyć liczbę instancji po cooldown. Nie musi za każdym razem czekać na nową pełną historię od zera. Nigdy nie przekroczy max. CPU max=100% nie oznacza automatycznie average CPU=100%.

Custom domain: TXT asuid dla domeny głównej lub `asuid.<subdomain>` weryfikuje własność. A record lub CNAME kieruje ruch. TXT nie zastępuje routingu DNS. Autoscale i deployment slots w klasycznym modelu wymagają co najmniej Standard; dostępność konkretnej funkcji zależy od SKU.

VNet Integration służy outbound z aplikacji do VNet i peered networks. Nie zapewnia prywatnego inbound do app. Prywatny inbound zapewnia Private Endpoint lub odpowiednio skonfigurowany App Service Environment. NSG integration subnet nie staje się firewallem całego publicznego inbound app.

Custom backup App Service może zapisywać do storage account. _backup.filter w wwwroot wyklucza ścieżki. Backup configuration jest zależna od slotu; backup production nie oznacza, że test slot również miał backup. Istnieją też automatic backups o innym modelu.

---
## 18. VNet, subnets, peering i dostęp do PaaS

VNet jest siecią; subnet jest jej wydzielonym zakresem adresów. NSG i route table mogą być przypisane do subnet; NSG może być również przypisany do NIC. Route table nie jest przypisywana bezpośrednio do całego VNet ani VM.

IPv4 subnet /p ma 2^(32-p) adresów. Azure rezerwuje pierwsze 4 i ostatni: standardowo dostępnych jest 2^(32-p)-5. /25: 128-5=123. /26: 64-5=59. /24: 256-5=251. Dodatkowe rezerwacje usług zmniejszają faktyczny limit workload.

Przykład 10.0.1.0/24: .0-.3 i .255 są zarezerwowane. .3 nie nadaje się na statyczny prywatny IP VM. Adres spoza subnet nie może być przypisany jako prywatny adres NIC w tej subnet.

Peering łączy VNets przez Microsoft backbone. Możliwy jest między regionami, subskrypcjami i tenantami przy odpowiednich permissions. Address spaces nie mogą się nakładać. Azure Public, Government i China to odrębne clouds; zwykły VNet peering nie łączy ich między sobą.

Peering nie jest transitive: A-B i B-C nie tworzy automatycznie A-C. Routing przez NVA lub hub wymaga dodatkowej konfiguracji. Route table sama nie tworzy peering.

| Mechanizm | Co daje | Endpoint usługi |
| --- | --- | --- |
| Service Endpoint | Tożsamość subnet i dostęp do wspieranej usługi przez backbone | Pozostaje publiczny endpoint. |
| Private Endpoint | Prywatny IP dla konkretnego PaaS resource/subresource w VNet | Prywatna ścieżka; wymaga właściwego DNS. |
| NSG | Filtrowanie przepływów | Nie tworzy endpointu ani permissions do danych. |

 ruch przez Microsoft backbone nie jest wyłączną cechą Private Endpoint. Service Endpoint także spełnia taki warunek. Wymóg private IP wskazuje natomiast na Private Endpoint.

Service endpoint policy może ograniczać dozwolone storage resources; obowiązuje jej scope i region. Service endpoint nie jest oddzielnym endpointem dla każdego storage account. Endpoint konfiguruje się dla usługi na subnet.

Storage firewall: selected networks plus subnet rules lub dozwolone public client IP. Reguła IP dla klienta spoza Azure odnosi się do jego publicznego egress IP. Dla VM w tym samym regionie co storage reguła public IP VM nie jest właściwym mechanizmem dostępu; stosowane są reguły VNet/service endpoint lub private access. Private Endpoint nie wyłącza automatycznie public endpoint. Firewall i RBAC muszą osobno pozwolić na operację.

---
## 19. NSG: ocena przepływu krok po kroku

NSG ocenia source, destination, source port, destination port, protocol, direction i priority. Niższa liczba priority wygrywa. Przetwarzanie kończy się na pierwszej pasującej regule.

NSG jest stateful: odpowiedź dla dozwolonego połączenia nie potrzebuje oddzielnego symetrycznego allow. Zmiana reguł może nie zerwać już istniejącego połączenia; nowa decyzja jest oceniana dla nowych przepływów.

| Reguły domyślne | Skutek |
| --- | --- |
| AllowVNetInBound / OutBound | Pozwalają na odpowiedni ruch w obrębie tagu VirtualNetwork. |
| AllowAzureLoadBalancerInBound | Pozwala na ruch probe od platformy. |
| DenyAllInBound | Reszta inbound zablokowana. |
| AllowInternetOutBound | Domyślnie pozwala na odpowiedni outbound internet. |
| DenyAllOutBound | Reszta outbound zablokowana. |

Inbound przechodzi kontrolę subnet i NIC. Outbound również musi przejść obie warstwy. Allow w jednym NSG nie przebija Deny w drugim. NSG na subnet obejmuje tę subnet, nie automatycznie każdą VM w VNet.

RDP VM1 > VM2: source port klienta zwykle ephemeral, destination port 3389. Outbound deny z destination port 3389 blokuje inicjowanie standardowego RDP z VM1 do wskazanego destination IP/scope. Deny source port 3389 nie opisuje typowego inicjowanego połączenia klienta.

AzureLoadBalancer service tag dotyczy health probes, nie dowolnego klienta korzystającego z LB. Allow probe nie gwarantuje dostępu klienta 131.107.100.50 do TCP 443. Łączność klienta zależy od reguł dla jego source IP, backend port i stanu health probe.

Service tag jest utrzymywaną przez Microsoft grupą prefixów usługi, np. AzureKeyVault. ASG grupuje VM NIC według roli aplikacyjnej. AzureKeyVault tag nie ogranicza sam z siebie do jednego vault. Service tag nie jest uniwersalną metodą precyzyjnego blokowania całego Azure portal; taki cel wymaga analizy używanych usług i endpointów.

---
## 20. Routing, NVA, VPN i ExpressRoute

Routing wybiera drogę; NSG decyduje o przepływie. Sama reguła Allow nie zmienia next hop. UDR nie nadaje aplikacji dostępu do danych.

Route selection zaczyna od najdłuższego pasującego prefixu. Dla identycznych prefixów typowy porządek to UDR > BGP > system route, z wyjątkami dla szczególnych tras platformy. Bardziej szczegółowy prefix ma pierwszeństwo niezależnie od uproszczonej hierarchii typów tras.

Next hop Virtual appliance pozwala wskazać IP NVA/firewalla. UDR kojarzy się z subnet w tym samym regionie i subskrypcji. NVA potrzebuje IP forwarding na NIC i przekazywania ruchu w OS/appliance. Działanie połączenia wymaga również poprawnej drogi powrotnej.

Gateway transit wymaga Allow gateway transit w VNet z gateway oraz Use remote gateways w korzystającym peer. Nie wystarczy sam peering. Pozwala użyć istniejącego VPN gateway zamiast kupować kolejny. Korzystanie z remote gateway podlega ograniczeniom współistnienia z lokalnym gateway.

| Połączenie | Znaczenie |
| --- | --- |
| Site-to-site VPN | Sieć on-prem do Azure przez IPsec/IKE. |
| Point-to-site VPN | Pojedynczy klient do sieci Azure. |
| ExpressRoute | Prywatna łączność przez operatora; nie jest VNet peering. |

Route-based S2S VPN typowo używa IKEv2/IPsec. Starsze policy-based scenariusze używają IKEv1. P2S VPN ma odrębne warianty protokołów.

Po zmianie peering/topology Windows P2S client może wymagać ponownego pobrania i instalacji konfiguracji, żeby dostać nowe routes. Nieaktualne routes klienta P2S mogą uniemożliwić dostęp do nowej sieci mimo poprawnie działającego S2S.

Dobór ExpressRoute SKU zależy od throughput, zones, FastPath i kosztu. ErGw3AZ jest przykładem SKU obsługującego 10 Gbps, availability zones i FastPath. SKU różnią się możliwościami i limitami; jedna nazwa nie opisuje wszystkich wariantów wymagań.

---
## 21. DNS i Load Balancer

Azure DNS public obsługuje publiczne rekordy domeny, ale utworzenie zone nie czyni Azure rejestratorem domeny. Public delegacja wymaga ustawienia właściwych nameservers u rejestratora. Private DNS zone działa dla linked VNets.

Auto-registration w Private DNS zone dodaje rekordy VM private IP dla linked VNet, jeśli registration jest włączone. Nie tworzy automatycznie publicznych rekordów dlatego, że użytkownik jest Owner public zone. Usługi PaaS mają odrębne mechanizmy konfiguracji rekordów DNS.

Custom DNS: VM korzysta z ustawień DNS VNet/NIC, a nie z dowolnego serwera DNS w sąsiedniej subnet. Po zmianie konfiguracji może być potrzebne odświeżenie klienta/restart. AD DS clients powinny rozwiązywać nazwy przez DNS obsługujący domenę.

| LB setting | Funkcja |
| --- | --- |
| Health probe | Czy backend jest zdrowy i kwalifikuje się do nowych połączeń. |
| Load balancing rule | Mapowanie frontend IP/port na backend. |
| Session persistence | Affinity do backendu. |
| Idle timeout | Czas bezczynności połączenia. |
| Floating IP | Specjalny model przepływu/backend mapping, nie zwykła sticky session. |

Default distribution: hash 5-tuple (source IP, source port, destination IP, destination port, protocol). Client IP persistence: 2-tuple source IP + destination IP. Client IP and protocol: 3-tuple z protocol. Oba warianty persistence zapewniają affinity według zdefiniowanych składników hasha.

Affinity nie jest gwarancją wiecznego utrzymania tego samego backendu po zmianie health lub składu pool. Klienci za wspólnym NAT mogą trafiać na ten sam backend, co wpływa na rozkład.

Standard Load Balancer działa na L4 TCP/UDP; Application Gateway na HTTP/HTTPS L7. Basic Load Balancer został wycofany 30 września 2025. Ograniczenie backend pool do jednego availability set/VMSS było właściwością Basic, a nie ogólną regułą Standard.

Public IP jest kojarzony z frontend LB, NIC lub wspieranym gateway resource; nie bezpośrednio z VNet ani VM resource. Kwalifikacja konkretnego IP zależy od SKU, version, region i allocation.

---
## 22. Bastion i Firewall

Bastion umożliwia RDP/SSH do VM po prywatnym IP bez wystawiania publicznych portów tej VM. Nie jest usługą ochrony dostępu do App Service lub ogólnym firewallem dla wszystkich zasobów.

| Wymaganie w klasycznym Bastion | Reguła |
| --- | --- |
| Subnet | AzureBastionSubnet, minimum /26 dla obecnego dedykowanego wdrożenia. |
| Public IP | Standard, Static, IPv4, Regional w klasycznym wariancie publicznym. |
| Portal RDP/SSH | Dostępne w Basic. |
| Native client, host scaling, file transfer | Wymagają co najmniej Standard. |
| VMs w innych sieciach | Bezpośrednio peered VNets, również global peering. |

Istnieją współczesne warianty Bastion Developer i Premium, w tym private-only deployment. Wymóg public IP zależy od SKU i modelu wdrożenia. Wymagania zależą od konkretnego SKU i modelu wdrożenia.

Porty mają kierunek: klient > Bastion używa HTTPS 443; Bastion > VM używa RDP 3389 lub SSH 22, ewentualnie wspieranego custom port. NSG AzureBastionSubnet ma także wymagane przepływy platformowe. Samo otwarcie 443 na docelowej VM nie zapewni RDP.

Peering nie jest transitive, więc Bastion w A z peering A-B nie uzyskuje automatycznie dostępu do C tylko przez B-C. Skalowanie hosta wymaga obsługującego je SKU; subnet size również musi spełniać wymagania.

Azure Firewall: centralna kontrola ruchu. W tym modelu firewall i VNet muszą być w tym samym RG, regionie i subskrypcji; public IP może być w innym RG. Firewall Premium wymaga wspieranych Standard Static public IPv4. Zgodność public IP zależy od jego SKU, version i allocation.

Przekierowanie workload egress przez firewall wymaga UDR na workload subnet z next hop Virtual appliance do private IP firewalla. UDR dla workload egress przypisuje się do workload subnet; AzureFirewallSubnet ma odrębne wymagania routingu.

---
## 23. Azure Monitor, logi i alerty

Metrics to liczbowe serie czasowe; logs to rekordy analizowane m.in. KQL. Activity Log opisuje operacje control plane, np. zmianę konfiguracji lub usunięcie lock. Resource logs opisują działanie konkretnej usługi. Guest logs pochodzą z OS lub aplikacji VM.

| Potrzeba | Mechanizm |
| --- | --- |
| VM events, performance counters | Azure Monitor Agent (AMA) i Data Collection Rule (DCR). |
| Wysyłanie resource logs | Diagnostic settings. |
| Analiza centralnych logów | Log Analytics workspace i KQL. |
| Archiwizacja logów | Storage destination w obsługiwanej konfiguracji. |
| Streaming do zewnętrznego systemu | Event Hubs. |
| Private network access do Monitor | AMPLS i Private Endpoint wraz z konfiguracją DNS. |

DCR określa źródła i sposób zbierania; DCE jest endpointem potrzebnym w określonych konfiguracjach. Nie każdy DCR wymaga oddzielnego DCE, ale niektóre źródła i prywatna łączność go wymagają. XPath filtruje Windows Event Logs przy zbieraniu. KQL analizuje już zebrane dane.

VM agent umożliwiający rozszerzenia nie jest tym samym co AMA zbierający telemetrię. Windows Azure Diagnostics extension nie jest właściwym współczesnym wyborem do wysyłania wymaganych Windows events i counters do wielu Log Analytics workspaces. W ARM sekret domain join dla JsonADDomainExtension trafia do protectedSettings, nie jawnego settings. Custom Script Extension instaluje np. NGINX po utworzeniu VM/VMSS; samo Publish-AzVMDscConfiguration publikuje konfigurację, ale jej nie stosuje. Rozszerzenie wykonujące konfigurację potrzebuje działającej VM.

Alert rule: scope + condition + action group. Action group zawiera emails i akcje, np. Azure Function. Alert processing rule może suppress notifications w określonym czasie; alert nadal może zostać utworzony i widoczny. Nie jest to wyłączenie logowania.

Alert state użytkownika New / Acknowledged / Closed jest inny niż monitor condition Fired / Resolved. Closed alert można ponownie oznaczyć New lub Acknowledged. Ręczne zamknięcie nie naprawia przyczyny alarmu.

Activity log alert na RG obejmuje odpowiednie operacje resources w scope. Tag na VM i attach disk są management operations; tag RG nie jest operacją na samej VM.

Przykłady KQL: Event | search "error". Dla Activity Logs: AzureActivity | where Level == "Critical" | project TimeGenerated, OperationNameValue, _ResourceId. Operator == oznacza równość; „is” nie jest poprawnym operatorem równości w KQL.

Centralizacja logów z wielu subscriptions polega na wysyłaniu Activity Logs każdej subskrypcji do wspólnego workspace. Application Insights Profiler zbiera traces wydajności aplikacji, nie zastępuje Activity Log.

---
## 24. Diagnostyka sieci i dodatkowe sygnały

| Narzędzie / sygnał | Pytanie, na które odpowiada |
| --- | --- |
| IP flow verify | Czy reguła NSG pozwala na dany przepływ i która reguła decyduje? |
| Effective security rules | Jaki jest zestaw efektywnych reguł dla NIC/VM? |
| Connection troubleshoot | Czy źródło dociera do celu; gdzie może być problem? |
| Connection Monitor | Jak zmienia się dostępność i latencja między endpoints? |
| Network Insights | Widok monitoringu i topologii zasobów sieciowych. |
| Flow logs + Traffic Analytics | Jakie przepływy występują i jak wygląda użycie sieci? |

Gdy problem dotyczy blokady portu 33000, IP flow verify sprawdza decyzję NSG. Connection troubleshoot sprawdza szerszą łączność. Sam wykres sieci nie dowodzi poprawnej drogi konkretnego połączenia.

Connection Monitor może obejmować wiele endpoints, test groups i regionów; nie trzeba automatycznie tworzyć osobnego monitora na każdy region. Liczba monitorów zależy od limitów endpoints i test groups.

Traffic Analytics potrzebuje flow logs. Starszym mechanizmem są NSG flow logs; nowe konfiguracje wykorzystują VNet flow logs. Od 30 czerwca 2025 nie można tworzyć nowych NSG flow logs; ich wycofanie zaplanowano na 30 września 2027.

Diagnostic settings VM nie zapewnia samo w sobie kompletu flow records sieci. VM Insights pokazuje monitorowanie VM, a nie automatycznie wszystkie wymagane flow records.

ExpressRoute Network Insights służy do widoku circuits, gateways, peering, availability i throughput. DCR konfiguruje collection, nie jest gotowym dashboardem topology.

Stream Analytics: Backlogged Input Events oznacza input czekający na przetworzenie. Late Input Events i Out-of-Order Events opisują warunki czasowe. Output Events oznacza wynikowe rekordy, a nie backlog.

Storage routing preference: Microsoft global network i Internet routing to decyzja o drodze ruchu do public endpoint. Nie jest to storage firewall, RBAC ani Private Endpoint. Microsoft global network routing preference kieruje ruch przez najbliższy właściwy Microsoft POP; uprawnienia danych nie określają tej drogi.

---
## 25. Backup, vaults i retencja

Typ vault, region i backup policy muszą odpowiadać wymaganiom chronionego workload. Nie każda usługa z nazwą „Backup” obsługuje każdy zasób.

| Workload | Vault / mechanizm |
| --- | --- |
| Azure VM | Recovery Services vault. |
| Azure Files | Recovery Services vault dla omawianego modelu ochrony. |
| Azure managed disk | Backup vault, z wymaganymi permissions identity. |
| Azure Blob | Backup vault; odróżniaj operational i vaulted backup. |
| App Service | Własny mechanizm backupów App Service. |
| Azure SQL Database | Wbudowany mechanizm backupów/PITR; odrębny model od SQL Server in VM. |

Recovery Services vault dla Azure VM musi być w regionie VM, ale nie musi być w jej RG. On-prem/hybrid workloads mają odrębne wymagania regionalne i konfigurację ochrony. Przy VM i Files w trzech regionach potrzeba co najmniej 3 regionalnych vaults oraz odrębnych policies dla obu workloads w każdym vault, czyli 6 policies.

Standard i Enhanced VM backup policy mają różne możliwości i wsparcie konfiguracji VM. Dobór policy zależy od rodzaju VM, częstotliwości backupów i wymogów ochrony. Trusted Launch wymaga zgodnej policy i wspieranej konfiguracji backupu.

Jedna VM jest chroniona przez jeden Recovery Services vault naraz. Zmiana vault wymaga zatrzymania dotychczasowej ochrony i przejścia wymaganej procedury; skopiowanie samej policy nie tworzy drugiej aktywnej ochrony.

Konfiguracja redundancy vault może wymagać ustawienia przed rozpoczęciem ochrony. ZRS zapewnia redundancję backupów między trzema zones w wspieranym regionie. Backup managed disk oparty na snapshotach ma inny model niż dane VM w vault; wymagania zależą od rodzaju backupu.

Retention: punkt spełniający kilka reguł zachowuje najdłuższą właściwą retencję. Przykład: March 1 objęty yearly=10 lat zostaje na 10 lat; November 1 objęty monthly=36 miesięcy zostaje na 36 miesięcy, jeśli nie spełnia yearly.

Instant restore snapshots i długoterminowe recovery points mają różne okresy. Punkt sprzed 8 dni może być dostępny w daily backup mimo snapshot retention 5 dni. Żeby zminimalizować downtime, odtwórz nową VM, sprawdź ją i przełącz ruch; Replace existing ma inne konsekwencje dla działającej VM.

Multi-user authorization (MUA): najpierw Resource Guard, potem powiązanie z vault i właściwy rozdział permissions. Managed identity sama nie zastępuje Resource Guard.

---
## 26. Site Recovery i odtwarzanie środowiska

Backup odpowiada „jak odzyskać wcześniejszy stan?”. Site Recovery odpowiada „jak odtworzyć działanie w miejscu docelowym po awarii?”. Replikacja nie jest pełnym zamiennikiem backupu, bo może przenieść także niepożądane zmiany.

Azure Site Recovery obejmuje przygotowanie celu, konfigurację replication, recovery points, test failover, failover i dalszą procedurę powrotu. Recovery Services vault jest elementem zarządzania, ale sam vault nie tworzy gotowej działającej sieci.

Przygotowanie Site Recovery obejmuje region docelowy, VNet/subnets, connectivity, DNS i wymagane permissions. Replication VMware wymaga właściwej infrastruktury replikacyjnej i target VNet. Recovery plan powstaje po przygotowaniu chronionych elementów.

Recovery plan grupuje kolejność uruchamiania i kroki aplikacji. Samo pojawienie się VM w target nie gwarantuje poprawnego działania DNS, zależności bazy danych i frontend.

Dobór target subnet: jeżeli właściwa subnet source nie istnieje w target VNet, mechanizm wyboru fallback może przypisać VM do pierwszej subnet w kolejności alfabetycznej w omawianym procesie. Jawne przypisanie target subnet zapewnia kontrolę miejsca podłączenia VM po failover.

Test failover służy sprawdzeniu odtwarzania, zwykle w wydzielonej test network, bez niepotrzebnego zakłócania production. Failover jest rzeczywistym przełączeniem. Test cleanup usuwa zasoby powstałe podczas próby odtworzenia; plan powrotu określa przywrócenie działania w docelowej lokalizacji operacyjnej.

RPO to dopuszczalna utrata danych wyrażona czasem. RTO to dopuszczalny czas odtwarzania usługi. Większa liczba kopii storage nie mówi sama z siebie, czy osiągnięto wymagany RTO aplikacji.

