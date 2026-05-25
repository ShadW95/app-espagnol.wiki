Nom du projet : Révision Espagnol Sud-Américain

Type d'application : Progressive Web App (PWA) 100% autonome et utilisable hors ligne.

Cible : Voyageurs et apprenants de l'espagnol d'Amérique Latine (focus sur la déclinaison des pronoms sans vosotros, utilisation exclusive de ustedes pour la 2e personne du pluriel).

Stack Technique : Architecture mono-fichier (Single-Page App) en HTML5, CSS3 (Variables natives, Mobile-First), JavaScript (Vanilla ES6), Service Worker (Gestion du cache et mode déconnecté) et Web App Manifest.

2. Architecture Fonctionnelle & Écrans
L'application est structurée en une seule page dynamique divisée en 4 écrans principaux activés par injection de classes CSS (.screen.active) :

Menu Principal : Sélection du mode d'apprentissage (QCM ou Saisie Libre) et accès au Dictionnaire. Intègre un bouton d'installation PWA natif déclenché par l'événement beforeinstallprompt.

Écran de Configuration : Sélection fine des temps à réviser via des cases à cocher (Présent, Passé Simple, Futur, Formes Seules : Participe/Gérondif).

Zone de Quiz : * Affiche le verbe en français, l'infinitif espagnol et le pronom cible.

Mode QCM : Génération dynamique de 3 propositions (la réponse correcte + 2 distracteurs issus des autres formes du même verbe).

Mode Saisie Libre : Champ texte à validation intelligente (insensible à la casse et aux accents pour le calcul du score, mais affichage de la correction exacte).

Zone de Feedback : Révèle le tableau complet de conjugaison du temps sélectionné dès la validation, avec mise en évidence visuelle de l'irrégularité.

Dictionnaire des Verbes : Liste triée par ordre alphabétique français. Un clic sur un verbe ouvre une fenêtre modale affichant l'intégralité de ses formes et de ses temps (Présent, Passé Simple, Futur, Participe, Gérondif) avec coloration des irrégularités.

3. Spécificités Techniques Clés
Algorithme de Coloration Dynamique (« Le Code Rouge ») : La fonction JavaScript highlightIrregularity(infFull, conj) analyse la racine du verbe à l'infinitif et compare la forme conjuguée pour y détecter les anomalies (diphtongues, affaiblissements, modifications orthographiques type zc, g, y). Elle enveloppe automatiquement la partie irrégulière dans une balise <span class="irregular"> colorée en rouge/fond rose.

Gestion des Données (Data Layer) : Les données de conjugaison sont stockées au format CSV brut directement encapsulé dans une chaîne de caractères JavaScript (const csvData = ...) pour garantir l'absence totale de requêtes réseau (sécurité absolue hors ligne). Un parseur de CSV personnalisé gère l'extraction des chaînes complexes incluant des guillemets et des virgules.

Composant PWA :

manifest.json : Configure le comportement autonome (mode standalone, orientation portrait, thématique couleur chaleureuse #E65100).

sw.js : Intercepte les requêtes réseau pour servir prioritairement les ressources du cache applicatif local (stratégie Cache-First).