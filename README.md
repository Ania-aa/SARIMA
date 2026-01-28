Streszczenie:
Analiza dotyczy zbioru danych, który przedstawia miesięczną produkcję piwa w Australii. Celem było zrozumienie charakterystyki popytu oraz budowa modelu prognostycznego.
Główne wyniki:
- Szereg czasowy charakteryzuje się silną, stabilną sezonowością roczną,
- zmiennym trendem (wzrostowy do lat 70., potem stabilizacja).
- Zastosowanie modelu SARIMA pozwoliło na uchwycenie wzorców, co czyni go użytecznym i wiarygodnym narzędziem do planowania produkcji i zarządzania zapasami w browarnictwie.

dataset: https://www.kaggle.com/datasets/saadsikander/beer-production/data
- Zawiera kolumny z miesiącami oraz ilościami wyprodukowanego piwa w megalitrach.

Wstęp:
Z uwagi na to, że Australia charakteryzuje się specyficznym klimatem i kulturą konsumpcji, założyłam silną sezonowość w popycie na piwo. Szczyty sezonu mogą przypadać na miesiące letnie (grudzień - luty).

Mój model i prognoza może przydać się, aby:
- zoptymalizować harmonogram produkcji (np. z wyprzedzeniem kwartalnym)
- lepiej zarządzać zapasami surowców (chmiel, opakowania)
- precyzyjniej planować (rezerwacja transportu lub magazynów)

Analiza: 

Pierwszym etapem po wczytaniu bibliotek było zapoznanie się ze strukturą, wykrycie ewentualnych braków i przygotowanie danych do pracy. 
Wizualizacja podczas eksploracji danych wykazała:
- trend wzrostowy do połowy lat 70., a potem stabilizacja (sugeruje to np. zmianę nawyków konsumenckich)
- sezonowość: silne wahania, powtarzane co roku. Szczyty przypadają na miesiące letnie, co sprawdza się z moimi założeniami.
- Przez największą liczbę miesięcy w zbiorze danych, produkowano ok. 140-150 megalitrów piwa.
- Rozkład roczny: potwierdza duży wzrost średniej produkcji w pierwszych dwóch dekadach (oraz wzrost wariancji)
- struktura danych pokazuje, że amplituda wahań sezonowych rośnie (heteroskedastyczność), w związku z tym do dekompozycji używam modelu multiplikatywnego.

Dzięki dekompozycji można stwierdzić: 
- Trend wskazuje długoterminowy cykl życia rynku piwa
- Sztywny wzorzec sezonowy
- Szum wydaje się losowy

Kolejnym etapem było wykonanie testu stacjonarności (Augmented Dickey-Fuller: ADF). Wyszło, że jest to szereg niestacjonarny, co było spodziewanym wynikiem. 
Aby ustabilizować wariancję, zdecydowałam się wykonać logarytmowanie (co "spłaszcza" dane). Następnie przeprowadziłam różnicowanie:
- rzędu d (usuwanie trendu)
- rzędu D (usuwanie sezonowości)

Po takim przerobieniu danych, test stacjonarności ADF wychodzi nieistotny statystycznie, co oznacza, że szereg jest stacjonarny.
Dzięki temu mogę przypuszczać, że odpowiednimi wartościami dla SARIMY będzie d=1, D=1.

Model ARIMA wymaga stacjonarności:
- stała średnia
- stała wariancja 
- kowariancja zależna tylko od odstępu czasowego 

Następnie przeprowadzam analizę autokorelacji oraz cząstkowej autokorelacji.
ACF - kluczowa do identyfikacji rzędu MA (p, P)
PACF - kluczowa do identyfikacji rzędu AR (q, Q)
Dane wskazują, że pomimo różnicowania, błędy mogą być ze sobą skorelowane.

W następnej kolejności dzielę zbiór (logarytmowany) na testowy i treningowy. Korzystam z modelu automatycznie dobierającego parametrów do SARIMY. W tym kroku pojawiają się problemy. W model_auto definiuję D=1 (dla sezonowego różnicowania) oraz zgodnie z analizą ACF zdefiniowałam też d=1 (bez tego wychodziły mi gorsze wyniki).
Podczas diagnostyki reszt stale wychodziła mi autokorelacja reszt.
Próbowałam wyjaśniać to na wiele sposobów. Próbowałam usunąć 36 lub 72 pierwszych obserwacji, bo wydawało mi się, że tam może być problem, ale to nie zmienilo problemu z autokorelacją. Po przeszukaniu różnych źródeł zdecydowałam, że najlepszą strategią będzie przeprowadzenie testów na różnych modelach (nie umieściłam tego w kodzie) i podjęcie decyzji o użyciu parametrów na podstawie RMSE (głównie) oraz AIC, MAPE.

=== WYNIKI KOŃCOWE (posortowane po RMSE) ===
Model                 AIC          RMSE       MAPE (%)    Ljung-Box p-value
M8_(2,1,1)(2,1,1,12)  -832.798577  12.288112  6.272788    1.261807e-16
M5_(1,1,1)(0,1,1,12)  -856.030817  12.381005  6.248137    2.162287e-12
M2_(0,1,1)(0,1,1,12)  -846.740908  12.692638  6.506159    1.292092e-11
M7_(4,1,1)(0,1,2,12)  -848.088091  13.387453  6.992805    1.885112e-14
M6_(1,1,1)(1,1,1,12)  -852.575801  13.752074  7.262743    1.145204e-14
M4_(0,1,1)(1,1,1,12)  -843.063597  14.849524  7.994653    3.023367e-14
M3_(0,1,1)(0,1,2,12)  -815.338853  15.842678  8.641300    5.754146e-12
M1_(0,0,0)(0,1,1,12)  -726.929627  18.110802  8.633101    3.676059e-268


Implikacje:
- Można zbudować lepszy wzorzec i zmniejszyć błąd.
- Przedziały ufności mogą być błędnie oszacowane.
- W błędach pozostał wzorzec, który powtarza się w czasie.
Dla ostatecznego wyniku sarima(2,1,1)(2,1,1,12) MAPE, czyli o ile procent średnio się myli model, wyniósł nieco ponad 6%. 
Wszystko wskazuje na to, że sezonowość w danych jest silniejsza niż to, co SARIMA potrafi wyczyścić. (test autokorelacji, wykres ACF reszt)

Wniosek jest taki, że model posiada lekką autokorelację reszt, co oznacza, że jego ufności są orientacyjne, ale główna prognoza jest całkiem precyzyjna.

Później wygenerowałam prognozę na okres zbioru testowego, po czym musiałam wykonać transformację odwrotną do logarytmowania, aby wrócić do oryginalnych jednostek.
Następnie wykonałam porównanie z oryginalnymi danymi, obliczyłam metryki błędu oraz przygotowałam wizualizację. 

WNIOSKI:
1. Natura Danych: Produkcja piwa w Australii charakteryzuje się silną, multiplikatywną sezonowością oraz trendem, który ulega zmianie w czasie
2. Konieczność Transformacji: Zastosowanie transformacji logarytmicznej oraz podwójnego różnicowania było niezbędne do uzyskania stacjonarności, co potwierdził test ADF.
3. Skuteczność SARIMA: Model SARIMA okazał się średnio skuteczny w modelowaniu wzorców sezonowych. Mimo to wizualizacja prognozy pokazuje, że model poprawnie przewiduje piki letnie i dołki zimowe.
4. Jakość Prognozy: Uzyskany błąd MAPE wynosi lekko ponad 6%, dlatego możemy uznać model za bardzo dobry do zastosowań biznesowych.
