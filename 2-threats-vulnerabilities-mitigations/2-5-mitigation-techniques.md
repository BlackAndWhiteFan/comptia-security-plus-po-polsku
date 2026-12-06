# 2.5 Explain the purpose of mitigation techniques used to secure the enterprise
Wyjaśnij przeznaczenie technik zapobiegawczych, stosowanych do ochrony organizacji.
# Segmentation
**Segmentacja sieci** (ang. *network segmentation*) to **podział sieci na mniejsze, oddzielone od siebie części (segmenty), między którymi ruch jest kontrolowany**. Zamiast jednej płaskiej sieci, w której każde urządzenie „widzi” każde inne, tworzymy osobne strefy, np. dla komputerów pracowników, serwerów, drukarek, kamer i urządzeń IoT czy sieci gościnnej Wi-Fi.

Celem jest ograniczenie skutków włamania: jeśli napastnik przejmie jeden komputer, segmentacja **utrudnia mu przemieszczanie się po sieci** (ang. *lateral movement*) i dotarcie do najcenniejszych systemów. Ogranicza też skutki awarii i ułatwia monitorowanie, bo ruch między segmentami przechodzi przez punkty kontrolne.

Typowe sposoby segmentacji:
- **VLAN** (ang. *Virtual Local Area Network*) – logiczny podział sieci na przełącznikach;
- **firewall** między segmentami, który przepuszcza tylko dozwolony ruch;
- **DMZ** (ang. *demilitarized zone*, inaczej *screened subnet*) – osobna strefa dla serwerów dostępnych z internetu, np. serwera WWW;
- **mikrosegmentacja** (ang. *microsegmentation*) – bardzo drobny podział, nawet do poziomu pojedynczych maszyn wirtualnych lub aplikacji, typowy dla podejścia Zero Trust.

Przykład z życia: sieć szpitala, w której urządzenia medyczne, system rejestracji pacjentów i Wi-Fi dla odwiedzających znajdują się w osobnych segmentach. Zainfekowany laptop gościa nie może wtedy dotrzeć do aparatury.
# Access control
**Kontrola dostępu** (ang. *access control*) to **zestaw mechanizmów, które decydują, kto lub co może korzystać z danego zasobu i w jakim zakresie**. Zasobem może być plik, folder, aplikacja, serwer, segment sieci czy drzwi do serwerowni. Egzamin w tym punkcie wymienia dwa narzędzia: listy kontroli dostępu i uprawnienia.
## Access control list (ACL)
**Lista kontroli dostępu** (ACL, ang. *Access Control List*) to **lista reguł określających, kto lub co ma dostęp do zasobu i na jakich warunkach**. Pojęcie występuje w dwóch kontekstach:
- **ACL sieciowe** – reguły na routerach, przełącznikach i firewallach, które przepuszczają lub blokują ruch na podstawie adresu IP źródła i celu, portu czy protokołu. Przykładowa reguła: „ruch z sieci gościnnej do sieci serwerów – blokuj”;
- **ACL systemu plików** – lista użytkowników i grup przypisana do pliku lub folderu wraz z ich uprawnieniami.

Reguły ACL są sprawdzane po kolei, od góry. Dobrą praktyką jest zakończenie listy regułą **domyślnej odmowy dostępu** (ang. *deny by default*, *implicit deny*): wszystko, co nie zostało wprost dozwolone, jest zablokowane.
## Permissions
**Uprawnienia** (ang. *permissions*) określają, **jakie operacje użytkownik lub proces może wykonać na danym zasobie**, np. odczyt, zapis, modyfikacja, usuwanie czy uruchamianie. W systemie Windows ustawia się je we właściwościach pliku lub folderu (zakładka *Zabezpieczenia*), a w systemach Linux m.in. poleceniem `chmod`, które przypisuje prawa odczytu (*r*), zapisu (*w*) i wykonania (*x*) właścicielowi, grupie i pozostałym użytkownikom.

Dobrą praktyką jest nadawanie uprawnień **grupom** (np. „Księgowość”), a nie pojedynczym osobom, oraz regularne przeglądy uprawnień. Z czasem pracownicy zmieniają działy i zbierają coraz więcej dostępów, których już nie potrzebują. To zjawisko nazywa się ***privilege creep*** (narastanie uprawnień).
# Application allow list
***Allow list*** aplikacji (lista dozwolonych aplikacji) to **mechanizm, który pozwala uruchamiać w systemie wyłącznie programy z zatwierdzonej listy**. Wszystko, czego na liście nie ma, jest blokowane, nawet jeśli nie wygląda na złośliwe.

Przeciwieństwem jest ***deny list*** (lista zablokowanych), stosowana np. przez klasyczne antywirusy: blokujemy to, co znamy jako złe, a resztę przepuszczamy. Lista dozwolonych jest znacznie bezpieczniejsza, bo blokuje także nowe, nieznane jeszcze szkodniki, ale wymaga więcej pracy przy utrzymaniu.

Programy na liście można rozpoznawać po:
- **skrócie pliku** (ang. *hash*) – najpewniej, ale każda aktualizacja zmienia skrót;
- **podpisie cyfrowym producenta** – np. „wszystko podpisane przez Microsoft”;
- **ścieżce** – np. „wszystko z folderu Program Files”, co jest wygodne, ale mniej bezpieczne.

Przykładowe narzędzia to AppLocker i Windows Defender Application Control w systemie Windows. Listy dozwolonych aplikacji sprawdzają się szczególnie tam, gdzie zestaw programów rzadko się zmienia: na kasach, kioskach informacyjnych czy stanowiskach w fabryce.
# Isolation
**Izolacja** (ang. *isolation*) to **odcięcie systemu, urządzenia lub procesu od reszty środowiska**, tak żeby nie mógł zaszkodzić innym zasobom albo żeby inne zasoby nie mogły zaszkodzić jemu. Stosuje się ją na kilka sposobów:
- **kwarantanna** (ang. *quarantine*) – po wykryciu infekcji komputer jest odłączany od sieci (np. automatycznie przez EDR albo system NAC, ang. *Network Access Control*), żeby szkodnik nie rozprzestrzenił się dalej, a analitycy mogli spokojnie zbadać sprawę. Antywirusy przenoszą też podejrzane pliki do kwarantanny;
- ***sandbox*** (piaskownica) – podejrzany plik lub aplikacja działa w odizolowanym środowisku, z którego nie ma dostępu do reszty systemu. Tak działają np. karty w przeglądarkach i systemy analizujące załączniki poczty;
- ***air gap*** – fizyczne odcięcie systemu od innych sieci, w tym od internetu. Stosuje się je w systemach krytycznych, np. w sterowaniu infrastrukturą przemysłową;
- **izolacja aplikacji** – uruchamianie usług w osobnych kontenerach lub maszynach wirtualnych.

Izolacja jest jednym z pierwszych kroków reagowania na incydent: najpierw ograniczamy szkody (ang. *containment*), potem szukamy przyczyny.
# Patching
**Instalowanie łatek** (ang. *patching*) to **regularne wgrywanie aktualizacji, które usuwają znane podatności w systemach operacyjnych, aplikacjach, oprogramowaniu urządzeń (ang. *firmware*) i bibliotekach**. To jedna z najskuteczniejszych technik ochrony: wiele głośnych ataków wykorzystywało luki, na które łatka była dostępna od tygodni lub miesięcy. Przykładem jest WannaCry z 2017 r., opisany w punkcie [2.2](2-2-threat-vectors-and-attack-surfaces.md).

Dobre zarządzanie łatkami (ang. *patch management*) obejmuje:
- **inwentaryzację** – nie da się załatać systemu, o którym nie wiemy;
- **ocenę ważności** – łatki na luki krytyczne i aktywnie wykorzystywane instalujemy w pierwszej kolejności;
- **testy** – aktualizację sprawdzamy najpierw na kilku systemach, bo może zakłócić działanie aplikacji;
- **wdrożenie i weryfikację** – najlepiej automatycznie, z raportem, które systemy zostały zaktualizowane;
- **plan wycofania** – na wypadek, gdyby łatka spowodowała problemy.

Czas między publikacją łatki a jej instalacją w organizacji to okres, w którym system jest szczególnie narażony (ang. *patch gap*). Atakujący analizują nowe łatki, żeby szybko przygotować ataki na tych, którzy jeszcze ich nie zainstalowali.
# Encryption
**Szyfrowanie** (ang. *encryption*) jako technika zapobiegawcza sprawia, że **nawet jeśli dane wpadną w niepowołane ręce, nie da się ich odczytać bez klucza**. Chroni dane w trzech stanach:
- **w spoczynku** (ang. *data at rest*) – na dyskach, pendrive'ach, w bazach danych i kopiach zapasowych, np. szyfrowanie całego dysku BitLockerem;
- **w transmisji** (ang. *data in transit*) – podczas przesyłania przez sieć, np. HTTPS, VPN;
- **w użyciu** (ang. *data in use*) – podczas przetwarzania w pamięci, np. dzięki specjalnym, odizolowanym obszarom procesora.

Szyfrowanie jest też jedną z technik *hardeningu* urządzeń, opisaną szerzej poniżej w części [Hardening techniques](#encryption-1).
# Monitoring
**Monitorowanie** (ang. *monitoring*) to **ciągłe zbieranie i analizowanie informacji o tym, co dzieje się w systemach, sieci i aplikacjach**, żeby jak najszybciej zauważyć awarię, nadużycie lub atak. Same zabezpieczenia nie wystarczą: trzeba jeszcze wiedzieć, kiedy ktoś próbuje je obejść.

Monitorowanie obejmuje m.in.:
- zbieranie logów z serwerów, stacji roboczych, urządzeń sieciowych i aplikacji w jednym miejscu, np. w systemie **SIEM** (ang. *Security Information and Event Management*), który łączy zdarzenia z wielu źródeł i alarmuje o podejrzanych wzorcach;
- obserwację ruchu sieciowego przez systemy wykrywania i zapobiegania włamaniom (**IDS/IPS**, ang. *Intrusion Detection/Prevention System*);
- monitorowanie punktów końcowych przez **EDR**;
- śledzenie wydajności i dostępności systemów.

Monitorowanie ma sens tylko wtedy, gdy ktoś reaguje na alarmy, np. zespół SOC. Ślady, których się szuka, opisuje punkt [2.4 Indicators](2-4-malicious-activity-indicators.md#indicators).
# Least privilege
**Zasada najmniejszych uprawnień** (ang. *least privilege*) mówi, że **każdy użytkownik, proces i system powinien mieć tylko takie uprawnienia, jakie są niezbędne do wykonania jego zadań, i tylko na tak długo, jak to konieczne**.

Dzięki temu przejęcie konta zwykłego pracownika nie daje napastnikowi dostępu do całej firmy, a złośliwe oprogramowanie uruchomione przez tego pracownika nie może zmienić ustawień systemu.

W praktyce oznacza to m.in.:
- pracę na co dzień na zwykłym koncie, a na koncie administratora tylko wtedy, gdy jest to potrzebne;
- osobne konta administracyjne dla administratorów;
- konta usług z minimalnymi uprawnieniami, np. konto aplikacji, które może tylko odczytywać dane z jednej tabeli w bazie;
- uprawnienia przyznawane czasowo, na konkretne zadanie (ang. *just-in-time access*);
- regularne przeglądy i odbieranie zbędnych uprawnień.
# Configuration enforcement
**Wymuszanie konfiguracji** (ang. *configuration enforcement*) to **automatyczne pilnowanie, żeby wszystkie urządzenia i systemy miały zatwierdzone, bezpieczne ustawienia, oraz przywracanie tych ustawień, gdy ktoś je zmieni**. Punktem wyjścia jest bezpieczna konfiguracja wzorcowa (ang. *secure baseline*), np. oparta na wytycznych CIS (ang. *Center for Internet Security*).

Bez wymuszania konfiguracja z czasem odbiega od wzorca, bo administratorzy wprowadzają doraźne zmiany, a użytkownicy instalują dodatki. To zjawisko nazywa się ***configuration drift***.

Przykładowe narzędzia:
- **zasady grupy** (ang. *Group Policy*) w domenie Windows, np. wymuszenie wygaszacza ekranu z hasłem po 5 minutach;
- systemy zarządzania urządzeniami mobilnymi (MDM, ang. *Mobile Device Management*);
- narzędzia do automatyzacji konfiguracji, takie jak Ansible, Puppet czy Chef.

Niektóre systemy dodatkowo **nie wpuszczają do sieci urządzeń niespełniających wymagań** (np. bez aktualnego antywirusa), dopóki nie zostaną poprawione.
# Decommissioning
**Wycofanie z eksploatacji** (ang. *decommissioning*) to **bezpieczne zakończenie używania sprzętu, systemu lub aplikacji**. Stare serwery, komputery, dyski czy telefony wciąż zawierają dane, a zapomniane systemy, które nadal działają w sieci, nie dostają łatek i stają się łatwym celem.

Bezpieczne wycofanie obejmuje:
- **usunięcie danych** w sposób uniemożliwiający ich odzyskanie: **sanityzację danych** (ang. *sanitization*), czyli wielokrotne nadpisanie lub kasowanie kryptograficzne, albo fizyczne zniszczenie nośnika (niszczarka do dysków, rozdrobnienie). Zwykłe usunięcie plików czy szybkie formatowanie nie wystarczy;
- **odebranie dostępów** – usunięcie kont, kluczy i certyfikatów powiązanych z systemem, reguł na firewallach, wpisów DNS;
- **aktualizację inwentarza** – żeby było wiadomo, że system już nie istnieje;
- **dokumentację**, często z certyfikatem zniszczenia nośników od firmy zewnętrznej.

Przykład z życia: używane dyski kupione w internecie wielokrotnie okazywały się zawierać dokumenty firm i dane osobowe poprzednich właścicieli.
# Hardening techniques
Kiedy instalujemy świeżą aplikację, system operacyjny bądź dodajemy do naszej infrastruktury nowe urządzenie, przeważnie polegamy na domyślnej konfiguracji, która nie zawsze jest bezpieczna.

Wprawdzie są dostawcy (ang. *vendors*), którzy tworzą swoje produkty mając na względzie bezpieczeństwo w pierwszej kolejności (ang. *security-first approach*), jednakże nawet wtedy nie mamy pewności, że dana konfiguracja domyślna będzie niezawodna w naszym konkretnym przypadku.

***Hardening*** (w dosłownym tłumaczeniu: hartowanie, utwardzanie) to **proces wprowadzania zmian konfiguracyjnych aplikacji, systemu bądź urządzenia celem zwiększenia poziomu ich bezpieczeństwa oraz ograniczenia obszaru podatności na ewentualne ataki.**
## Od czego zacząć?
Przed przystąpieniem do procesu *utwardzania* konfiguracji, istotna jest **identyfikacja obszarów, które wymagają poprawy.** Poza tym bardzo ważne jest **dostosowanie całego procesu do potrzeb naszych i/lub naszej organizacji**. 

Pierwszym krokiem powinno być **opracowanie planu** operacji *hardeningu*, który mógłby być wynikiem rzetelnej **analizy ryzyka**. Posiadanie takiego planu jest bardzo pomocne, ponieważ możemy wtedy skupić się tylko na tych obszarach, które są istotne z naszego punktu widzenia.

Kiedy wiemy już, co i gdzie może realnie zagrażać bezpieczeństwu naszych systemów, powinniśmy przystąpić do *dostrajania* konfiguracji. Niestety, nie jest to trywialne zadanie, ponieważ znajomość wszystkich możliwych ustawień konfiguracyjnych (nawet tylko tych wpływających na *odporność*) dla różnej maści aplikacji, systemów operacyjnych czy urządzeń, jest praktycznie niemożliwa.

Na szczęście dostawcy rozwiązań cyfrowych oraz sprzętowych, bardzo często udostępniają stosowne instrukcje (tzw. [*secure baselines*](https://vilya.pl/sy0-701-secure-baselines-pl/)), które w klarowny sposób opisują, krok po kroku, w jaki sposób można zabezpieczyć dany produkt. Pierwszy przykład z brzegu, czyli wydana przez Apple lista porad, pomagających zwiększyć bezpieczeństwo w systemie iOS (iPhone): [Use the built-in privacy and security protections of iPhone](https://support.apple.com/en-sa/guide/iphone/iph6e7d349d1/ios).

Jeśli oficjalny przewodnik nie jest ogólnodostępny, zawsze można wysłać bezpośrednie zapytanie do twórcy danego rozwiązania i poprosić o stosowne wskazówki. Szczególnie jeśli dostawca zobowiązał się do zapewnienia wsparcia (ang. *support*) w ramach umowy.

Oprócz instrukcji udostępnianych przez twórców rozwiązań, w internecie można znaleźć **dedykowane przewodniki opracowane przez firmy trzecie (ang. *third parties*), społeczności zainteresowane danym produktem, a nawet organizacje rządowe**. Na przykład:
- [CIS Benchmarks List](https://www.cisecurity.org/cis-benchmarks)
- [National Cecklist Program (NCP) repository](https://ncp.nist.gov/repository)
- [Australian Signals Directorate (ASD) - System hardening and administration](https://www.cyber.gov.au/resources-business-and-government/maintaining-devices-and-systems/system-hardening-and-administration)

Jeśli przejrzymy sobie poszczególne instrukcje, możemy poczuć się lekko przytłoczeni, ponieważ niektóre opracowania są naprawdę obszerne i liczą nawet po kilkaset stron. Między innymi  dlatego warto mieć plan dostosowany do naszych potrzeb - dzięki temu możemy skoncentrować się tylko na tym, co jest istotne dla nas i naszej organizacji.

**Starajmy się zautomatyzować proces weryfikacji naszej aktualnej konfiguracji pod kątem bezpieczeństwa, jeśli tylko jest to możliwe**. Pozwoli nam to zaoszczędzić mnóstwo czasu, gdyż nie będziemy musieli ręcznie analizować każdego pojedynczego ustawienia za każdym razem (choć raz na jakiś czas warto samemu wszystko przejrzeć).

Oprócz typowych automatycznych skanerów podatności (ang. *vulnerability scanners*), takich jak [Nessus](https://www.tenable.com/products/nessus) czy [OpenVAS](https://www.openvas.org/), możemy posłużyć się narzędziami, których głównym zadaniem jest weryfikacja ustawień bezpieczeństwa na podstawie dołączonych wytycznych (*secure baselines*):
- [OpenSCAP](https://www.open-scap.org/) - zestaw narzędzi *open source*, opartych o protokół [SCAP](https://csrc.nist.gov/projects/security-content-automation-protocol/) (*Security Content Automation Protocol*), których zadaniem jest automatyzacja audytów zgodności z politykami bezpieczeństwa. Do działania wymaga bazy danych z regułami zdefiniowanymi w standardzie SCAP. Umożliwia skanowanie lokalne oraz zdalne.
- [CIS-CAT Lite](https://learn.cisecurity.org/cis-cat-lite) - kolejne darmowe narzędzie, utworzone przez organizację CIS (*Center for Internet Security*) do oceny zgodności badanego systemu z zdefiniowanymi wytycznymi bezpieczeństwa. Dostępna jest również wersja płatna (*CIS-CAT Pro*), która posiada trochę bardziej rozbudowane możliwości.
## Podstawowe zasady
Na rynku istnieje ogromna ilość najrozmaitszych urządzeń, aplikacji i systemów operacyjnych, które mogą się znacząco od siebie różnić. Oznacza to, że każdy z tych elementów może wymagać innego podejścia podczas *hardeningu*, jednakże możemy wyodrębnić pewien **uniwersalny zestaw dobrych praktyk** (ang. *best practices*):
1. **Regularnie instaluj aktualizacje i poprawki bezpieczeństwa** (ang. *security patches*), **kiedy tylko zostaną opublikowane**. 
	1. Aktualizacje mogą pojawiać się z różną częstotliwością, w zależności od producenta. Przykładowo, Microsoft publikuje swoje poprawki bezpieczeństwa Windows [w drugi wtorek każdego miesiąca](https://learn.microsoft.com/en-us/windows/deployment/update/release-cycle#monthly-security-update-release), co nawet zyskało swoją swojską nazwę: *Patch Tuesday*. Oczywiście w przypadku nagłego pojawiania się poważnej podatności, której wykorzystanie może być katastrofalne w skutkach, łatki są wydawane tak szybko, jak tylko jest to możliwe.
	2. Każda aktualizacja może mieć istotny wpływ na działanie i stabilność naszych systemów, dlatego dobrze jest mieć w organizacji sformalizowany proces zarządzania zmianami (np. weryfikujemy zmiany wprowadzone przez aktualizację na jednym serwerze i dopiero później aktualizujemy pozostałe serwery). Pamiętajmy jednak, że krytyczne poprawki powinniśmy zainstalować jak najszybciej.
2. **Zmień domyślne poświadczenia uwierzytelniające** (ang. *credentials*). Niektóre urządzenia oraz aplikacje posiadają wbudowane konta użytkowników. Dostęp do nich jest możliwy po podaniu domyślnej nazwy użytkownika i hasła, które są często zapisane w dokumentacji (np. *admin/admin* lub *guest/guest*).
3. **Wyłącz nieużywane usługi**. Wyłączenie zbędnych usług (ang. *services*) działających w systemie nie tylko skutecznie ogranicza obszar potencjalnego ataku, ale może też wpłynąć pozytywnie na wydajność tegoż systemu.
4. **Zablokuj i wyłącz porty sieciowe oraz protokoły, które są nieużywane**. Przykładowo, jeśli nasza stacja robocza nie jest serwerem pocztowym, najprawdopodobniej nie potrzebujemy obsługi protokołu SMTP (*Simple Mail Transfer Protocol*) i powiązanego z nim otwartego portu 25. Analogicznie, jeśli nasza mała sieć LAN nie wymaga używania protokołu IPv6, to również możemy śmiało wyłączyć jego wsparcie.
5. **Odinstaluj zbędne oprogramowanie.** Im więcej linii kodu, tym większa szansa, że w aplikacji znajdzie się jakaś podatność. Usuwając *software*, którego nie potrzebujemy, zmniejszamy potencjalny obszar ataku.
6. **Chroń punkty krańcowe (ang. *endpoints*) sieci**, czyli podłączone do niej urządzenia i stacje robocze użytkowników, **poprzez ich monitorowanie oraz zabezpieczanie za pomocą odpowiedniego oprogramowania** (*anti-malware*, *host-based firewalls*, rozwiązania typu EDR, itp.).
7. **Szyfruj dane w spoczynku (ang. *at-rest*) oraz te transmitowane (ang. *in-transit*) przez sieć.** W przypadku danych *w spoczynku* możemy stosować szyfrowanie całych nośników danych bądź wybranych plików i folderów. Do przesyłania informacji używajmy bezpiecznych (szyfrowanych) protokołów typu HTTPS oraz SSH.
8. **Ogranicz dostęp do wrażliwych obszarów swojej sieci poprzez jej segmentację**, na przykład za pomocą wirtualnych sieci VLAN (*Virtual Local Area Networks*). Dobrym przykładem na potrzebę utworzenia osobnej sieci wirtualnej mogą być urządzenia IoT (*Internet of Things*), które często są niewystarczająco zabezpieczone. Nawet w przypadku kompromitacji takiego urządzenia, intruz uzyska dostęp jedynie do wydzielonego obszaru naszej sieci.
9. **Jeśli to możliwe, nie pozwalaj na dostęp do swojej sieci przypadkowym urządzeniom**. W ramach sieci wewnętrznej organizacji, raczej nie chcemy, żeby każde urządzenie otrzymywało dostęp zaraz po podłączeniu. Wyjątkiem mogą być goście, którzy potrzebują jedynie tymczasowego i ograniczonego dostępu.
## Encryption
**Szyfrowanie** (ang. *encryption*) to, w dużym skrócie, **proces transformacji czytelnych danych do postaci niezrozumiałego tekstu(*ciphertext*), który wygląda jak losowy ciąg znaków.** Odczytanie pierwotnej informacji jest niemożliwe bez wcześniejszego odszyfrowania (ang. *decryption*) zakodowanej wiadomości, z użyciem odpowiedniego klucza.

Jest to czynność niezwykle istotna podczas zabezpieczania naszych systemów, gdyż **chroni wrażliwe dane przed nieautoryzowanym dostępem**, zarówno te przechowywane na nośnikach (*data at-rest*), jak i przesyłane przez sieć (*data in-transit/in-motion*).

W przypadku danych transmitowanych przez sieć, jedną z podstawowych czynności zabezpieczających jest **stosowanie protokołów komunikacyjnych zapewniających szyfrowanie** (np. HTTPS, SSH, SFTP). Nawet jeśli atakujący będzie w stanie podejrzeć taki ruch, to i tak nie uzyska żadnych sensownych informacji.

Jeśli zaś chodzi o **szyfrowanie danych w spoczynku**, to możemy się zastanawiać, po co zawracać sobie tym głowę, skoro i tak dostęp do serwerów czy stacji roboczych, na których są przechowywane dane, jest ograniczony jedynie do autoryzowanych użytkowników. Może się jednak zdarzyć, że służbowy laptop zaginie lub zostanie skradziony. W takim przypadku, jeśli dane są niezaszyfrowane, osoba nieupoważniona nie będzie miała najmniejszego problemu z ich odczytaniem.

Nawet jeśli dostęp do systemu operacyjnego jest zabezpieczony hasłem, to przecież nic nie stoi na przeszkodzie, żeby uruchomić inny system typu [Live CD](https://pl.wikipedia.org/wiki/Live_CD) i za jego pośrednictwem uzyskać dostęp do wybranej partycji. Gdyby jednak cały dysk, partycja bądź tylko istotne pliki zostały wcześniej zaszyfrowane, ich odczytanie byłoby praktycznie niemożliwe.

Innym scenariuszem, który warto wziąć pod uwagę, jest wymiana sprzętu w organizacji.
Kiedy pozbywamy się starych dysków, powinniśmy je co prawda całkowicie wyczyścić, ale może się zdarzyć, wskutek pomyłki w ogóle to nie nastąpi. Samo formatowanie może okazać się nie do końca skuteczne i osoba, która otrzyma nośnik *w spadku* będzie w stanie odzyskać część (jeśli nie całość) danych.

Kiedy jednak wrażliwe dane zostały wcześniej odpowiednio zaszyfrowane, opisane wyżej incydenty mogą być traktowane jako **utrata danych**, a nie **wyciek danych**, co z prawnego punku widzenia stanowi kolosalną różnicę.
## Installation of endpoint protection
**Ochrona punktów końcowych** (ang. *endpoint protection*) to **oprogramowanie instalowane na komputerach, serwerach i urządzeniach mobilnych, które wykrywa, blokuje i pomaga usuwać złośliwe oprogramowanie oraz podejrzane działania**. Punkt końcowy (ang. *endpoint*) to każde urządzenie, na którym pracuje użytkownik lub działa usługa, a więc miejsce, w którym atak najczęściej się zaczyna.

Rozwiązania tego typu różnią się możliwościami:
- **antywirus** (ang. *antivirus*, AV) – klasyczna ochrona, która rozpoznaje szkodniki głównie po sygnaturach, czyli „odciskach” znanego złośliwego kodu;
- **EDR** (ang. *Endpoint Detection and Response*) – śledzi zachowanie procesów, wykrywa podejrzane działania także nieznanych szkodników, zapisuje przebieg zdarzeń dla analityków i pozwala zdalnie reagować, np. odizolować komputer od sieci;
- **XDR** (ang. *Extended Detection and Response*) – łączy dane z punktów końcowych z danymi z sieci, poczty i chmury.

Instalacja to dopiero początek. Ochrona musi być **aktualna, włączona na wszystkich urządzeniach i zarządzana centralnie**, żeby administratorzy widzieli alarmy i mogli sprawdzić, czy wszystkie komputery są objęte ochroną.
## Host-based firewall
**Firewall hosta** (ang. *host-based firewall*) to **firewall działający na konkretnym urządzeniu, a nie na granicy sieci**, np. Zapora systemu Windows Defender czy `ufw` w systemie Linux. Kontroluje ruch wchodzący do danego komputera i wychodzący z niego.

Jest potrzebny także wtedy, gdy firma ma firewall sieciowy, ponieważ firewall sieciowy nie widzi ruchu między komputerami w tej samej sieci i nie chroni laptopa, gdy pracownik łączy się z hotelowego Wi-Fi. Firewall hosta:
- blokuje połączenia do usług, które nie powinny być dostępne z zewnątrz;
- utrudnia rozprzestrzenianie się szkodnika między komputerami w tej samej sieci;
- może kontrolować ruch **dla konkretnych aplikacji**, np. pozwolić przeglądarce na łączenie się z internetem, a zablokować to nieznanemu programowi.

Reguły najlepiej ustawiać centralnie, np. przez zasady grupy, żeby użytkownicy nie mogli ich wyłączyć.
## Host-based intrusion prevention system (HIPS)
**HIPS** (ang. *Host-based Intrusion Prevention System*) to **system zapobiegania włamaniom działający na konkretnym urządzeniu, który nie tylko wykrywa podejrzane działania, ale też je blokuje**. W odróżnieniu od sieciowego IPS widzi to, co dzieje się wewnątrz systemu, także w ruchu, który był zaszyfrowany w sieci.

HIPS monitoruje m.in.:
- **zmiany w ważnych plikach systemowych i rejestrze** – np. próbę podmiany pliku systemowego albo dopisania programu do autostartu;
- **zachowanie procesów** – np. dokument Office, który uruchamia wiersz poleceń, albo program próbujący wstrzyknąć kod do innego procesu;
- **ruch sieciowy hosta** – np. próbę wykorzystania znanej podatności usługi.

Starszy, pasywny odpowiednik to **HIDS** (ang. *Host-based Intrusion Detection System*), który tylko alarmuje. Dziś funkcje HIPS często są częścią rozwiązań EDR.
## Disabling ports/protocols
**Wyłączanie nieużywanych portów i protokołów** (ang. *disabling ports/protocols*) to jedna z najprostszych technik ograniczania powierzchni ataku: **każda usługa nasłuchująca na porcie to potencjalne wejście dla atakującego**, więc wszystko, co nie jest potrzebne, powinno być wyłączone.

Dotyczy to dwóch warstw:
- **porty i protokoły sieciowe** – zamykamy niepotrzebne usługi i blokujemy je na firewallu. Przykładowo, jeśli nikt nie łączy się z serwerem przez Telnet (port 23), który przesyła hasła otwartym tekstem, wyłączamy go i używamy SSH (ang. *Secure Shell*). Wyłączamy też przestarzałe wersje protokołów, np. SMBv1 czy TLS 1.0, co chroni także przed atakami *downgrade* opisanymi w [2.4](2-4-malicious-activity-indicators.md#downgrade);
- **porty fizyczne** – nieużywane gniazda sieciowe w ścianie wyłączamy na przełączniku, a porty USB można zablokować lub ograniczyć do wybranych urządzeń.

Do sprawdzenia, jakie porty są otwarte, służą skanery portów, np. Nmap, a w samym systemie polecenia takie jak `netstat` czy `ss`. Wyłączenie zbędnych usług poprawia przy okazji wydajność systemu.
## Default password changes
**Zmiana domyślnych haseł** (ang. *default password changes*) to **obowiązek zmiany fabrycznych danych logowania przed podłączeniem urządzenia lub uruchomieniem aplikacji w środowisku produkcyjnym**. Domyślne hasła, takie jak *admin/admin*, są opisane w instrukcjach dostępnych w internecie, więc atakujący sprawdzają je w pierwszej kolejności, często automatycznie.

Skalę problemu pokazał botnet **Mirai** z 2016 r., który przejmował kamery i routery, próbując na nich kilkudziesięciu popularnych par domyślnych loginów i haseł (więcej w [2.2 Default credentials](2-2-threat-vectors-and-attack-surfaces.md#default-credentials)).

Dobre praktyki:
- zmiana hasła na unikalne i silne przy pierwszym uruchomieniu, a tam, gdzie się da, także zmiana domyślnej nazwy konta administratora;
- wyłączenie kont domyślnych i gościnnych, które nie są potrzebne;
- przechowywanie haseł administracyjnych w menedżerze haseł, a nie w arkuszu czy na kartce;
- sprawdzanie, czy hasło domyślne nie wraca po aktualizacji lub resecie urządzenia.

Coraz więcej producentów rezygnuje z jednego hasła dla wszystkich urządzeń i nadaje każdemu egzemplarzowi unikalne hasło, wydrukowane np. na naklejce.
## Removal of unnecessary software
**Usuwanie zbędnego oprogramowania** (ang. *removal of unnecessary software*) to **odinstalowanie programów, dodatków i komponentów, które nie są potrzebne do pracy**. Każdy program to dodatkowe linie kodu, a więc potencjalne podatności, które trzeba śledzić i łatać. Usunięty program nie może zostać zaatakowany.

Co warto usuwać:
- oprogramowanie preinstalowane przez producenta komputera lub telefonu (ang. *bloatware*), np. wersje próbne i narzędzia marketingowe;
- stare wersje programów, które zostały po aktualizacji, np. przestarzałe środowiska uruchomieniowe;
- narzędzia instalowane doraźnie, np. do jednorazowej konwersji plików;
- niepotrzebne role i funkcje systemu, np. serwer WWW zainstalowany domyślnie na stacji roboczej;
- rozszerzenia przeglądarki, z których nikt nie korzysta.

Dobrym uzupełnieniem jest lista dozwolonych aplikacji, opisana w części [Application allow list](#application-allow-list), oraz regularna inwentaryzacja oprogramowania, która pokazuje, co faktycznie jest zainstalowane na urządzeniach.
# Materiały źródłowe
- [Professor Messer’s CompTIA SY0-701 Security+ Training Course](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/)
- [CompTIA Security+ Study Guide SY0-701, Mike Chapple, David Seidl](https://www.amazon.com/CompTIA-Security-Study-Practice-Questions/dp/1394211414)
- [Hardening od podstaw, czyli jak ze swojej organizacji zrobić twierdzę nie do zdobycia?](https://integritypartners.pl/podstawy-hardeningu-czyli-jak-ze-swojej-organizacji-zrobic-twierdze-nie-do-zdobycia/)
- [NIST SP 800-40 Rev. 4: Guide to Enterprise Patch Management Planning](https://csrc.nist.gov/pubs/sp/800/40/r4/final)
- [NIST SP 800-88 Rev. 1: Guidelines for Media Sanitization](https://csrc.nist.gov/pubs/sp/800/88/r1/final)
