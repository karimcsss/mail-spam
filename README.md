Mail Spam Classifier
Ce projet est un notebook Google Colab qui entraîne un modèle de machine learning pour classer les emails en spam ou ham (non-spam).
Étapes principales


Dataset : spam_ham_dataset.csv

Nettoyage des textes (\r\n remplacés par des espaces).

Prétraitement du texte

Conversion en minuscules.

Suppression de la ponctuation.

Suppression des stopwords (NLTK).

Stemming (PorterStemmer).

Construction du corpus.

Vectorisation

Utilisation de CountVectorizer pour transformer les textes en vecteurs numériques.

Entraînement du modèle

Séparation train/test avec train_test_split.

Modèle : RandomForestClassifier.

Évaluation avec .score().

Prédiction sur un email individuel

Exemple : df.text.values[10].

Application du même pipeline de nettoyage.

Transformation avec vectorizer.

Prédiction avec clf.predict().

 Résultats
Le modèle atteint une bonne précision sur l’ensemble de test.

Exemple : l’email numéro 10 est correctement identifié comme spam.

 Technologies utilisées
Python (pandas, numpy, scikit-learn, nltk)

Google Colab pour l’exécution du notebook