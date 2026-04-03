TP1 : Introduction aux LLM et tokenization
Ce notebook Jupyter présente une introduction pratique à l'utilisation de modèles de langage (LLM) via différentes API (OpenAI, Ollama, Groq) ainsi qu'à la tokenization avec la bibliothèque tiktoken.

📋 Contenu du notebook
Tokenization

Utilisation de tiktoken pour encoder/décoder du texte et compter le nombre de tokens.

Définition d'une fonction tokens_count(prompt, model).

Appel à OpenAI (GPT-4o)

Chargement de la clé API via dotenv.

Création d'un modèle ChatOpenAI et envoi d'une requête système + utilisateur.

Appel à Ollama (Llama 3)

Utilisation de ChatOllama pour interroger un modèle local Llama 3.

Appel à Groq (modèle openai/gpt-oss-120b)

Exemple d'utilisation de ChatGroq avec une clé API Groq.

Tentative de génération d'image

Tentative d'utilisation d'un modèle gpt-5.2 (inexistant) avec bind_tools pour un outil image_generation – cette partie ne fonctionne pas et est laissée à titre d'illustration.

⚙️ Dépendances
Les principales bibliothèques utilisées :

tiktoken

python-dotenv (module dotenv.ipython pour IPython)

langchain_openai

langchain_ollama

langchain_groq

IPython.display

Installez-les avec :

bash
pip install tiktoken python-dotenv langchain langchain-openai langchain-ollama langchain-groq
🔑 Configuration des clés API
Le notebook charge les clés via load_dotenv(override=True). Assurez-vous d’avoir un fichier .env contenant :

text
OPENAIAPIKEY=
GROQAPIKEY=
▶️ Exécution
Exécutez les cellules dans l’ordre.
Les appels aux modèles OpenAI et Groq nécessitent une connexion Internet et une clé valide.
Ollama doit être installé localement et le modèle llama3 disponible (ollama pull llama3).