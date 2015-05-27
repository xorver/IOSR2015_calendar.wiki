### Techniki projektowe:
* Testy:
  - jednostkowe - testy serwisów w CoffeeScript przy użyciu frameworku Karma odpowiadających za komunikację z serwerem (Sprint 2)
  - integracyjne - zautomatyzowane testy integracyjne webserwisów (Sprint 3)
  - wydajnościowe - zbadanie wydajności systemu przy użyciu Apache JMeter (Sprint 3)
* Code review - każdy pull-request był sprawdzany pod kątem jakości kodu oraz uruchamiany w celu zweryfikowania poprawności działania
* Git - stworzyliśmy repozytorium na github.com, gdzie znaleźć można zarówno kod, jak i dokumentację, każde zadanie robione było na osobnym branch'u, przed zmergowaniem do master'a robiony był Pull request
* Bug tracking - dla każdego błędu było robione issue na githubie i przypisywane do aktualnego Sprintu
* Automatyczne budowanie projektu odbywało się na heroku (każda zmiana na masterze powodowała przebudowanie i redeploy aplikacji)
* tryb pracy - projekt powstał w 3 Sprintach - przed każdym odbywało się planowanie, na którym tworzyliśmy issues na podstawie wymagań

### Przyjęte konwencje:
* każde issue posiada osobny branch o nazwie zgodnej z ID (np origin/CAL-2)
* tworzymy pull-request dla każdego issue
* do brancha master mergujemy branche, które przeszły przez code-review
* każdy commit piszemy w języku angielskim (z dużej litery, bez kropek) i tagujemy ID issue np. 
#2 Add README.md lub #NI (Not an issue) jeżeli nie dotyczy żadnego issue
* diagramy tworzymy na stronie draw.io i dodajemy w formacie .png do repozytorium .wiki
* na bieżąco aktualizujemy dokumentację na wiki (zwłaszcza dokumentację instalacji środowiska developerskiego - README.md)
* na bieżaco piszemy testy jednostkowe
* aplikację nazywamy CalendarPLUS