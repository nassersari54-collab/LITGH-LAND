# LightLand RP — Serveur équivalent (clé en main)

Tu **n'as pas besoin d'installer** Node ou de lancer quoi que ce soit sur ton PC.
Tu vas juste **uploader ce projet sur GitHub**, puis Render va l'héberger.

## Ce que ça fait
- Panel : Accueil / Inventaire / Téléphone / Actions / Métier
- Téléphone : Messages + Contacts + apps placeholders
- Connexion via URL : `?panel_token=...&phone_token=...`
- Backend API inclus (Express) + stockage dans un fichier JSON sur disque.

## Déploiement (sans dev)
1) Crée un compte GitHub
2) Crée un nouveau repository (vide)
3) Clique **Add file → Upload files**
4) Glisse **tous les fichiers** de ce dossier (dont `render.yaml`)
5) Commit

6) Crée un compte Render (login GitHub conseillé)
7) Dashboard Render → bouton **New** → **Blueprint**
8) Sélectionne ton repo → **Deploy Blueprint**

Render utilise `render.yaml` (Blueprint) pour créer le service. (Docs Render)

## Activer ton serveur (setup user + tokens)
Une fois le site en ligne :

Va sur l'URL :
`https://TON-SITE.onrender.com`

Puis fais un setup en ouvrant un outil en ligne pour faire une requête POST (ou demande à un admin).
Exemple body JSON :
{
  "display": "Vista Kyle",
  "panelToken": "TON_PANEL_TOKEN",
  "phoneToken": "TON_PHONE_TOKEN"
}

Endpoint:
POST `https://TON-SITE.onrender.com/api/setup`

Après, utilise:
- Panel: `https://TON-SITE.onrender.com/#inventaire?panel_token=TON_PANEL_TOKEN`
- Téléphone: `https://TON-SITE.onrender.com/#telephone?phone_token=TON_PHONE_TOKEN`

Note: le stockage est sur disque `/var/data` (Render persistent disk).
