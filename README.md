Le README du backend est très minimaliste. Il contient uniquement un snippet de test WebSocket à coller dans le navigateur :
html<!-- Coller dans un fichier .html et ouvrir dans le navigateur -->
<script src="sockjs-client"></script>
<script src="stompjs"></script>

<!-- Se connecte à ws://localhost:8080/ws -->
<!-- S'abonne à /topic/shipments (tous les colis) -->
<!-- S'abonne à /topic/shipments/1 (un colis spécifique) -->
C'est tout — il n'y a pas de documentation sur l'installation, les endpoints ou la configuration.
Le README frontend est le fichier généré automatiquement par Angular CLI. Il contient :
CommandeDescriptionng serveDémarrer le serveur de développement → localhost:4200ng generate component nomCréer un nouveau composantng buildBuild de production dans dist/ng testLancer les tests unitaires avec Vitestng e2eTests end-to-end
