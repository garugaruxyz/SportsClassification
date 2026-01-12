# SportsClassification

# Specifiche del progetto

A partire dal dataset fornito il gruppo deve definire un progetto originale su tutto l’archivio o su un suo
sottoinsieme. L’eventuale scelta del sottoinsieme deve essere motivata.

Il progetto consiste nella progettazione, realizzazione, e valutazione di un sistema e/o app che usi il DB di immagini
selezionato e che abbia almeno le seguenti componenti obbligatorie:

- [Task 1] Addestramento iniziale del modello sul training set fornito
- Classificazione del test set nelle classi previste dal dataset
- [Task 2] Classificazione del test set degradednelle classi previste dal dataset secondo approcci non
    necessariamente alternativi né limitati:
       - Enhancement unsuperviseddelle immagini del test degradato (ovvero: non è possibile usare il test non degradato come
          ground-truth)
       - Addestramento del classificatore per trattare tramite data augmentationanche le immagini degradate
- [Task 3] Supponendo di non avere a disposizione il training, usare il validationper fare addestramento di un
    classificatore che non sia derivato dai classificatori precedentemente sviluppati.
- Valutazione oggettiva dei risultati di classificazione
- Analisi visuale di casi considerati significativi
- Confronto oggettivo delle diverse strategie provate per arrivare alla soluzione finale

Opzionale:

- [...] altre funzionalità ragionevolmente motivate, a scelta del gruppo


# Descrizione del Dataset

- 100 classi
- Training set: circa 14000 immagini
- Validationset: 500 immagini
- Test set: 500 immagini
- Test set degradato: 500 immagini
- Annotazioni: ground truth associata al training set, validationset e test set fornita con unico file.csv
