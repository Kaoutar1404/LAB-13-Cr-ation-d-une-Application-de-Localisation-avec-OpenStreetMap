# 🗺️ MapApplication — Android GPS + OpenStreetMap + PHP + MySQL
## 📌 Description
Ce projet est une application Android qui :
- 📍 Récupère la position GPS du smartphone
- 🌍 Affiche les positions sur une carte (OSMDroid / OpenStreetMap)
- 🌐 Envoie les données vers un serveur PHP
- 🗄️ Stocke les positions dans une base MySQL
- 📡 Récupère les positions et les affiche sous forme de markers
---
# 🏗️ Architecture globale
### 📱 Côté Android
- GPS (LocationManager)
- Interface utilisateur simple
- Carte OpenStreetMap (OSMDroid)
- Volley pour HTTP
### 🌐 Côté serveur
- PHP (API REST simple)
- MySQL (stockage des positions)
- PDO (connexion sécurisée)
---
# ⚙️ Étape 1 : Configuration du projet Android
## 📌 Création du projet
- Nom : MapApplication
- Package : com.example.mapapplication
- Langage : Java
- Min SDK : API 24 (Android 7.0)
---
## 📌 build.gradle.kts
```kotlin
dependencies {
    implementation(libs.appcompat)
    implementation(libs.material)
    implementation(libs.activity)
    implementation(libs.constraintlayout)
    implementation(libs.volley)
    implementation(libs.maps.core)
    implementation(libs.osmdroid)
}

⸻

📌 Network Security Config

<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">10.0.2.2</domain>
    </domain-config>
</network-security-config>

⸻

⚠️ Important

* Android bloque HTTP par défaut (API 28+)
* 10.0.2.2 = localhost (émulateur)

⸻

📱 Étape 2 : Interface utilisateur

📌 activity_main.xml

<Button
    android:id="@+id/btnMap"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Afficher La Map"/>

⸻

📌 activity_google_map.xml

<org.osmdroid.views.MapView
    android:id="@+id/map"
    android:layout_width="match_parent"
    android:layout_height="match_parent"/>

⸻

📍 Étape 3 : Permissions Android

<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.INTERNET" />

⸻

⚠️ Runtime permissions

Depuis Android 6+ :

* permissions demandées à l’exécution
* sinon crash ou GPS inactif

⸻

📡 Étape 4 : GPS (LocationManager)

Fonctionnement :

* GPS_PROVIDER → précision élevée
* NETWORK_PROVIDER → rapide mais moins précis

locationManager.requestLocationUpdates(
    LocationManager.GPS_PROVIDER,
    60000,
    150,
    locationListener
);

⸻

📌 Données récupérées

* Latitude
* Longitude
* Altitude
* Précision

⸻

🌐 Étape 5 : Envoi des données (Volley)

String insertUrl = "http://10.0.2.2/map_project/createPosition.php";

Paramètres envoyés :

* latitude
* longitude
* date
* imei (ANDROID_ID)

⸻

📌 Exemple POST

params.put("latitude", lat + "");
params.put("longitude", lon + "");
params.put("date", sdf.format(new Date()));
params.put("imei", androidId);

⸻

🗺️ Étape 6 : Carte OpenStreetMap (OSMDroid)

📌 Initialisation

map.setTileSource(TileSourceFactory.MAPNIK);
map.setZoom(15.0);
map.setBuiltInZoomControls(true);

⸻

📌 Ajouter marker

Marker marker = new Marker(map);
marker.setPosition(new GeoPoint(lat, lng));
map.getOverlays().add(marker);

⸻

📌 Redimensionnement icône

* Bitmap marker.png
* conversion + resize 80x80

⸻

🌐 Étape 7 : Backend PHP

📌 Base de données

CREATE TABLE positions (
  id INT AUTO_INCREMENT PRIMARY KEY,
  latitude DOUBLE NOT NULL,
  longitude DOUBLE NOT NULL,
  date DATETIME NOT NULL,
  imei VARCHAR(50) NOT NULL
);

⸻

📌 createPosition.php

* reçoit POST
* vérifie données
* insère en base

Sécurité :

* PDO
* requêtes préparées
* protection injection SQL

⸻

📌 getPosition.php

Retourne :

{
  "success": true,
  "positions": [
    {
      "latitude": "...",
      "longitude": "..."
    }
  ]
}

⸻

📊 Fonctionnement global

1. 📍 GPS détecte position
2. 📡 Android récupère coordonnées
3. 🌐 Envoi HTTP POST (Volley)
4. 🗄️ PHP stocke en MySQL
5. 📥 Android récupère les positions
6. 🗺️ Affichage sur OpenStreetMap

⸻

📌 Google Maps Activity (optionnel)

Fonction :

* affichage carte Google Maps
* markers dynamiques
* zoom automatique

⸻

🔑 API Google Maps

* création Google Cloud Project
* activation Maps SDK
* ajout clé API dans google_maps_key

⸻

⚡ Optimisations

✔️ Un seul marker mobile
✔️ Animation caméra
✔️ Réduction requêtes GPS
✔️ JSON structuré côté backend

⸻

🚀 Améliorations possibles

* 🔐 Authentification API (token)
* 📍 Historique des positions
* 🗺️ Heatmap GPS
* 📊 Dashboard web admin
* 🔔 Tracking en temps réel WebSocket

⸻

🧠 Technologies utilisées

* Android (Java)
* OSMDroid / OpenStreetMap
* Google Maps (optionnel)
* PHP (PDO)
* MySQL
* Volley HTTP
* GPS Android
