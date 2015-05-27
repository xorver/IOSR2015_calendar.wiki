##  Użyte narzędzie

Do przeprowadzenia badania wydajności zaimplementowanego systemu użyto _Apache JMeter_ (dostępny na stronie: http://jmeter.apache.org). 

Pozwala na wygodne konfigurowanie testów wydajnościowych przedstawiając wyniki w wygodnej do analizy formie.

## Przebieg badania

Na potrzeby testów wydajnościowych przygotowano trzy scenariusze. Jeden obejmuje badanie wydajności zapytania zapisującego dane do bazy (tworzenie nowego użytkownika), kolejny na pobieranie danych (w tym wypadku czytana jest lista wszystkich wydarzeń) oraz ostatni, łączący te opisane powyżej, rozszerzony  o pobieranie strony domowej.

Każdy ze scenariuszy wykonano dwukrotnie: symulując korzystanie z systemu przez pięciu, a następnie przez dwudziestu użytkowników. W każdym przypadku sumaryczna liczba operacji wynosiła dwa tysiące.

## Prezentacja wyników

Poniżej zamieszczone zostały wyniki zebrane podczas badania wydajności systemu. W tabelach znajdują się dane dotyczące średniego, maksymalnego i minimalnego czasu wykonania pojedynczego zapytania oraz jego odchylenie standardowe. Ponadto znajdziemy tam informację na temat przepustowości w zapytaniach na sekundę oraz w kilobajtach na sekundę. Ostatnia kolumna mówi o średniej ilości bitów przesłanych w ramach jednego zapytania.

Jak podaje dokumentacja przepustowość liczona jest jako całkowity czas eksperymentu (od rozpoczęcia pierwszej do zakończenia ostatniej próby). Także zawarte są w nim wszystkie przerwy pomiędzy zapytaniami, co symuluje realne obciążenie serwera.

Poniżej każdej z tabel znajduje się wykres pokazujący zmiany poszczególnych danych podczas trwania każdego z eksperymentów.

## Wyniki

* Pięciu użytkowników zapisujących dane
[[diagrams/test/5u-user.png]]
[[diagrams/test/5u-user-wyk.png]]

* Dwudziestu użytkowników zapisujących dane
<<20u-user>>
<<20u-user-wyk>>

* Pięciu użytkowników czytających dane
<<5u-event>>
<<5u-event-wyk>>

* Dwudziestu użytkowników czytających dane
<<20u-event>>
<<20u-event-wyk>>

* Pięciu użytkowników w pełni korzystających z systemu
<<5u-sum>>
<<5u-sum-wyk>>

* Dwudziestu użytkowników w pełni korzystających z systemu
<<20u-sum>>
<<20u-sum-wyk>>

 

