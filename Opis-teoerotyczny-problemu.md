### cel projektu
Celem projektu jest porównanie różnych metod szacowania ubytku objętości nerki po zabiegu usunięcia guza nerki. W celu oszacowania ubytku, zarówno przed jak i po zabiegu przeprowadza się tomografię komputerową tego narządu. Przed zabiegiem wykonuje się zazwyczaj segmentację guza, układu kielichowo-miedniczkowego, nerki, tętnic, żył, torbieli. Po zabiegu natomiast segmentacje dotyczą nerki i torbieli. Do oceny działania nerki porównuje się jej objętość miąższu. Aby wyznaczyć tę objętość można stosować różne metody m. in.: 
obrys ręczny i ręczne zwymiarowanie elipsoidy lub walca
algorytmiczne zwymiarowanie elipsoidy lub walca
automatyczna segmentacja 

## metoda reczna
W metodzie pierwszej lekarz wykonuje ręczną segmentację nerki na podstawie obrazu tomografii komputerowej. Następnie wyznacza jej promienie, aby przybliżyć objętość nerki do objętości elipsoidy. 
Druga metoda polega na naśladowaniu działań lekarza przez komputer, aby automatycznie wyznaczyć elipsoidę na podstawie segmentacji nerki. Wyznaczamy przekrój nerki, w którym znajduje się najwięcej pikseli i na podstawie otrzymanego dwuwymiarowego płatu wyznaczana jest elipsa najlepiej opisująca nerkę. W tym celu używamy transformaty Hough. Tym sposobem otrzymujemy dwa promienie przyszłej elipsoidy. Następnie szukamy punktu położonego najniżej i najwyżej w segmentacji nerki. Trzeci promień musi być ortogonalny do pozostałych dwóch więc pozostaje nam wyznaczyć odległość pomiędzy powyższymi punktami. W ten sposób wyznaczyliśmy promienie potrzebne do wyznaczenia objętości elipsoidy. 
