# Installation et Lancement

Pour utiliser cette application sur votre machine locale, suivez ces étapes.

## Prérequis

* [Python 3.7+](https://www.python.org/downloads/)
* [Git](https://git-scm.com/downloads)

## Étapes d'installation

1.  **Cloner le dépôt :**
    Ouvrez un terminal et clonez ce projet :
    ```bash
    git clone [https://github.com/Mart1Portfolio/V-Lille-Dash.git](https://github.com/Mart1Portfolio/V-Lille-Dash.git)
    cd V-Lille-Dash
    ```

2.  **Créer un environnement virtuel (Recommandé) :**
    Cela permet d'isoler les dépendances du projet.
    ```bash
    python -m venv venv
    ```
    Activez-le :
    * Sur Windows : `.\venv\Scripts\activate`
    * Sur macOS/Linux : `source venv/bin/activate`

3.  **Installer les dépendances :**
    Toutes les bibliothèques nécessaires sont listées dans `requirements.txt`.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Lancer l'application :**
    Le point d'entrée principal est `app.py`.
    ```bash
    python app.py
    ```

5.  **Accéder à l'application :**
    Ouvrez votre navigateur web et rendez-vous à l'adresse (par défaut) :
    [http://127.0.0.1:8050/](http://127.0.0.1:8050/)