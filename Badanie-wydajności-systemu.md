##  Użyte narzędzie

Do przeprowadzenia badania wydajności zaimplementowanego systemu użyto _Apache JMeter_ (dostępny na stronie: http://jmeter.apache.org). 

Pozwala na wygodne konfigurowanie testów wydajnościowych przedstawiając wyniki w wygodnej do analizy formie.

## Przebieg badania

Na potrzeby testów wydajnościowych przygotowano trzy scenariusze. Jeden obejmuje badanie wydajności zapytania zapisującego dane do bazy (tworzenie nowego użytkownika), kolejny na pobieranie danych (w tym wypadku czytana jest lista wszystkich wydarzeń) oraz ostatni, łączący te opisane powyżej, rozszerzony  o pobieranie strony domowej.

Każdy ze scenariuszy wykonano dwukrotnie: symulując korzystanie z systemu przez pięciu, a następnie przez dwudziestu użytkowników. W każdym przypadku sumaryczna liczba operacji wynosiła dwa tysiące.

## Wyniki

* Pięciu użytkowników zapisujących dane

 

