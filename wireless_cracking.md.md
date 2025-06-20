# Wireless Penetration Testing - Basics

## Introduction
Dans le paysage technologique actuel, les **réseaux sans fil** sont devenus un pilier incontournable de l'infrastructure réseau des entreprises. Leur souplesse, leur facilité de déploiement et leur adaptabilité aux environnements mobiles en font une solution privilégiée face aux contraintes de connectivité. Il n’est plus rare de rencontrer des équipements (ordinateurs portables, tablettes, imprimantes, voire certains serveurs) dépourvus d’interfaces Ethernet câblées, ne comptant que sur le Wi-Fi pour assurer leur communication avec le reste du réseau.

Cependant, cette omniprésence du sans-fil s’accompagne de nouveaux risques en matière de sécurité. Contrairement aux réseaux câblés, où l'accès physique est souvent nécessaire pour tenter une intrusion, un réseau Wi-Fi peut être la cible d'attaques à distance, parfois même sans laisser de traces visibles. Cela en fait une surface d’attaque particulièrement sensible.

Dans cette partie, nous concentrerons nos tests principalement sur les réseaux protégés par le **protocole WPA2 (Wi-Fi Protected Access II)**, aujourd’hui largement répandu dans les environnements professionnels et domestiques. **Le protocole WEP (Wired Equivalent Privacy)**, quant à lui, est considéré comme obsolète en raison de ses nombreuses failles de sécurité et n’est pratiquement plus utilisé dans les réseaux modernes.

Pour mener nos tests d'intrusion, nous nous appuierons sur une sélection d’outils open source intégrés dans **Kali Linux**, une distribution spécialisée dans la sécurité offensive. Parmi ces outils, **Aircrack-ng** et **Wifite** seront utilisés pour illustrer différentes techniques.

## Etape de test avec Aircrack-ng

### C'est quoi Aircrack-ng

**Aircrack-ng** est une suite d’outils open source utilisée pour auditer la sécurité des réseaux Wi-Fi. Développée principalement pour Linux, cette suite permet de capturer, analyser et casser les clés de sécurité des réseaux sans fil (WEP, WPA, WPA2).

### Différents outils d'Aircrack-ng

La suite est composée de plusieurs outils, chacun ayant une fonction précise :

| Outil         | Description                                                                                      |
|---------------|--------------------------------------------------------------------------------------------------|
| `airmon-ng`   | Met la carte Wi-Fi en mode moniteur, nécessaire pour capturer les paquets.                       |
| `airodump-ng` | Permet de scanner les réseaux Wi-Fi environnants et de capturer les paquets échangés.           |
| `aireplay-ng` | Utilisé pour injecter des paquets, comme des désauthentifications, afin de capturer un handshake.|
| `aircrack-ng` | L’outil principal pour craquer les clés de sécurité WPA/WPA2 à partir de fichiers de capture `.cap`. |

### Étapes de test WPA2 avec Aircrack-ng

**🔧 Prérequis**
- Une carte réseau sans fil compatible mode moniteur et capable d’injection de paquets.
- Un réseau Wi-Fi sur lequel effectué des tests

#### Étape 1 : Mettre l’interface en mode moniteur
```
airmon-ng start wlan0
```
Cela crée une interface du type wlan0mon ou mon0, selon votre version d’Aircrack-ng.

Vérifiez que rien ne bloque le mode moniteur avec :
```
airmon-ng check kill
```
#### Étape 2 : Scanner les réseaux à portée

```
airodump-ng wlan0mon
```
- Notez le **BSSID** (adresse MAC) du point d'accès cible.
- Notez le **channel (CH)** utilisé.
- Notez éventuellement le **nom (ESSID)** du réseau.

#### Étape 3 : Cibler un réseau spécifique

```
airodump-ng --bssid <BSSID> -c <CH> -w capture wlan0mon
```

- Remplacez <BSSID> par l'adresse MAC du point d'accès cible.
- Remplacez <CH> par le canal du réseau.
- `-w capture` : le préfixe du fichier de capture (ex. : `capture.cap` sera généré). Vous êtes libre de choisir un autre nom.

#### Étape 4 : Forcer une reconnexion (capture du handshake)
Dans un second terminal :

```
aireplay-ng --deauth 10 -c <BSSID_client> -a <BSSID_AP> wlan0mon
```
- Cela envoie 10 paquets de désauthentification pour forcer les clients connectés à se reconnecter.
- Dès qu’un client se reconnecte, **un handshake WPA2** est capturé par `airodump-ng`

#### Étape 5 : Vérifier la présence du handshake

Dans les lignes de airodump-ng, un message “WPA handshake: [BSSID]” apparaît en haut à droite si tout a fonctionné.

#### Étape 6 : Craquer le mot de passe avec un dictionnaire

```
aircrack-ng -w /path/to/wordlist.txt -b <BSSID> capture.cap
```
- Remplacez /path/to/wordlist.txt par le chemin d'un fichier de mots de passe (ex. : rockyou.txt).
- `-b` : spécifie le BSSID (adresse MAC) du point d'accès cible.
- `capture.cap` est le fichier contenant le handshake.

Cette attaque dépend entièrement de la qualité du dictionnaire utilisé. Un mot de passe complexe ou inexistant dans la liste rend l’attaque inefficace.

Pour quitter le mode monitor, utiliser la commande: 
```
airmon-ng stop wlan0mon
```

### Étapes de tests avec Wifite

#### 📌 Présentation rapide

**Wifite** est un outil automatisé de test d’intrusion sur les réseaux Wi-Fi. Il simplifie le processus en enchaînant automatiquement les étapes nécessaires pour capturer un handshake WPA/WPA2 ou casser un réseau WEP, en s’appuyant sur des outils comme aircrack-ng, reaver, ou bully.

#### Étape 1: Lancer Wifite

```
sudo wifite --wpa --dict /chemin/vers/wordlist.txt
```
- `--wpa`: 	Filtre uniquement les réseaux WPA/WPA2 (ignore WEP et WPS).
- `--dict`: Spécifie le fichier de dictionnaire à utiliser pour le crack après capture du handshake.

Wifite scanne alors automatiquement tous les réseaux Wi-Fi à portée.

#### Étape 2:  Attendre le scan et choisir une cible
Une fois le scan terminé, Wifite affiche une liste numérotée de réseaux détectés. Appuyer sur les touches [CTRL+C] pour arreter le Scan.
- Appuyez sur la touche Entrée pour lancer une attaque contre tous les réseaux détectés.
- Ou entrez le numéro d’un réseau spécifique pour cibler un seul point d'accès.

####  Étapes automatiques que Wifite effectuera :
1. Active le mode moniteur sur votre carte Wi-Fi.
2. Scanne les réseaux WPA/WPA2 à portée.
3. Vous demande de choisir une cible dans la liste (ou tous).
4. Lance une attaque de désauthentification pour forcer un client à se reconnecter.
5. Capture le handshake WPA2.
6. Lance une attaque par dictionnaire avec le fichier fourni (--dict).
7. Affiche le résultat si la clé est trouvée.

## Et si le mot de passe ne se trouve pas dans les dictionnaires standards ?

Dans de nombreux cas, **l’attaque par dictionnaire** avec des listes comme **rockyou.txt** ou d'autres fichiers publics disponibles sur Kali Linux peut suffire à trouver un mot de passe faible ou courant. Toutefois, lorsque la clé WPA/WPA2 est **plus personnalisée** (basée sur des noms, des dates de naissance, ou des habitudes de l’utilisateur) ces listes génériques deviennent inefficaces.

C’est dans ce cas qu’intervient la **création d’un dictionnaire personnalisé**, une approche basée sur **l’ingénierie sociale**. En exploitant des informations personnelles probables sur la cible (réelles ou simulées en laboratoire), il est possible de générer une wordlist beaucoup plus adaptée. Pour cela, nous allons utiliser un outil spécialisé : **CUpp (Common User Passwords Profiler)**.

### CUpp (Common User Passwords Profiler)

CUpp est un outil open source écrit en Python, utilisé pour générer des dictionnaires personnalisés à partir d’informations spécifiques à une cible (prénom, dates, surnoms, etc.).

Il est particulièrement utile pour les attaques par dictionnaire basées sur l’ingénierie sociale, quand les listes standards ne permettent pas de retrouver un mot de passe.

#### Installation sous Kali Linux
CUpp n’est pas installé par défaut sur Kali Linux. Pour l’installer facilement, utiliser la commande :

```
sudo apt install cupp
```
#### Utilisation de base
Lancer CUpp en mode interactif avec :
```
cupp -i
```
L’outil invite à renseigner diverses informations sur la cible (nom, prénom, dates, surnoms, etc.) pour générer une wordlist adaptée.

#### Avantages
- Génère des listes courtes et ciblées, adaptées à la victime.
- Plus efficace que les dictionnaires génériques quand le mot de passe est lié à la vie personnelle.
- Simplifie la préparation d’une attaque par dictionnaire personnalisée.

## Exercices
1. Utiliser Aircrack-ng avec dictionnaire rockyou.txt
2. Utiliser Aircrack-ng avec un dictionnaire personnalisé avec les informations suivantes

| Donnée               | Valeur fournie     |
| -------------------- | ------------------ |
| First Name           | Jean               |
| Surname              | Dupond             |
| Nickname             | Jeannot            |
| Birthdate            | 15/04/1985         |
| Partners) name       | Justine            |
| Partner's nickname   | Justa              |
| Partner's birthdate  | 18/08/1989         |
| Child's name         | Patricia           |
| Child's nickname     | Roldes             |
| Child's birthdate    | 12/11/2016         |
| Pet's name           | Rex                |
| Company name         | UAC                |
| some other key words | admin, lab         |
| add special chars at the end | y          |
| some random numbers at the end | y        |
| Leet mode?           | n                  |

myfile: jean.txt in home




