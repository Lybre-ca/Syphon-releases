# Aide de Syphon

*[English version](README.md)*

Syphon est une app Mac qui enregistre les vidéos, les images et l’audio d’une page web. Collez un lien, cliquez sur **Analyser**, puis sur **Télécharger** ou **Enregistrer** pour ce que vous voulez.

**[Télécharger Syphon](https://github.com/Lybre-ca/Syphon-releases/releases/latest/download/Syphon.dmg)** · macOS 14 Sonoma ou plus récent · [Toutes les versions](https://github.com/Lybre-ca/Syphon-releases/releases)

## Installation

1. Téléchargez **Syphon.dmg** avec le lien ci-dessus et ouvrez-le. Une fenêtre montre **Syphon** et votre dossier **Applications**.
2. Glissez **Syphon** sur **Applications**. Si vous ouvrez Syphon d’ailleurs (l’image disque ou votre dossier Téléchargements), il propose de s’y déplacer. Cliquez alors sur **Déplacer dans Applications**. C’est là qu’il peut se mettre à jour.
3. Ouvrez Syphon à partir de votre dossier Applications. La première fois, macOS indique qu’il ne peut pas vérifier l’app. Cliquez sur **OK**, puis allez dans **Réglages Système › Confidentialité et sécurité**, faites défiler vers le bas et cliquez sur **Ouvrir quand même** à côté de Syphon. Vous ne le faites qu’une fois.

Syphon se met à jour tout seul. Quand une nouvelle version est disponible, il vous le dit à l’ouverture. Cliquez sur **Installer** et il redémarre avec la nouvelle version. Vous pouvez aussi vérifier en tout temps avec **Syphon › Rechercher les mises à jour…**.

Chaque version de la [page des versions](https://github.com/Lybre-ca/Syphon-releases/releases) a aussi un fichier **Syphon.zip**. C’est celui que Syphon utilise pour ses mises à jour. Pour l’installation, prenez **Syphon.dmg**.

## Ce que Syphon peut obtenir

- **Fichiers et flux.** Les vidéos, images et sons que la page charge directement, y compris la vidéo en continu, en pleine qualité.
- **Des sites comme YouTube et Vimeo.** Syphon utilise un outil appelé yt-dlp, qui sait obtenir les vidéos de [nombreux sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).
- **Pitch, Instagram et Pinterest.** Toutes les vidéos d’une présentation Pitch, et des publications Instagram et des tableaux Pinterest entiers.
- **Les lecteurs qu’on ne peut pas télécharger.** Syphon lit la vidéo dans sa propre fenêtre et l’enregistre. L’enregistrement dure aussi longtemps que la vidéo, et vous pouvez continuer à travailler pendant ce temps.
- **Google Slides, Docs et Sheets.** Les images et vidéos d’origine qu’ils contiennent, pour les fichiers que vous pouvez ouvrir.
- **Les fichiers Figma.** Les images d’origine utilisées dans le fichier.

Les fichiers vont dans **Films › Syphon**, dans un dossier par site. Changez-le dans **Syphon › Réglages › Général**.

## Ce que Syphon ne peut pas obtenir

- **La vidéo protégée** (Netflix, Disney+, la plupart des services payants). Syphon les affiche comme **Protégée** et ne les enregistre pas.
- **Les pages que vous ne pouvez pas ouvrir vous-même.** Si une page demande de vous connecter, connectez-vous d’abord dans la fenêtre de page de Syphon (le volet de droite), puis cliquez de nouveau sur **Analyser**.
- **Les diffusions en direct** qui ne finissent jamais. L’enregistrement s’arrête à la fin de la vidéo.

N’enregistrez que ce que vous avez le droit d’utiliser.

## Problèmes courants

**L’enregistrement ne démarre pas, ou demande l’Enregistrement de l’écran.**
Syphon a besoin de l’autorisation d’enregistrer sa propre fenêtre de lecture. Allez dans **Réglages Système › Confidentialité et sécurité › Enregistrement de l’écran et de l’audio du système** et activez **Syphon**. Si macOS le demande, choisissez **Quitter et rouvrir**. Si c’est déjà activé et que l’enregistrement échoue quand même, utilisez **Réglages › Dépannage › Réinitialiser l’autorisation…**, puis autorisez-le de nouveau.

**« Impossible d’obtenir les outils de téléchargement »**
La première fois qu’il en a besoin, Syphon télécharge deux outils, yt-dlp et ffmpeg. Il faut une connexion Internet. Cliquez sur **Réessayer** dans la bannière, ou réessayez plus tard. En attendant, Syphon peut quand même enregistrer les fichiers directs et faire des enregistrements.

**Un site qui fonctionnait ne fonctionne plus.**
Les sites changent souvent. Allez dans **Syphon › Réglages › Dépannage** et cliquez sur **Mettre à jour les outils**, puis réessayez. Syphon le fait aussi tout seul une fois par jour.

**Une page n’affiche rien, ou le mauvais compte.**
Regardez la page dans la fenêtre de page de Syphon. Si elle demande de vous connecter ou d’accepter les témoins, faites-le, puis cliquez de nouveau sur **Analyser**. Pour vous déconnecter de tout, utilisez **Réglages › Dépannage › Effacer les données des sites…**.

**Syphon s’est fermé de façon inattendue.**
À la prochaine ouverture, Syphon propose d’envoyer le rapport de plantage. Envoyez-le : c’est ce qui permet de corriger les plantages.

## Signaler un problème

- Quand un téléchargement échoue, cliquez sur **Signaler** à côté de l’erreur.
- Pour tout le reste, utilisez **Aide › Signaler un problème…**.

Dans les deux cas, Syphon ouvre un courriel déjà rempli : ce qui a échoué, les versions de Syphon et de macOS, et un journal récent. Vous voyez tout avant l’envoi et pouvez retirer ce que vous ne voulez pas partager. Si vous n’utilisez pas l’app Mail, Syphon copie le rapport pour que vous puissiez le coller dans n’importe quel courriel.
