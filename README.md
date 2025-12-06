🏛️ Real-Time Historical Monuments Detection & Optimal Tour


🌟 Idée du projet

Imaginez une application capable de **détecter instantanément tous les monuments historiques autour de vous** pendant que vous vous déplacez dans une ville.  
Grâce à la détection en **temps réel**, l’utilisateur peut voir les monuments situés dans un **rayon configurable** autour de sa position, lui offrant une expérience immersive unique.  

Mais ce n’est pas tout : lorsqu’il choisit de s’arrêter ou de définir sa position manuellement, l’application peut générer un **parcours optimal**, permettant de visiter tous les monuments détectés via **le chemin le plus court possible**.  

Cette approche révolutionne l’expérience touristique :  
- Découverte **instantanée** et interactive des monuments.  
- Planification **intelligente** des visites.  
- Gain de temps et optimisation de l’expérience culturelle.  

C’est une idée **innovante et pratique**, combinant géolocalisation, traitement en temps réel et optimisation de parcours pour créer une solution unique pour les voyageurs et passionnés d’histoire.

🌍 Importance pour les touristes

    - 🧭 **Exploration facile** : voir tous les monuments autour de soi en temps réel.  
    - 🕒 **Gain de temps** : itinéraire optimal pour visiter plusieurs sites rapidement.  
    - 🎒 **Autonomie et flexibilité** : se déplacer librement tout en découvrant l’histoire.  
    - 🌐 **Planification intelligente** : même dans une ville inconnue, l’utilisateur bénéficie d’un guide interactif personnalisé.

🛠️ Technologies utilisées

**Frontend**
- ⚛️ **React** : interface interactive et responsive.  
- 🌐 **WebSocket** : communication temps réel entre front-end et back-end pour les positions de l’utilisateur.

**Backend**
- ⚡ **FastAPI** : microservices et APIs performants.  
- 🛡️ **API Gateway** : point d’entrée unique pour gérer les positions et orchestrer les microservices.  
- 🧩 **Microservices** :  
  - **Monument Detection Service**  
    - Détecte les monuments via **Overpass API (OSM)**.  
    - Utilise **Shapely 🗺️** pour les calculs géospatiaux et distances.  
    - Publie les résultats sur des topics Kafka pour le front-end et le service de tour optimal.  
  - **Optimal Tour Service**  
    - Consomme les monuments détectés et calcule **le parcours optimal**.  
    - Utilise **l’algorithme de Christofides** et **OSMNX** pour travailler sur un graphe routier réel.
    
 **Communication et architecture**
- 🔄 **Kafka** : communication asynchrone et résiliente entre microservices.  
- 📡 **Topics Kafka** : chaque position est publiée et consommée, séparant la détection des monuments et le calcul du parcours.

🚀 Fonctionnement global

1. L’utilisateur envoie sa **position GPS en temps réel**.  
2. L’**API Gateway** reçoit la position et la publie dans un **topic Kafka**.  
3. **Monument Detection Service** :  
   - Interroge Overpass API pour récupérer les monuments autour.  
   - Calcule les distances avec Shapely.  
   - Publie les résultats vers le front-end et le service Optimal Tour.  
4. **Optimal Tour Service** :  
   - Consomme les monuments détectés.  
   - Calcule le **parcours optimal** pour visiter tous les monuments détectés.  
5. Le front-end affiche **les monuments et le chemin optimal en temps réel**.


