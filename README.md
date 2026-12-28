<div align="center">

# 🎵 Co decyduje o popularności piosenki?

**Eksploracyjna analiza danych na zbiorze Spotify Tracks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

</div>

---

## O projekcie

Projekt na przedmiot *Eksploracyjna Analiza Danych*. Sprawdzam w nim, czy popularność utworu na Spotify da się
przewidzieć na podstawie jego brzmienia, gatunku i innych cech.

Korzystam ze zbioru [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)
z Kaggle: 114 000 wierszy i 114 gatunków muzycznych.

## Najważniejsze wnioski

- **Najbardziej liczy się gatunek.** Sam wyjaśnia 48,5% zmienności popularności, a wszystkie cechy dźwięku razem tylko 7,1%.
- **Najpopularniejsze są utwory „pośrodku”.** Bardzo spokojne i bardzo energiczne wypadają gorzej.
- **Utwory z wokalem są popularniejsze** od instrumentalnych.
- **Tonacja, tryb i tempo** praktycznie nie mają znaczenia.
- **Prawie 29% wierszy trzeba było usunąć**, głównie przez duplikaty, choć zbiór na pierwszy rzut oka wyglądał na czysty.

![Jaką część zmienności popularności wyjaśnia dany zestaw cech](img/czynniki.png)

![Popularność a wybrane cechy utworów](img/zaleznosci.png)

## Etapy

| Etap | Co zawiera | Otwórz |
|---|---|---|
| [1. Charakterystyka zbioru](Projekt_Etap1.ipynb) | Struktura danych, statystyki opisowe, rozkłady cech i cel analizy | [Colab](https://colab.research.google.com/github/Jakub-Borowik/EAD/blob/main/Projekt_Etap1.ipynb) |
| [2. Czyszczenie danych](Projekt_Etap2.ipynb) | Duplikaty, ukryte braki danych, wartości odstające, typy | [Colab](https://colab.research.google.com/github/Jakub-Borowik/EAD/blob/main/Projekt_Etap2.ipynb) |
| [3. Badanie zależności](Projekt_Etap3.ipynb) | Profilowanie, korelacje, gatunki, analiza wielowymiarowa i weryfikacja hipotez | [Colab](https://colab.research.google.com/github/Jakub-Borowik/EAD/blob/main/Projekt_Etap3.ipynb) |

Liczba wierszy na kolejnych etapach:

```mermaid
flowchart LR
    A["Dane surowe<br/>114 000"] -- "duplikaty i uszkodzony wiersz" --> B["Po czyszczeniu<br/>81 343"]
    B -- "miksy DJ-skie, nagrania mówione<br/>i popularność = 0" --> C["Do analizy zależności<br/>75 382"]
```

## Uruchomienie

Najłatwiej otworzyć notebooki w Google Colab, z linków w tabeli powyżej.

1. **Etapy 1 i 2** same pobierają dane z Kaggle, wystarczy uruchomić wszystkie komórki.
2. Etap 2 zapisuje plik `spotify_clean.csv`. Pobierz go i wrzuć na Dysk Google do folderu `Projekt_EAD`.
3. **Etap 3** wczytuje dane z tego folderu, więc na początku poprosi o dostęp do Dysku.

W folderze `Projekt_EAD` powinien być tylko ten jeden plik CSV.

## Technologie

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, scikit-learn i ydata-profiling.

---

<div align="center">

**Autor:** [Jakub Borowik](https://github.com/Jakub-Borowik)

</div>
