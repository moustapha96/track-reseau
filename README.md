# HCT NetMap

Outil d'analyse et de surveillance réseau pour Windows, par **Hussein Consulting (HCT)** — Dakar, Sénégal.

## Télécharger

👉 **[Dernière version : page des Releases](https://github.com/moustapha96/track-reseau/releases/latest)**

Téléchargez le fichier `HCT-NetMap-Setup-x.y.z.exe` de la version la plus récente, puis lancez-le.

## Ce que fait HCT NetMap

- **Test de débit** : un seul bouton, mesure le débit réel descendant/montant à travers le point d'accès (ou la liaison filaire) utilisé, avec la latence au repos et sous charge.
- **Tableau de bord** : débit de la liaison, latence, pertes de paquets, sites les plus gourmands en bande passante.
- **Analyse réseau** : inventaire des machines du réseau, détection des **conflits d'adresse IP** et du **clonage d'adresse MAC**, système estimé, ports ouverts, export CSV / JSON, scan de tous les sous-réseaux de la machine.
- **Bande passante par terminal** : qui occupe la connexion, avec quoi et vers où, en temps réel, avec détection des gros consommateurs.
- **Historique & alertes** : surveillance en continu (même page fermée) — nouvel appareil, appareil hors ligne, conflit d'IP/MAC, gros consommateur de bande passante — avec notification de bureau et webhook (Slack/Discord/Teams).
- **Contrôle des connexions** : voyez les appareils connectés, déconnectés et bloqués de votre routeur ou de votre Wi-Fi (MikroTik, OpenWrt / Linux, UniFi, Livebox Orange) et déconnectez, bloquez ou débloquez-les depuis l'équipement lui-même, avec journal des actions.
- **Accès distant** : console SSH (mot de passe ou clé privée, jusqu'à 5 sessions en onglets) et lancement du Bureau à distance Windows (RDP), avec vérification des empreintes SSH, journal des accès et verrou facultatif par mot de passe.
- **Wi-Fi et réseau** : qualité de la liaison, réseaux voisins, cartographie, terminaux autour du point d'accès, traceroute.
- **Capture et analyse de paquets**, avec exports CSV, `.pcap` et JSON.
- Thème **clair ou sombre**.

## Installation

**Prérequis :** Windows 10 ou 11, 64 bits, et un compte avec les droits administrateur.

1. Téléchargez l'installeur depuis la [page des Releases](https://github.com/moustapha96/track-reseau/releases/latest).
2. Lancez-le et acceptez la demande d'autorisation de Windows (droits administrateur).
3. Lisez et acceptez la notice légale, puis laissez-vous guider (français ou anglais).
4. L'installeur propose **Npcap**, un composant officiel (nmap.com) pour une capture complète du réseau (Ethernet, ARP, IPv6). Il est facultatif : sans lui, l'inventaire fonctionne en mode limité, et la détection des conflits d'adresse IP n'est pas disponible.
5. Lancez **HCT NetMap** depuis le menu Démarrer. Pour la capture de paquets et le scan actif, l'application demande les droits administrateur.

> **Avertissement Windows SmartScreen** : l'installeur n'est pas signé numériquement. Windows peut afficher « Windows a protégé votre ordinateur ». Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**, après avoir vérifié l'empreinte du fichier (voir ci-dessous).

## Vérifier le fichier téléchargé

Chaque release contient un fichier `SHA256SUMS.txt`. Dans PowerShell, depuis le dossier de téléchargement :

```powershell
Get-FileHash .\HCT-NetMap-Setup-x.y.z.exe -Algorithm SHA256
```

Le résultat doit être identique à celui de `SHA256SUMS.txt`.

## Utilisation responsable

HCT NetMap capture et analyse du trafic réseau. Il est **strictement réservé** aux réseaux et machines dont vous êtes propriétaire, ou pour lesquels vous disposez d'une autorisation écrite de leur responsable. Analyser un réseau tiers sans autorisation peut constituer une infraction pénale ; l'utilisateur est seul responsable de l'usage qu'il fait du logiciel.

Vos données restent sur votre poste : l'interface n'écoute que sur `127.0.0.1`. Le seul accès externe par défaut est la résolution de votre adresse IP publique.

## Historique des versions

Le détail de chaque version est dans la [page des Releases](https://github.com/moustapha96/track-reseau/releases).

## Contact

**Hussein Consulting (HCT)** — Conseil et ingénierie digitale · Dakar, Sénégal
[hussein-consulting.com](https://hussein-consulting.com) · contact@hussein-consulting.com · +221 78 453 75 47
