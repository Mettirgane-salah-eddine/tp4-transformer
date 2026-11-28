# TP4 — Architecture Transformer

Notebook sur les architectures de traitement de séquences : RNN, LSTM, puis
Transformer avec les mécanismes d'attention, suivis de GPT-2 et BERT.

Trois exercices sont implémentés à la fin :
- `EnergyTransformer` pour prédire la consommation électrique horaire à partir
  des 24 dernières heures, comparé à la persistance et à la veille ;
- un mini-GPT autorégressif au niveau du caractère, avec masque causal et
  génération à différentes températures ;
- un mini-BERT bidirectionnel entraîné à retrouver des mots masqués.

Le fichier `corpus.txt` contient le petit corpus utilisé par les deux
exercices de génération.

Ouvrir `TP4_METTIRGANE_Salah_Eddine_G2.ipynb` et exécuter les cellules
dans l'ordre. L'exercice 1 lit `household_power_consumption.txt`, à extraire
de l'archive du jeu de données.
