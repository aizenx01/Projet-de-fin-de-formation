# 🛡️ Stage de Fin de Formation — Architecture Zero Trust & Infrastructures Réseau

Ce dépôt regroupe le **rapport de stage de fin de formation** ainsi que la **démonstration vidéo** réalisés dans le cadre d'un parcours d'alternance à l'**OFPPT** (filière *Technicien Spécialisé Réseaux & Systèmes Informatiques*, promotion 2025–2026), au sein du **CHU Hassan II de Fès** et d'**ALTEN Maroc (Fès)**.

---

## 📂 Contenu du dépôt

| Fichier | Description |
| :--- | :--- |
| **`rapport.docx`** | Rapport complet de fin de formation détaillant les organismes d'accueil, les deux projets préliminaires menés au CHU Hassan II de Fès et l'étude approfondie du projet principal Zero Trust chez ALTEN Maroc (architecture, configuration, difficultés, tests et remédiations). |
| **`video_1.mp4`** | Démonstration pratique (~11 min 40) du laboratoire Zero Trust sous GNS3 et VMware : topologie, services réseau, parcours utilisateur et simulation d'attaque depuis Kali Linux. |

---

## 🎯 Aperçu des projets

### Projet principal — Architecture Réseau Zero Trust *(ALTEN Maroc — Fès)*
Conception, déploiement et validation d'une infrastructure d'entreprise segmentée appliquant le modèle **Zero Trust** (*Never Trust, Always Verify*) dans un environnement simulé (**GNS3 + VMware Workstation**) :
- **Segmentation & filtrage strict** avec **pfSense** en tant que pare-feu central isolant 5 zones réseau (*WAN, Administration, Employés, Services/RADIUS et DMZ*) selon une politique de refus par défaut.
- **Authentification centralisée** s'appuyant sur **FreeRADIUS** et **Active Directory** (`pfelab.local` sous Windows Server) avec portail captif.
- **Zone DMZ** hébergeant un portail web interne (Apache2 / PHP / LDAP) pour les employés.
- **Validation offensive depuis Kali Linux (côté WAN)** démontrant qu'une architecture Zero Trust ne compense pas les mauvaises configurations applicatives et internes (upload PHP non filtré, identifiants LDAP en clair, compte de service sur-privilégié), suivie des correctifs recommandés.

### Projets préliminaires *(CHU Hassan II de Fès)*
- **Téléphonie IP (VoIP) — Décembre 2025** : déploiement d'un serveur **VitalPBX** (Debian / Asterisk), configuration d'extensions SIP et validation d'appels internes avec **Linphone**.
- **VPN Site-à-Site Cloud — Février 2026** : mise en place d'un tunnel **IPsec/IKEv2** (*VNet-to-VNet*) multi-régions sur **Microsoft Azure** entre des machines virtuelles Linux et Windows.

---

## 🎥 Déroulé de la démonstration vidéo (`video_1.mp4`)

1. **Topologie & Active Directory** : présentation du réseau segmenté sous GNS3 et du contrôleur de domaine `pfelab.local`.
2. **Pare-feu & Authentification** : configuration de pfSense (serveur RADIUS, règles inter-zones, test d'authentification) et vérification des services **FreeRADIUS** et **Apache2**.
3. **Accès Employé** : connexion depuis un poste Windows Client via le portail captif pfSense, puis utilisation du portail web (tableau de bord, gestion de tickets, dépôt de fichiers).
4. **Simulation d'attaque (Kali Linux)** : reconnaissance Nmap depuis le WAN, upload d'un webshell PHP, obtention d'un reverse shell (`www-data`) et récupération d'identifiants LDAP en clair dans la configuration du serveur web.

---

## 🛠️ Technologies utilisées

- **Sécurité & Réseau** : pfSense CE, FreeRADIUS, Zero Trust, IPsec / IKEv2, Kali Linux (Nmap, Netcat, curl)
- **Systèmes & Services** : Windows Server (Active Directory, DNS), Ubuntu Server, Apache2, PHP, LDAP
- **Téléphonie & Cloud** : VitalPBX (Asterisk / SIP), Linphone, Microsoft Azure
- **Virtualisation & Simulation** : GNS3, VMware Workstation

---

## 👤 Auteur & Encadrement

- **Réalisé par** : Ali Amourak
- **Établissement** : OFPPT — *Technicien Spécialisé Réseaux & Systèmes Informatiques* (2025–2026)
- **Organismes d'accueil** : ALTEN Maroc (Fès) & CHU Hassan II de Fès
- **Encadrants entreprise** : Youssef El Ouadi & Aziz Abdelghani
- **Encadrants OFPPT** : Hakima Ech-chad & Fatima Chafan
