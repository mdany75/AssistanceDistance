# AssistanceDistance

Site d'assistance à distance : l'usager télécharge le client portable RustDesk (Windows), l'ouvre
et donne son ID et son mot de passe au technicien (par téléphone), qui se connecte ensuite.
Le serveur RustDesk est auto-hébergé (`assistance.groupecouture.ca`). Voir le dépôt privé `Rustdesk`.

Site statique (aucun serveur), hébergé sur GitHub Pages :
https://911.groupecouture.ca/ (redirigé depuis https://mdany75.github.io/AssistanceDistance/)

## Utilisation

1. Donner l'adresse du site à l'usager (ordinateur Windows seulement).
2. L'usager télécharge et ouvre le fichier (sans installation), puis lit son ID et son mot de passe.
3. Le technicien saisit l'ID dans RustDesk et le mot de passe ; l'usager clique « Accepter » si demandé.

## Configuration (`config.js`)

| Clé | Rôle |
|-----|------|
| `titre` | Titre affiché en haut |
| `rustdeskUrl` | Exe portable hébergé dans le dépôt (`rustdesk.exe`) |
| `rustdeskNom` | Nom du fichier téléchargé : contient le serveur et la clé publique |

## Mise à jour de RustDesk

Remplacer `rustdesk.exe` par le nouvel exe portable Windows x86_64 officiel
(https://github.com/rustdesk/rustdesk/releases/latest), puis mettre à jour la version et le hash SHA-256
ci-dessous.

- Version : 1.5.5
- SHA-256 : 24102101febd3cecd44a31b015c36221bb21bd5369a580435252b43353888cd9
