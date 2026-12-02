# TP Jenkins – Convertisseur de températures

## Dépôt GitHub
Créer un dépôt public `convertisseur-temperature`, puis exécuter :
```bash
git init
git add .
git commit -m "Initialisation du convertisseur"
git branch -M main
git remote add origin https://github.com/VOTRE_COMPTE/convertisseur-temperature.git
git push -u origin main
```

## Tester localement
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pytest -v
streamlit run app.py
```
Ouvrir http://localhost:8501.

## Docker
```bash
docker build -t convertisseur-temperature .
docker run -d -p 8501:8501 --name convertisseur convertisseur-temperature
docker rm -f convertisseur
```

## Jenkins et Docker Hub
1. Remplacer `TON_IDENTIFIANT_DOCKERHUB` dans le Jenkinsfile.
2. Créer un Personal Access Token Docker Hub Read & Write.
3. Dans Jenkins, créer un credential Username with password : username Docker Hub, password = token, ID = `dockerhub`.
4. Créer un job Pipeline > Pipeline script from SCM > Git, URL du dépôt, branche `*/main`, Script Path `Jenkinsfile`.
5. Lancer le build.

Jenkins doit avoir Python 3, le client Docker et l'accès au daemon Docker. Le token ne doit jamais être écrit dans le dépôt.

## Télécharger depuis Docker Hub
```bash
docker pull VOTRE_COMPTE/convertisseur-temperature:latest
docker run -d -p 8501:8501 --name convertisseur VOTRE_COMPTE/convertisseur-temperature:latest
```
