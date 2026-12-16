# Bachelorarbeit-KI-Schlafphasen Übersicht über die Dateien:

## Participant Exploration.ipynb
-> Notebook mit Train-Test-Val Split, stratifiziert nach RLS- und Apnoe- Diagnosen in der participant_info.csv Datei

## DREAMT_erstes_Training.ipynb
-> Notebook mit dem Ersten Training (CNN-LSTM, einmal mit unidirektionalem LSTM mit 31 Units, dann bidirektionales mit 16 und bidirektionales mit 32), von dem wir uns letzte Woche die Ergebnisse mit bidirektionalem 16-Unit-LSTM abgeschaut haben. Alles Evaluiert am Testset. Mit Sigmoid statt Softmax, nicht korrigiert.

## DREAMT_Model_Selection NEU (Softmax).ipynb
-> Notebook mit den Modell-Varianten die ich seit letzter Woche ausprobiert habe (verschiedene Batch Sizes, Lernraten, kleineres Modell, usw.). Alle Evaluiert am Validierungsset. 

## DREAMT_Model_Selection VERALTET (Sigmoid).ipynb
-> Veraltete Version des Notebooks mit Sigmoid statt Softmax

Link zum verwendeten Datensatz:
https://physionet.org/content/dreamt/2.2.0/
