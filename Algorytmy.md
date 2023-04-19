# Ręczny obrys

# Ręczne zwymiarowanie elipsoidy/walca

# Algorytmiczne zwymiarowanie elipsoidy/walca

Metoda ta oparta jest na opisie pracy lekarza. Na początku wyznaczony jest przekrój nerki, w
którym jest najwięcej pikseli należących do tego narządu. Następnie na podstawie otrzymanej w ten
sposób dwuwymiarowego płatu, zawierającego maskę segmentacji, wyznaczana jest elipsa najlepiej
zawierająca nerkę. Elipsa znajdywana jest na podstawie transformaty Hough. W ten sposób
możemy otrzymać dwie z trzech potrzebnych promieni elipsoidy. Następnie znajdywane są
najniższy oraz najwyższy punkt nerki w segmentacji. Wiedząc, że trzeci promień jest ortogonalny
do pozostałych dwóch, wystarczy znaleźć odległość pomiędzy tymi dwoma punktami w jednym
wymiarze (w tym wypadku wysokości), aby na jej podstawie móc obliczyć długość trzeciego
promienia. Podstawiając znalezione długości promieni do wzoru na objętość elipsoidy,
otrzymujemy interesujący nas wynik.

# automatyczna segmentacja