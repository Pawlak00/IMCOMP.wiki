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
Metoda trzecia dotyczy automatycznej segmentacji. Wiąże się ona z segmentacją semantyczną czyli jednym z bardziej skomplikowanych zadań w dziedzinie przetwarzania obrazów. W klasycznej formie, problem polega na przyporządkowaniu klasy semantycznej każdemu pikselowi wejściowego obrazu. Formalnie, można to przedstawić jako znalezienie odwzorowania 2D, które przekształca obraz o określonej wysokości (H), szerokości (W) i liczbie kanałów koloru (C) na mapę segmentacji o wymiarach HxW. W mapie tej każdy piksel zawiera wartość odpowiadającą numerowi semantycznej klasy z uporządkowanej listy klas semantycznych. Rozszerzeniem segmentacji 2D jest segmentacja 3D. Odwzorowanie 3D przekształca obraz o określonej wysokości (H), szerokości (W), głębokości (D) oraz liczbie kanałów koloru (C) na mapę segmentacji 3D o wymiarach HxWxD. Ta formalizacja jest odpowiednia dla modelowania problemu segmentacji obrazów tomografii komputerowej. Definiując ogólne odwzorowanie segmentacji jako f, można zauważyć, że sieci neuronowe są modelami parametrycznymi zdolnymi do przybliżenia f w postaci f∗θ (symbol ∗ oznacza przybliżenie odwzorowania f, θ reprezentuje zbiór parametrów modelu), jeśli wybrane zostaną odpowiednie architektury modeli. Odpowiednie parametry θ można znaleźć przy użyciu jednej z metod optymalizacji opartych na SGD, jeśli można sformułować odpowiednią funkcję celu. Segmentacja semantyczna może być rozwiązana w sposób nadzorowany, co oznacza, że należy dostarczyć ręczne adnotacje na poziomie pikseli danych treningowych i uwzględnić je w funkcji celu. W przypadku segmentacji obrazów CT nerek przykładem jest zestaw danych KiTS 19 Challenge. Modele deep learning szkolone do rozwiązywania zadania segmentacji semantycznej to zwykle sieci neuronowe konwolucyjne (CNN). 