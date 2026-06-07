# LabSec3 – Burp Suite et Proxy Android


---

## Contexte

Dans le cadre des travaux pratiques de sécurité applicative mobile, ce laboratoire a pour objectif de mettre en place **Burp Suite** comme proxy d'interception entre un émulateur Android et Internet afin d'observer le trafic réseau généré par les applications et le navigateur.

L'objectif principal est de valider la chaîne de communication entre l'émulateur Android et Burp Suite, puis d'analyser les requêtes HTTP transitant par le proxy.

---

## Objectifs du Laboratoire

* Configurer Burp Suite en mode proxy.
* Vérifier le bon fonctionnement du listener Burp.
* Configurer un proxy manuel sur l'émulateur Android.
* Capturer le trafic HTTP généré par Android.
* Examiner les requêtes et réponses HTTP.
* Comprendre le rôle du certificat CA Burp dans l'inspection HTTPS.

---

## Architecture du Laboratoire

```text
+----------------------+
| Android Emulator     |
| (Navigateur / Apps)  |
+----------+-----------+
           |
           | Proxy HTTP/HTTPS
           |
+----------v-----------+
| Burp Suite           |
| Proxy Listener       |
| Port 8080            |
+----------+-----------+
           |
           | Internet
           |
+----------v-----------+
| Sites Web            |
+----------------------+
```

---

## Mise en Place de Burp Suite

### Démarrage du Proxy

Burp Suite est lancé puis le module **Proxy** est sélectionné.

Pour éviter de bloquer la navigation durant la configuration initiale, l'option **Intercept** est laissée désactivée.

### Burp Suite en mode Proxy

![Burp Proxy](<screens/Capture d'écran 2026-06-01 091544.png>)

Le proxy est opérationnel et prêt à recevoir les connexions provenant de l'émulateur Android.

---

## Vérification du Listener

Avant de configurer Android, il est nécessaire de vérifier qu'un listener Burp est actif.

### Vérification du Proxy Listener

![Proxy Listener](<screens/Capture d'écran 2026-06-01 091634.png>)

Cette étape confirme que Burp écoute correctement sur l'interface réseau de la machine hôte.

---

## Identification de l'Adresse IP de l'Hôte

L'émulateur Android doit connaître l'adresse IP de la machine exécutant Burp Suite.

L'adresse IPv4 locale est récupérée depuis Windows :

### Adresse IPv4 de l'Hôte

![Adresse IP Hôte](<screens/Capture d'écran 2026-06-01 091728.png>)

Cette adresse sera utilisée comme serveur proxy dans la configuration réseau Android.

---

## Configuration du Proxy Android

Les paramètres Wi-Fi de l'émulateur sont modifiés afin d'utiliser un proxy manuel.

Les informations renseignées sont :

| Paramètre  | Valeur                                  |
| ---------- | --------------------------------------- |
| Hôte Proxy | Adresse IPv4 de la machine Windows      |
| Port Proxy | Port du listener Burp (8080 par défaut) |

### Paramétrage du Proxy

![Configuration Proxy Android](<screens/Capture d'écran 2026-06-01 091954.png>)

Une fois cette configuration appliquée, tout le trafic HTTP de l'émulateur est redirigé vers Burp Suite.

---

## Validation de la Capture du Trafic

Après ouverture du navigateur Android et consultation de plusieurs pages web, les requêtes apparaissent dans l'historique Burp.

### Historique HTTP

![HTTP History](<screens/Capture d'écran 2026-06-01 092053.png>)

La présence des requêtes dans **HTTP History** confirme le bon fonctionnement de la chaîne de proxy :

```text
Android Emulator
        ↓
    Burp Suite
        ↓
    Internet
```

---

## Analyse d'une Requête HTTP

Une requête capturée est ouverte afin d'observer son contenu.

### Détails de la Requête

![Détail Requête](<screens/Capture d'écran 2026-06-01 092142.png>)

Les informations suivantes peuvent être consultées :

* Méthode HTTP (GET, POST, etc.)
* URL cible
* En-têtes HTTP (Headers)
* Cookies
* Paramètres de requête
* Données transmises au serveur

Cette étape permet de comprendre précisément les échanges réseau réalisés par l'application ou le navigateur.

---

## Interception Active

Le mode **Intercept** est activé temporairement afin d'observer une requête avant son envoi vers le serveur.

Après vérification du contenu, la requête est transmise puis l'interception est désactivée afin de conserver un environnement stable.

Cette fonctionnalité constitue la base des tests de sécurité applicative réalisés avec Burp Suite.

---

## Gestion du HTTPS

L'inspection du trafic HTTPS nécessite l'installation du certificat racine (CA) généré par Burp Suite.

### Certificat de Laboratoire

![Certificat Android](<screens/Capture d'écran 2026-06-01 092248.png>)

Le certificat est installé uniquement dans l'environnement de test afin de permettre :

* Le déchiffrement du trafic HTTPS.
* L'analyse des requêtes sécurisées.
* Les exercices de sécurité applicative mobile.

> **Important :** Le certificat Burp CA ne doit jamais être conservé sur un appareil de production ou un terminal personnel après les travaux pratiques.

---

## Résultats

Les objectifs du laboratoire ont été atteints avec succès :

* ✅ Burp Suite configuré comme proxy HTTP/HTTPS.
* ✅ Listener Burp vérifié et opérationnel.
* ✅ Proxy Android configuré avec succès.
* ✅ Capture du trafic réseau de l'émulateur validée.
* ✅ Analyse des requêtes HTTP réalisée.
* ✅ Compréhension du mécanisme d'interception HTTPS via certificat CA.

---

## Conclusion

Ce laboratoire a permis de mettre en place un environnement fonctionnel d'observation du trafic Android à l'aide de Burp Suite.

La capture des requêtes HTTP et la compréhension du rôle du certificat CA constituent une étape essentielle avant les futurs travaux de test de sécurité applicative mobile et d'analyse dynamique des applications Android.
