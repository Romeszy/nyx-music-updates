# Nyx Music — Relais Windows

**Écoutez de la musique ensemble sur Discord, gratuitement.**

Nyx Music est un bot musical avec une activité intégrée à Discord : une file d’attente collaborative, des Jam entre amis, des playlists, des favoris et un mode 24/7.

Ce dépôt est le **canal officiel de distribution et de mise à jour du relais Windows de Nyx Music**. Il permet de télécharger l’application en toute simplicité, sans avoir à compiler le projet ou à configurer soi-même un bot Discord.

[**⬇ Télécharger le relais Windows**](https://github.com/Romeszy/nyx-music-updates/releases/latest) · [Site officiel](https://nyx-music-bot.com) · [Discord officiel](https://discord.gg/survpdCYx4)

## À quoi sert le relais ?

Le relais est une petite application qui fonctionne en arrière-plan sur votre PC Windows. Lorsqu’un morceau demandé ne peut pas être lu directement depuis le catalogue disponible sur le serveur, il peut aider Nyx à préparer l’audio et à le transmettre au bot Discord. Le bot diffuse ensuite la musique dans le salon vocal.

Le relais ne remplace ni le bot ni l’activité Discord : il leur apporte une capacité de lecture supplémentaire.

- Vous pouvez continuer à utiliser votre ordinateur pendant son fonctionnement.
- Il n’est pas destiné à capturer votre micro, le son de votre ordinateur ou vos fichiers personnels.
- Il utilise votre connexion Internet et certaines ressources de votre PC lorsqu’il traite une demande.
- Vos propres écoutes sont prioritaires. Si le partage est activé et que votre relais est disponible, il peut aussi aider d’autres auditeurs.
- Le partage est activé par défaut depuis la version 0.12.24. Vous pouvez le désactiver dans l’application Windows ou dans **Relais et votes** dans l’activité Discord. Votre choix est associé à votre compte Discord.

**Pourquoi existe-t-il ?** Toutes les musiques ne sont pas disponibles directement sur le serveur de Nyx. Le relais permet d’améliorer la disponibilité de la lecture et de partager les ressources de manière collaborative, sans imposer un abonnement aux auditeurs.

La disponibilité d’un titre dépend de la source audio, des conditions d’accès et des relais disponibles. Nyx ne garantit pas la lecture de tous les morceaux de tous les catalogues.

### Et sur téléphone ?

Aucune installation du relais n’est nécessaire sur Android ou iPhone. Vous pouvez rejoindre un salon vocal et utiliser l’activité Nyx Music directement dans Discord. Les titres disponibles sur le serveur, ou pris en charge par un relais disponible, peuvent être lus selon la session.

## Installation sur Windows

1. Ouvrez la [page de téléchargement officielle](https://github.com/Romeszy/nyx-music-updates/releases/latest).
2. Dans **Assets**, téléchargez le fichier `Nyx-Music-v…-Setup.exe`. Un seul installateur est proposé pour tous les utilisateurs. Les archives de code source ne sont pas nécessaires.
3. Lancez l’installateur et suivez les étapes affichées.
4. Ouvrez Nyx Music, puis sélectionnez **Connecter Discord**.
5. Connectez le **même compte Discord** que celui que vous utilisez dans votre salon vocal.
6. Rejoignez un salon vocal contenant Nyx Music, ouvrez son activité Discord et choisissez une musique.

Vous pouvez masquer la fenêtre Nyx : le relais reste actif en arrière-plan tant que le PC est allumé, connecté à Internet et que l’application fonctionne. Retrouvez-le dans la zone de notification de Windows, près de l’horloge.

> L’installation se fait uniquement depuis ce dépôt officiel ou via le site Nyx Music. Windows peut afficher un avertissement concernant l’éditeur de l’installateur. Les mises à jour intégrées sont vérifiées par Nyx à l’aide d’une signature cryptographique. Ne désactivez pas votre antivirus ni les protections de Windows pour installer une application.

## Mises à jour

Nyx vérifie automatiquement la disponibilité de nouvelles versions. Les options de démarrage avec Windows et d’installation automatique des mises à jour sont disponibles dans les paramètres.

Si une mise à jour ne s’installe pas, quittez complètement Nyx depuis la zone de notification, puis relancez l’application ou téléchargez le dernier installateur officiel. Vous n’avez pas besoin de supprimer votre compte Discord ni vos playlists.

## Dépannage rapide

| Problème | Solution |
| --- | --- |
| Nyx ne se lance pas | Vérifiez que Windows est à jour et que Microsoft Edge WebView2 Runtime est présent. Relancez le PC si nécessaire, puis réinstallez la dernière version officielle. |
| Le relais apparaît déconnecté | Vérifiez Internet, ouvrez Nyx près de l’horloge Windows et assurez-vous que l’application est toujours active. Utilisez **Connecter Discord** si la session a expiré. |
| Le mauvais compte Discord est connecté | Depuis le menu Nyx près de l’horloge, ouvrez **Guide et compte Discord…** et reconnectez le compte utilisé dans le vocal. |
| Aucun relais disponible | Le morceau peut nécessiter un relais. Si vous êtes sur PC, ouvrez le relais Windows et connectez-le. Sur téléphone, attendez un relais disponible ou essayez un autre titre. |
| En attente d’un relais | Un relais est accessible mais peut être occupé par une autre demande. Patientez le temps qu’il soit disponible. |
| Le bot ne rejoint pas le vocal ou ne joue aucun son | Vérifiez que Nyx est autorisé à se connecter et à parler dans le salon, puis vérifiez votre volume Discord. En cas de restriction, contactez un administrateur du serveur. |
| Un morceau est introuvable ou ne se lance pas | Vérifiez le lien, essayez une recherche par titre et artiste ou un autre morceau. Certains contenus ne sont pas disponibles ; ne relancez pas indéfiniment la même demande. |
| Une mise à jour reste bloquée | Quittez Nyx depuis la zone de notification, vérifiez votre connexion, puis relancez l’application ou utilisez le [dernier installateur](https://github.com/Romeszy/nyx-music-updates/releases/latest). |

## Support et contact

Un problème, une suggestion ou un bug ?

- **Développeur :** RoMeSzY — Discord : `_romeszy_`
- **Serveur Discord officiel :** [Rejoindre la communauté Nyx Music](https://discord.gg/survpdCYx4)
- **Site officiel :** [nyx-music-bot.com](https://nyx-music-bot.com)

Pour faciliter le diagnostic, indiquez votre version de Nyx, votre version de Windows, le message d’erreur exact et les étapes permettant de reproduire le problème. Une capture d’écran peut être utile, mais masquez vos informations personnelles et ne transmettez jamais votre mot de passe, token Discord ou code de connexion.

---

Ce dépôt contient les versions publiques du relais et leurs notes de mise à jour. Le code source de l’application et les identifiants privés ne sont pas distribués ici.

**Nyx Music • Chacun ajoute. Tout le monde écoute.**
