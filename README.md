# Prognozowanie Wyników Skoków Narciarskich na Igrzyskach Olimpijskich

## Opis projektu

Celem tego projektu jest analiza możliwości przewidywania wyników konkursów indywidualnych w skokach narciarskich mężczyzn z wykorzystaniem danych historycznych z Pucharu Świata oraz prostych modeli matematycznych.

Projekt składa się z dwóch głównych części:
- **Sezon 2021/2022** – budowa modelu i porównanie prognoz z rzeczywistymi wynikami Igrzysk Olimpijskich 2022.
- **Sezon 2025/2026** – prognoza wyników Igrzysk Olimpijskich 2026 na podstawie dotychczasowych wyników.

## Zastosowane modele

1. **Model ważonej sumy wyników**: Opiera się na ważonej sumie wyników z Pucharu Świata, z większym wpływem wyników bliższych igrzyskom.
2. **Model statystyczny**: Traktuje wyniki jako zmienne losowe i używa symulacji do oszacowania prawdopodobieństw zwycięstwa.

## Dane

Dane wejściowe to wyniki indywidualnych konkursów Pucharu Świata, pozyskane ze strony [skijumping.pl](https://www.skijumping.pl/).

## Wymagania

- Python 3.x
- pandas
- numpy
- Jupyter Notebook

## Jak uruchomić

1. Zainstaluj wymagane biblioteki: `pip install pandas numpy`
2. Otwórz `project.ipynb` w Jupyter Notebook.
3. Wykonaj komórki w kolejności.