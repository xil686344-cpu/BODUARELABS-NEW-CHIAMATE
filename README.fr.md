[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Chiamate

![Chiamate : numéros dedans, rappels effectués](docs/screenshot-chiamate-fr.png)

![Démo Chiamate : ajoutez, en retard d'abord, appelez, exportez — pas à pas](docs/demo-chiamate-fr.gif)

Web app, votre **agenda d’appels local** : qui appeler, quand et pourquoi — d’abord les en retard et les imminents, appel en un geste, notes dictées en direct, résultat noté, ICS vers le calendrier et CSV pour l’archive. Toutes les données restent sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 📞 Appels : nom, numéro, date, heure, motif — en retard signalés, terminés archivés
- 📲 Appel en un geste (`tel:`), notes dictées en direct (Web Speech), résultat noté
- 📅 Export ICS vers tout calendrier, archive CSV, recherche plein texte
- 🌐 5 langues d’interface, zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Chiamate.git
cd BoduareLabs-NEW-Chiamate
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. + Nouvelle : nom, numéro, date, heure, motif — sauvegardez.
3. Ouvrez le Détail : Appeler, dictez les notes, notez le résultat.

## Confidentialité

Tout reste sur votre appareil (localStorage). La documentation interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
