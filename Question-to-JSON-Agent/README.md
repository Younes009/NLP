# Question → JSON

Petit agent web local : donnez une consigne, un texte et un schéma JSON Schema, puis obtenez un objet généré par le modèle et validé localement.

## Démarrage rapide avec Qwen fourni dans `LOCAIL`

1. Ouvrez `LOCAIL\Start-Qwen3-8B.bat` et laissez le serveur tourner. Il expose Qwen3-8B sur `http://127.0.0.1:8080`.
2. Lancez `Start-Agent.bat` dans ce dossier. Au premier lancement, le script crée un environnement Python et installe les dépendances.
3. Ouvrez `http://127.0.0.1:8000` si l’onglet ne s’ouvre pas automatiquement.

## Utiliser Ollama à la place

Dans PowerShell, configurez avant de lancer l’application :

```powershell
$env:LLM_PROVIDER = "ollama"
$env:LLM_BASE_URL = "http://127.0.0.1:11434"
$env:LLM_MODEL = "qwen3:8b"
ollama serve
```

Dans une autre fenêtre, vérifiez que le modèle est installé (`ollama list`) et lancez `Start-Agent.bat`. Adaptez `LLM_MODEL` au nom exact affiché par Ollama. Pour revenir au serveur Qwen fourni, utilisez les valeurs `llamacpp`, `http://127.0.0.1:8080` et `Qwen3-8B`.

`.env.example` documente les réglages disponibles ; l’application lit les variables d’environnement du terminal.

## Données et limites

L’interface et le backend écoutent uniquement sur `127.0.0.1`. Le texte reste sur la machine. Le modèle ne sait extraire que les informations présentes dans le texte ; ajoutez les propriétés nécessaires au schéma et indiquez si des champs peuvent être `null`. Les sorties sont contrôlées avec JSON Schema avant affichage.
