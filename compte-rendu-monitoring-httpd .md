# Compte rendu : Observer HTTP, du navigateur à Wireshark

Architectures et applications web

**Environnement :** Windows, XAMPP (Apache + PHP), Google Chrome, Wireshark avec Npcap (option loopback activée).
Dossier de travail : `C:\xampp\htdocs\mondossier`

![Page de test](<captures/andy 1.png>)

---

## Partie 1 : Observer dans le navigateur

Outil : Chrome, F12, onglet **Network**, avec *Disable cache* et *Preserve log* cochés.

![Outil réseau](<captures/ANDY 2 .png>)

### Étape 1 : Une requête simple

| Élément à relever | Où le trouver | Valeur observée |
| --- | --- | --- |
| Méthode | En-têtes, ligne de requête | `GET` |
| URL complète | En-têtes | `http://localhost/mondossier/formulaire.php` |
| Code de statut | En-têtes, ligne de statut | `200 OK` |
| Version de HTTP | En-têtes | `HTTP/1.1` |
| `Host` | En-têtes de requête | `localhost` |
| `User-Agent` | En-têtes de requête | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/157` |
| `Content-Type` | En-têtes de réponse | `text/html; charset=UTF-8` |
| `Content-Length` | En-têtes de réponse | `386` octets |
| `Server` | En-têtes de réponse | `Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.3.36` |
| Durée totale | Onglet Timing | 8,82 ms (dont 4,48 ms d'attente du serveur) |

![En-têtes de réponse](<captures/ANDY 3 .png>)
![En-têtes de requête](<captures/ANDY 4 .png>)
![Timing](<captures/ANDY 5.png>)

### Étape 2 : Envoi en GET

Le nom saisi apparaît dans l'URL : `formulaire.php?nom=ANDY+DJOMAN` (la page affiche « Bonjour ANDY DJOMAN »). Dans *Payload*, il est listé sous *Query String Parameters*. En PHP, il arrive dans `$_GET`. L'espace est encodé en `+`.

![GET](<captures/ANDY 6.png>)

### Étape 3 : Envoi en POST

L'URL ne change pas. Le nom est dans le **corps** de la requête (*Form Data* : `nom = DJOMAN gneba`, `Content-Length: 17`). En-tête de requête : `Content-Type: application/x-www-form-urlencoded`. En PHP, il arrive dans `$_POST`.

Remarque : un formulaire sans attribut `action` s'envoie à l'URL courante. Après un GET, l'URL gardait `?nom=...` ; il faut repartir de l'URL propre pour bien voir la différence.

![POST Payload](<captures/ANDY 7.png>)
![POST Content-Type](<captures/ANDY 8.png>)

### Étape 4 : Erreur 404

`http://localhost/mondossier/absent.php` renvoie **`404 Not Found`** et la page d'erreur d'Apache « Not Found : The requested URL was not found on this server ». Le code indique un chemin ou un fichier introuvable.

![404](<captures/ANDY 9.png>)

### Étape 5 : Redirection

Deux requêtes apparaissent :
1. `redirige.php` : **`302 Found`**, avec l'en-tête `Location: formulaire.php`
2. `formulaire.php` : `200 OK`

Le serveur a répondu « va voir ailleurs » ; le navigateur a lu l'en-tête `Location` et a envoyé tout seul une nouvelle requête vers `formulaire.php`.

![Redirection](<captures/ANDY 10.png>)

### Étape 6 : Le cache (304)

Avec le cache activé, `test.html` est chargé une première fois en **200**, puis au rechargement (F5) en **`304 Not Modified`**. Le navigateur envoie `If-Modified-Since: Sun, 06 Dec 2026 18:08:32 GMT` et `If-None-Match: "22-661faff40886f"` ; le serveur répond qu'il n'y a pas eu de changement, et le navigateur réutilise sa copie.

![Cache](<captures/ANDY 11.png>)

### Étape 7 : Un vrai site (esatic.ci)

| Mesure | Valeur |
| --- | --- |
| Nombre de requêtes | 204 |
| Volume transféré | 2,2 MB (6,9 MB de ressources) |
| Temps de chargement (Finish) | 45,05 s |
| Versions de HTTP | `h2` (HTTP/2) et `h3` (HTTP/3) |

Un vrai site charge des centaines de ressources (images, scripts, polices, publicités), contre 2 pour la page de test. Les sites modernes utilisent HTTP/2 ou HTTP/3, alors que le serveur local est en HTTP/1.1.

![Vrai site](<captures/ANDY 12 V 2.png>)

---

## Partie 2 : Installation de Wireshark

Wireshark installé avec **Npcap** et l'option **Support loopback traffic**. L'interface *Adapter for loopback traffic capture* est visible.

![Wireshark](<captures/ANDY 13 .png>)
![Interface loopback et filtre tcp port 80](<captures/ANDY 14.png>)

---

## Partie 3 : Capturer et analyser avec Wireshark

Interface : *Adapter for loopback traffic capture*. Filtre de capture : `tcp port 80`.

### Étape 3 : Filtre `http`

Il reste la requête `GET /mondossier/formulaire.php HTTP/1.1` et la réponse `HTTP/1.1 200 OK (text/html)`.

![Filtre http](<captures/andy 17.png>)

### Étape 4 : Les couches

| Couche (cours, ch. 1.4) | Ligne dans Wireshark | Information relevée |
| --- | --- | --- |
| Accès réseau | Null/Loopback | Family : IPv6 (24) |
| Internet | Internet Protocol Version 6 | Source `::1`, Destination `::1` (localhost en IPv6) |
| Transport | Transmission Control Protocol | Port source 59902, port destination 80 |
| Application | Hypertext Transfer Protocol | `GET /mondossier/formulaire.php HTTP/1.1`, Host: localhost, Connection: keep-alive, User-Agent: ... Chrome/157 |

Chaque couche ajoute son en-tête autour de la précédente. Le port source est choisi au hasard par le navigateur ; le port 80 est celui où écoute Apache.

![Couches](<captures/ANDY 16.png>)

### Étape 5 : La poignée de main TCP

Filtre : `tcp.port == 80`.

```
  Navigateur (client)                 Apache (serveur)
  ::1 port 59902                      ::1 port 80

        |  ------- [SYN] ------------->  |   1. « On peut parler ? »
        |  <------ [SYN, ACK] ---------  |   2. « Oui, je t'écoute »
        |  ------- [ACK] ------------->  |   3. « C'est parti »
        |                                |   => connexion ouverte
        |  ------- GET /formulaire.php ->|   requête HTTP
        |  <------ HTTP/1.1 200 OK ------|   réponse HTTP
        |                                |
        |  ------- [FIN, ACK] -------->  |   fermeture
        |  <------ [FIN, ACK] ---------  |   fermeture
        |  ------- [ACK] ------------->  |   => connexion fermée
```

Sur la capture, on observe aussi une seconde connexion (port client 51420) avec la même poignée de main. Les `[FIN, ACK]` arrivent environ 5 s après la réponse, à cause du *keep-alive* (`timeout=5`).

![Poignée de main](<captures/ANDY 16.png>)

### Étape 6 : Suivre le flux TCP

Clic droit sur le GET > Suivre > Flux TCP. La requête apparaît en rouge, la réponse (en-têtes + code HTML) en bleu. Les en-têtes sont les mêmes que dans l'onglet Network, mais on voit ici le texte brut qui a réellement circulé.

![Flux TCP](<captures/ANDY 18.png>)

### Étape 7 : Un formulaire POST en clair

Filtre : `http.request.method == "POST"`. Dans *HTML Form URL Encoded*, la valeur saisie (`nom = MonSecret123`) est lisible en clair. Un mot de passe envoyé ainsi serait lisible par toute personne qui capture le trafic.

![POST en clair](<captures/ANDY 19.png>)

### Étape 8 : La résolution DNS

Interface Wi-Fi, sans filtre de capture. Commande `nslookup www.wikipedia.org`, puis filtre `dns`. On voit la requête *Standard query A www.wikipedia.org* et la réponse *Standard query response* qui contient la même adresse IP que celle affichée par `nslookup` : `www.wikipedia.org` est un alias (CNAME) de `dyna.wikimedia.org`, d'adresse IPv4 `185.15.59.224` et IPv6 `2a02:ec80:300:ed1a::1`. Le DNS passe par UDP, port 53. (La première tentative de `nslookup` a expiré au bout de 2 s, puis la réponse est arrivée.)

![DNS](<captures/ANDY 20.png>)

### Étape 9 : Ce que change HTTPS

Visite de `https://fr.wikipedia.org`, filtre `tls`. On voit des paquets TLSv1.3 et aussi QUIC (HTTP/3).
- **Client Hello** : le nom du site `fr.wikipedia.org` reste visible (*Server Name Indication*).
- **Application Data** : contenu illisible, ni URL complète, ni en-têtes, ni données de formulaire.

![Client Hello](<captures/ANDY 21 .png>)
![Données chiffrées](<captures/ANDY 22.png>)

### Étape 10 : Enregistrement

Capture enregistrée dans `captures/tp2-http.pcapng`.

---

## Réponses aux questions

**1. Pourquoi dit-on que HTTP est sans état ? Qu'est-ce qui permet malgré tout de reconnaître un visiteur ?**
Chaque requête HTTP est indépendante : le serveur ne garde aucun souvenir des requêtes précédentes. Pour reconnaître un visiteur, on utilise les **cookies** : le serveur envoie un identifiant (`Set-Cookie`, par exemple un identifiant de session PHP), que le navigateur renvoie ensuite à chaque requête (`Cookie`).

**2. Où se trouvent les données d'un formulaire en GET ? en POST ? L'une des deux est-elle sûre sans HTTPS ?**
En GET, les données sont **dans l'URL** (`?nom=...`). En POST, elles sont **dans le corps** de la requête. Aucune des deux n'est sûre sans HTTPS : l'étape 7 de la partie 3 montre que les données POST sont lisibles en clair dans Wireshark. POST évite seulement que la donnée apparaisse dans l'URL et l'historique.

**3. Que contient la réponse à une requête `HEAD` ?**
Commande : `curl.exe -I http://localhost/mondossier/formulaire.php`. Résultat obtenu :

```
HTTP/1.1 200 OK
Date: Sun, 06 Dec 2026 23:16:48 GMT
Server: Apache/2.4.65 (Win64) OpenSSL/3.5.1 PHP/8.3.36
X-Powered-By: PHP/8.3.36
Content-Type: text/html; charset=UTF-8
```

La réponse contient **uniquement la ligne de statut et les en-têtes** (`HTTP/1.1 200 OK`, `Date`, `Server`, `Content-Type`...), sans le corps (pas de HTML). Elle sert à vérifier qu'une ressource existe ou a changé sans la télécharger.

![HEAD](<captures/ANDY 23.png>)

**4. Combien de paquets faut-il pour ouvrir une connexion TCP ? À quoi sert chacun ?**
Trois paquets : `SYN` (le client demande l'ouverture), `SYN, ACK` (le serveur accepte et confirme), `ACK` (le client confirme ; la connexion est ouverte).

**5. Quelles informations Wireshark montre-t-il pour un site HTTPS, et lesquelles cache-t-il ?**
Visibles : le **nom du site** (SNI du Client Hello), les **adresses IP**, les **ports**, la **taille** et le **moment** des échanges. Cachés : l'**URL complète**, les **en-têtes**, les **cookies**, le **contenu** des pages et les **données des formulaires**.

---

## Conclusion

Le navigateur montre les échanges HTTP déjà décodés ; Wireshark montre ce qui circule réellement, couche par couche. Ce TP montre que HTTP repose sur TCP, que les données circulent en clair sans HTTPS, et donne une méthode de débogage : lire les codes de statut et les en-têtes, puis descendre aux couches réseau si nécessaire.
