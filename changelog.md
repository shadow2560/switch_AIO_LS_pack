<h1>Changelog du pack switch_AIO_LS_pack</h1>
&nbsp;
<h2>version 5.28.3B</h2>
&nbsp;
<ul>
<li>Mise à jour de LockSmith-RCM.</li>
</ul>
&nbsp;
<h2>version 5.28.2B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sphaira.</li>
</ul>
&nbsp;
<h2>version 5.28.1B</h2>
&nbsp;
<ul>

<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.20.00 apportant les changements suivants:
<ul>
<li>L'affichage des informations de la console utilise la même méthode d'affichage que l'affichage de l'aide.</li>
<li>Le menu principal a un affichage dynamique qui lui permet d'avoir un défilement si le menu ne  peut pas être intégralement affiché dans sa fenêtre.</li>
<li>Ajout de marqueurs de défilement dans les fenêtres pouvant utiliser ce type de navigation.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.28.0</h2>
&nbsp;
<ul>
<li>Ajout du payload HWTest-RCM.</li>
<li>Remplacement des payloads HWFly_toolbox et Picofly-toolbox par le payload Modchip_toolbox. Les firmwares HWFly et Picofly ont également été ajoutés pour pouvoir être flashés directement via ce nouveau payload.</li>
<li>Dernier firmware compatible mis à jour en version 23.6.0.</li>
<li>Correction du chemin de LockSmith-RCM qui était mis au mauvais endroit (dossier "LockSmith" à supprimer manuellement de la SD).</li>
<li>Correction de bugs dans le script TegraExplorer.</li>
<li>Mise à jour d'Atmosphere, de Hekate, de LockSmith-RCM, de Ultrahand-nx-ovloader, de Ultrahand-overlay et de Sphaira vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.19.00 apportant les changements suivants:
<ul>
<li>Mise à jour de la Libnx embarquée.</li>
<li>La libnx embarquée modifie également certains éléments liés à l'affichage vi pour pouvoir afficher des fenêtres en superposition du homebrew, ces fenêtres sont faites pour afficher uniquement du texte et sont totalement compatibles avec le lecteur d'écran.</li>
<li>Mise à jour du Espeak-ng embarqué.</li>
<li>Les données du dossier "romfs/espeak-ng-data" ont été réduite au maximum en embarquant uniquement les données nécessaires au homebrew pour réduire la taille final de celui-ci.</li>
<li>Correction d'un crash qui survenait pendant l'installation d'un firmware avec le lecteur d'écran activé.</li>
<li>Ajout d'un lanceur de payloads présents dans "bootloader/payloads" pour les consoles Erista.</li>
<li>Le calcul du sha256 du pack et du homebrew lors de la mise à jour est nettement plus rapide qu'avant et ces fonctions de calcul de sha256 ont été globalement retravaillées.</li>
<li>Changement de la façon d'afficher les changelogs, n'est plus dépendant du navigateur web mais doit respecter certaines règles html simples (titres h1 à h6 affichés, "p", "ul" et "li" affichent leur texte également (listes imbriqués possibles), "br" et "br/" affichent une ligne vide, tout autre éléments n'est pas affiché et quelques caractères spéciaux html peuvent être affichés s'ils sont affichés avec leur code). Un fichier html mal formé pourrait faire planter le parser qui est volontairement très minimaliste.</li>
<li>Les changelogs peuvent être liés à la langue du homebrew, pour cela l'adresse de téléchargement doit être la même que celle de base avec le sufixe "_CodeLangue" entre la fin du nom du fichier et le point de l'extension (par exemple "changelog.html" à la fin de l'url peut avoir la variante "changelog_fr.html" et le fichier sera récupéré si le homebrew est en français et s'il n'existe pas alors l'adresse de base sera tentée).</li>
<li>Le nouvel affichage des changelogs est totalement compatible avec le lecteur d'écran et ses fonctions.</li>
<li>Correction d'un bug lors du téléchargement d'un fichier en mémoire qui pouvait indiquer une réussite alors qu'une erreur s'était produite.</li>
<li>L'affichage de l'aide repose maintenant sur le même type de fenêtre qui affiche le changelog, ceci ne change pas grand chose pour l'utilisateur pour l'instant mais l'aide pourra profiter de la lecture dynamique possible avec ce type de fenêtre si elle devient plus grande que la taille de l'écran un jour.</li>
<li>Ajout de la possibilité de télécharger et d'installer un firmware choisi, durant l'installation du pack ou du firmware (hors auto-config qui choisira toujours le firmware du pack), merci au projet nX_Firmware de tHZoria. Dans ce cadre un nouveau paramètre permettant d'indiquer l'url d'un fichier ini contenant les liens et sha256 des différents firmwares a été ajouté.</li>
<li>Correction de bugs et de détection d'erreurs dans les fonctions de téléchargement.</li>
<li>Le journal de debug n'est plus supprimé à chaque démarrage du homebrew pour pouvoir conserver plusieurs sessions dans les logs (4 MB max pour le fichier, au-delà il est réinitialisé au prochain démarrage du homebrew).</li>
<li>Ajout d'un historique de console de 2000 lignes à la console des logs qui peut maintenant servir à la revue virtuelle du lecteur d'écran, pratique pour consulter le log d'installation du pack au complet par exemple.</li>
<li>Nouveaux raccourcis ajoutés à la revue virtuelle du lecteur d'écran.</li>
<li>Le lecteur d'écran possède maintenant un raccourci pour annoncer la date et l'heure et un autre pour annoncer l'adresse IP locale si elle est définie.</li>
<li>La revue virtuelle du lecteur d'écran ne se ferme plus d'elle-même lors de la lecture d'une console vide.</li>
<li>Vocalisation de certains éléments modifiés pour être plus instructifs sans être interrompus par d'autres messages.</li>
<li>Le menu d'aide pour le lecteur d'écran utilise maintenant plusieurs variables comme le menu d'aide général pour éviter des lignes trop longues dans les fichiers ini de traduction.</li>
<li>Les paramètres pour activer/désactiver certaines options de debug dans le code ont été centralisées.</li>
<li>Diverses améliorations du code et des annonces du lecteur d'écran.</li>
<li>Ajout de possibilités de debug pour simplifier de possibles futurs recherches.</li>
<li>D'autres améliorations et corrections de bugs que j'ai probablement oublié de noter.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.27.9B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.19.00 apportant les changements suivants:
<ul>
<li>Ajout d'un lanceur de payloads présents dans "bootloader/payloads" pour les consoles Erista.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.27.8B</h2>
&nbsp;
<ul>
<li>Mise à jour de LockSmith-RCM.</li>
<li>Mise à jour de Sphaira.</li>
</ul>
&nbsp;
<h2>version 5.27.7B</h2>
&nbsp;
<ul>
<li>Ajout du payload HWTest-RCM.</li>
<li>Remplacement des payloads HWFly_toolbox et Picofly-toolbox par le payload Modchip_toolbox. Les firmwares HWFly et Picofly ont également été ajoutés pour pouvoir être flashés directement via ce nouveau payload.</li>
<li>Dernier firmware compatible mis à jour en version 23.6.0.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Mise à jour de Hekate.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.18.00 apportant les changements suivants:
<ul>
<li>Quelques améliorations du code et des annonces du lecteur d'écran.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.27.6B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.17.00 apportant les changements suivants:
<ul>
<li>Ajout de la possibilité de télécharger et d'installer un firmware choisi, durant l'installation du pack ou du firmware (hors auto-config qui choisira toujours le firmware du pack), merci au projet nX_Firmware de tHZoria. Dans ce cadre un nouveau paramètre permettant d'indiquer l'url d'un fichier ini contenant les liens et sha256 des différents firmwares a été ajouté.</li>
<li>Correction de bugs et de détection d'erreurs dans les fonctions de téléchargement.</li>
<li>Améliorations diverses du lecteur d'écran dans différents contextes.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.27.5B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.16.00 apportant les changements suivants:
<ul>
<li>Mise à jour de la Libnx embarquée.</li>
<li>La libnx embarquée modifie également certains éléments liés à l'affichage vi pour pouvoir afficher des fenêtres en superposition du homebrew, ces fenêtres sont faites pour afficher uniquement du texte et sont totalement compatibles avec le lecteur d'écran.</li>
<li>Changement de la façon d'afficher les changelogs, n'est plus dépendant du navigateur web mais doit respecter certaines règles html simples (titres h1 à h6 affichés, "p", "ul" et "li" affichent leur texte également (listes imbriqués possibles), "br" et "br/" affichent une ligne vide, tout autre éléments n'est pas affiché et quelques caractères spéciaux html peuvent être affichés s'ils sont affichés avec leur code). Un fichier html mal formé pourrait faire planter le parser qui est volontairement très minimaliste.</li>
<li>Les changelogs peuvent être liés à la langue du homebrew, pour cela l'adresse de téléchargement doit être la même que celle de base avec le sufixe "_CodeLangue" entre la fin du nom du fichier et le point de l'extension (par exemple "changelog.html" à la fin de l'url peut avoir la variante "changelog_fr.html" et le fichier sera récupéré si le homebrew est en français et s'il n'existe pas alors l'adresse de base sera tentée).</li>
<li>Le lecteur d'écran possède maintenant un raccourci pour annoncer la date et l'heure et un autre pour annoncer l'adresse IP locale si elle est définie.</li>
<li>Le nouvel affichage des changelogs est totalement compatible avec le lecteur d'écran et ses fonctions.</li>
<li>Correction d'un bug lors du téléchargement d'un fichier en mémoire qui pouvait indiquer une réussite alors qu'une erreur s'était produite.</li>
<li>L'affichage de l'aide repose maintenant sur le même type de fenêtre qui affiche le changelog, ceci ne change pas grand chose pour l'utilisateur pour l'instant mais l'aide pourra profiter de la lecture dynamique possible avec ce type de fenêtre si elle devient plus grande que la taille de l'écran un jour.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.27.4B</h2>
&nbsp;
<ul>
<li>Correction du chemin de LockSmith-RCM qui était mis au mauvais endroit (dossier "LockSmith" à supprimer manuellement de la SD).</li>
<li>Mise à jour de LockSmith-RCM.</li>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour de Ultrahand-nx-ovloader et de Ultrahand-overlay.</li>
<li>Correction de bugs dans le script TegraExplorer.</li>
</ul>
&nbsp;
<h2>version 5.27.3B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.15.00 apportant les changements suivants:
<ul>
<li>Mise à jour de la Libnx embarquée.</li>
<li>Mise à jour du Espeak-ng embarqué.</li>
<li>Le calcul du sha256 du pack et du homebrew lors de la mise à jour est nettement plus rapide qu'avant.</li>
<li>Correction de certaines traductions.</li>
<li>Le journal de debug n'est plus supprimé à chaque démarrage du homebrew pour pouvoir conserver plusieurs sessions dans les logs (4 MB max pour le fichier, au-delà il est réinitialisé au prochain démarrage du homebrew).</li>
<li>Les données du dossier "romfs/espeak-ng-data" ont été réduite au maximum en embarquant uniquement les données nécessaires au homebrew pour réduire la taille final de celui-ci.</li>
<li>Ajout d'un historique de console de 2000 lignes à la console des logs qui peut maintenant servir à la revue virtuelle du lecteur d'écran, pratique pour consulter le log d'installation du pack au complet par exemple.</li>
<li>Nouveaux raccourcis ajoutés à la revue virtuelle du lecteur d'écran.</li>
<li>La revue virtuelle du lecteur d'écran ne se ferme plus d'elle-même lors de la lecture d'une console vide.</li>
<li>Vocalisation de certains éléments modifiés pour être plus instructifs sans être interrompus par d'autres messages.</li>
<li>Le menu d'aide pour le lecteur d'écran utilise maintenant plusieurs variables comme le menu d'aide général pour éviter des lignes trop longues dans les fichiers ini de traduction.</li>
<li>Les paramètres pour activer/désactiver certaines options de debug dans le code ont été centralisées.</li>
<li>corrections d'autres bugs mineurs.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.27.2B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.14.00 apportant les changements suivants:
<ul>
<li>Correction d'un crash qui survenait pendant l'installation d'un firmware avec le lecteur d'écran activé.</li>
<li>Ajout de possibilités de debug pour simplifier de possibles futurs recherches.</li>
<li>corrections d'autres bugs mineurs.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.27.1</h2>
&nbsp;
<ul>
<li>Mise à jour de LockSmith-RCM, c'est une mise à jour critique à faire absolument si vous êtes en version 5.27.0.</li>
</ul>
&nbsp;
<h2>version 5.27.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 23.5.0.</li>
<li>Ajout de Checkpoint.</li>
<li>Mise à jour d'Atmosphere, de Hekate, de LockSmith-RCM, de Sys-patch, de Ultrahand-nx-ovloader, de Ultrahand-overlay, de Sphaira, de Cyberfoil, de DBI, de NXDumpTool et de NXThemeInstaller dans la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.13.01 apportant les changements suivants:
<ul>
<li>Correction d'un bug de lancement avec Sphaira qui déclenchait la procédure de protection du homebrew contre un lancement depuis un mauvais endroit.</li>
<li>Ajout d'un lecteur d'écran.</li>
<li>corrections d'autres bugs mineurs.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.26.8B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 23.5.0.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Mise à jour de Hekate.</li>
</ul>
&nbsp;
<h2>version 5.26.7B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.13.01 apportant les changements suivants:
<ul>
<li>Correction d'un bug de lancement avec Sphaira qui déclenchait la procédure de protection du homebrew contre un lancement depuis un mauvais endroit.</li>
<li>Ajout d'un lecteur d'écran.</li>
<li>corrections d'autres bugs mineurs.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.26.6B</h2>
&nbsp;
<ul>
<li>Mise à jour de LockSmith-RCM.</li>
</ul>
&nbsp;
<h2>version 5.26.5B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 23.0.1.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Mise à jour de Hekate.</li>
<li>Mise à jour de LockSmith-RCM.</li>
<li>Mise à jour de Sys-patch.</li>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour de CyberFoil.</li>
<li>Mise à jour de Ultrahand-Overlay et de Ultrahand-nx-ovloader.</li>
<li>Mise à jour de NXDumpTool.</li>
</ul>
&nbsp;
<h2>version 5.26.4B</h2>
&nbsp;
<ul>
<li>Ajout de Checkpoint.</li>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour de NXThemeInstaller.</li>
<li>Mise à jour de NXDumpTool.</li>
<li>Mise à jour de CyberFoil.</li>
</ul>
&nbsp;
<h2>version 5.26.3B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour de DBI.</li>
</ul>
&nbsp;
<h2>version 5.26.2</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay vers la dernière version de celui-ci.</li>
<li>L'archive bit qui s'était glissé par erreur sur certains fichiers/dossiers a été retiré, si vous constatez encore des soucis comme des homebrews n'apparaissant pas utilisez l'option "Fix archive bit" de Hekate.</li>
</ul>
&nbsp;
<h2>version 5.26.1</h2>
&nbsp;
<ul>
<li>Mise à jour de Sys-patch et de DBI vers la dernière version de ceux-ci.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
</ul>
&nbsp;
<h2>version 5.26.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 22.5.0.</li>
<li>Mise à jour d'Atmosphere, de Hekate, de Sys-patch, de LockSmith-RCM, de Ultrahand-nx-ovloader, de Ultrahand-overlay, de Cyberfoil, de DBI, de NXThemeInstaller, de Status-monitor-overlay, de EdiZon-overlay et de NXDumpTool vers la dernière version de ceux-ci.</li>
</ul>
&nbsp;
<h2>version 5.25.10B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 22.5.0.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Mise à jour de Hekate.</li>
<li>Mise à jour de Sys-patch.</li>
<li>Mise à jour de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.25.9B</h2>
&nbsp;
<ul>
<li>Mise à jour de Cyberfoil.</li>
<li>Mise à jour de LockSmith-RCM.</li>
</ul>
&nbsp;
<h2>version 5.25.8B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour de NXThemeInstaller.</li>
</ul>
&nbsp;
<h2>version 5.25.7B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-nx-ovloader.</li>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour de Status-monitor-overlay.</li>
</ul>
&nbsp;
<h2>version 5.25.6B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sys-patch.</li>
<li>Mise à jour de Ultrahand-nx-ovloader.</li>
<li>Mise à jour de Status-monitor-overlay.</li>
</ul>
&nbsp;
<h2>version 5.25.5B</h2>
&nbsp;
<ul>
<li>Mise à jour de LockSmith-RCM.</li>
<li>Mise à jour de DBI.</li>
</ul>
&nbsp;
<h2>version 5.25.4B</h2>
&nbsp;
<ul>
<li>Mise à jour de EdiZon-overlay.</li>
<li>Mise à jour de NXDumpTool.</li>
</ul>
&nbsp;
<h2>version 5.25.3B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.25.2B</h2>
&nbsp;
<ul>
<li>Mise à jour de Cyberfoil.</li>
</ul>
&nbsp;
<h2>version 5.25.1B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.25.0</h2>
&nbsp;
<ul>
<li>Suppression des logos et thèmes personnalisés, seul les icônes pour les configs de Hekate restent inchangés. Attention, si vous avez déjà les logos en place (ancienne version du pack) ils s'afficheront toujours, il faudra les supprimer vous-même de la SD ou via le homebrew AIO_LS_pack_Updater.</li>
<li>Dernier firmware compatible mis à jour en version 22.1.0.</li>
<li>Mise à jour d'Atmosphere, de Hekate, de Sys-patch, de LockSmith-RCM, de CyberFoil, de DBI et de Ultrahand-overlay vers la dernière version de ceux-ci.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
</ul>
&nbsp;
<h2>version 5.24.9B</h2>
&nbsp;
<ul>
<li>Suppression des logos et thèmes personnalisés, seul les icônes pour les configs de Hekate restent inchangés. Attention, si vous avez déjà les logos en place (ancienne version du pack) ils s'afficheront toujours, il faudra les supprimer vous-même de la SD ou via le homebrew AIO_LS_pack_Updater.</li>
<li>Dernier firmware compatible mis à jour en version 22.1.0.</li>
<li>Mise à jour d'Atmosphere et de Sys-patch.</li>
</ul>
&nbsp;
<h2>version 5.24.8B</h2>
&nbsp;
<ul>
<li>Mise à jour de Hekate et de CyberFoil.</li>
</ul>
&nbsp;
<h2>version 5.24.7B</h2>
&nbsp;
<ul>
<li>Mise à jour de LockSmith-RCM.</li>
</ul>
&nbsp;
<h2>version 5.24.6B</h2>
&nbsp;
<ul>
<li>Mise à jour de LockSmith-RCM.</li>
</ul>
&nbsp;
<h2>version 5.24.5B</h2>
&nbsp;
<ul>
<li>Mise à jour de DBI et de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.24.4</h2>
&nbsp;
<ul>
<li>Ajout du homebrew CyberFoil.</li>
<li>Mise à jour de Sys-patch, de DBI, de Ultrahand-overlay, de SimpleModManager  et de NXDumpTool.</li>
<li>Correction d'un bug dans le script TegraExplorer shadow256_utilitaires.te qui faisait que le débrickage sans suppression de données ne fonctionnait pas correctement.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.12.01 apportant les changements suivants:
<ul>
<li>Correction d'un bug qui faisait que le lancement depuis un autre androit que le dossier "switch/AIO_LS_pack_Updater" ne fonctionnait pas.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.24.3</h2>
&nbsp;
<ul>
<li>Mise à jour de LockSmith-RCM.</li>
</ul>
&nbsp;
<h2>version 5.24.2</h2>
&nbsp;
<ul>
<li>Mise à jour de Hekate et de DBI vers la dernière version de ceux-ci.</li>
</ul>
&nbsp;
<h2>version 5.24.1</h2>
&nbsp;
<ul>
<li>Mise à jour du script de nettoyage pour Linux et Mac, il ne fonctionnait pas avant.</li>
<li>Mise à jour de Hekate vers la dernière version de celui-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.12.00 apportant les changements suivants:
<ul>
<li>Correction d'un bug critique qui empêchait le nettoyage après l'installation du firmware dans la fonction permettant d'installer juste celui-ci et qui faisait crasher le homebrew.</li>
<li>Les caractères devraient être échappés correctement dans les traductions venant d'un fichier ini, améliorant l'affichage de certains messages.</li>
<li>Correction de potentielles fuites de mémoire.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.24.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en 21.2.0.</li>
<li>Mise à jour d'Atmosphere, de Sys-patch, de Ultrahand-overlay  et de LockSmith-RCM vers la dernière version de ceux-ci.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.09 apportant les changements suivants:
<ul>
<li>Correction d'un bug mineur dans le payload gérant le nettoyage et le downgrade fix.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.23.0</h2>
&nbsp;
<ul>
<li>Ajout du payload LockSmith-RCM.</li>
<li>Suppression des payloads DowngradeFixer, Lockpick-RCM et ProdinfoGen car remplacés par LockSmith-RCM.</li>
<li>Dernier firmware compatible mis à jour en 21.1.0.</li>
<li>Tous les homebrews/modules/overlays/payloads du pack ont été mis à jour vers la dernière version de ceux-ci pour à minima suporter le changement introduit par le firmware 21.0.0 et donc Atmosphere 1.10.0, ceci concerne donc la majorité des éléments du pack.</li>
<li>Mise à jour de DBI, sera maintenant en russe, pour accéder au mode MTP il suffit d'appuyer sur la touche "X" sur le menu principal du homebrew.</li>
<li>Le script TegraExplorer "shadow256_utilitaires" contient une fonction permettant de fixer le downgrade du firmware 21.0.0+ à un firmware inférieur sur la nand souhaitée (emunand ou sysnand selon la nand de travail sélectionnée dans le script avant de lancer la fonction).</li>
<li>Mise à jour des patches utilisés pour le logo de démarrage.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.08 apportant les changements suivants:
<ul>
<li>Compilé avec la dernière version de la Libnx.</li>
<li>Les accents seront correctement affichés, globalement grâce à la version modifiée de [la Libnx effectuée par Polonx](https://github.com/PoloNX/libnx/) avec laquelle le projet a été compilée.</li>
<li>Utilise LockSmith-RCM pour faire le nettoyage des fichiers après installation du pack ou pour effectuer le fix du downgrade des firmwares 21.0.0 ou supérieurs vers un firmware inférieur si nécessaire (vous devez utiliser la fonction de mise à jour du firmware intégrée au homebrew pour que ceci fonctionne automatiquement).</li>
<li>Changement d'adresse pour télécharger le pack stable.</li>
<li>La réinitialisation ne tentera plus de supprimer le dossier "Nintendo" lié à la nand sur la SD car cela ne fonctionne pas bien en l'état.</li>
<li>Suppression de certaines copies de fichiers inutiles.</li>
<li>Un avertissement aura lieu si le firmware actuel est un firmware au moins égal au firmware 21.0.0 lorsqu'un firmware inférieur au firmware 21.0.0 tentera d'être installé, permettant d'annuler l'installation de celui-ci. Attention cependant, si une installation du pack et du firmware sont faites ensemble, le firmware n'étant installé qu'à la fin le pack sera tout de même installé et donc ne sera probablement pas compatible avec la version du firmware gardée.</li>
<li>Dans la fonction permettant de mettre à jour le firmware uniquement, le thème, le nettoyage agressif et le nettoyage des modules ne seront pas faits si le firmware ne s'installe pas.</li>
<li>En cas d'erreur durant l'installation du firmware, les services liés à cette fonctionnalité sont quittés correctement.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.18B</h2>
&nbsp;
<ul>
<li>Ajout du payload LockSmith-RCM.</li>
<li>Suppression des payloads DowngradeFixer, Lockpick-RCM et ProdinfoGen car remplacés par LockSmith-RCM.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.06 apportant les changements suivants:
<ul>
<li>Stabilisation du payload permettant le nettoyage après installation du pack ou le fix du downgrade du firmware 21.0.0+ vers un firmware inférieur.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.17B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.05 apportant les changements suivants:
<ul>
<li>Stabilisation du payload permettant le nettoyage après installation du pack ou le fix du downgrade du firmware 21.0.0+ vers un firmware inférieur.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.16B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.04 apportant les changements suivants:
<ul>
<li>Stabilisation du payload permettant le nettoyage après installation du pack ou le fix du downgrade du firmware 21.0.0+ vers un firmware inférieur.</li>
<li>La réinitialisation ne tentera plus de supprimer le dossier "Nintendo" lié à la nand sur la SD car cela ne fonctionne pas bien en l'état.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.15B</h2>
&nbsp;
<ul>
<li>Mise à jour de Goldleaf.</li>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.03 apportant les changements suivants:
<ul>
<li>Le fix du downgrade 21.0.0+ vers un firmware inférieur devrait fonctionner sur toutes les configs.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.14B</h2>
&nbsp;
<ul>
<li>Mise à jour de EdiZon-overlay.</li>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour de DBI.</li>
<li>Réintégration de NXMP.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
</ul>
&nbsp;
<h2>version 5.22.13B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 21.1.0.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Réintégration du homebrew SimpleModDdownloader.</li>
</ul>
&nbsp;
<h2>version 5.22.12B</h2>
&nbsp;
<ul>
<li>Mise à jour de Hekate.</li>
<li>Mise à jour de JKSV.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.02 apportant les changements suivants:
<ul>
<li>Correction d'un possible bug qui ferait que le fix du downgrade 21.0.0+ vers un firmware inférieur ne fonctionnerait pas.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.11B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.01 apportant les changements suivants:
<ul>
<li>Correction d'un bug introduit dans la version 7.11.00 dans le payload traitant le redémarrage après installation du pack ou d'un firmware qui pouvait faire redémarrer la console sur le payload en boucle.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.10B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.11.00 apportant les changements suivants:
<ul>
<li>Intégration des fonctions du payload DowngradeFixer si le firmware est downgrader du firmware 21.0.0 ou supérieur vers un firmware inférieur, cela devrait automatiser complètement ce type de downgrade via l'application.</li>
<li>Suppression de certaines copies de fichiers inutiles.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.9B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-nx-ovloader.</li>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour de DBI.</li>
</ul>
&nbsp;
<h2>version 5.22.8B</h2>
&nbsp;
<ul>
<li>Mise à jour de Goldleaf.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.10.00 apportant les changements suivants:
<ul>
<li>Un avertissement aura lieu si le firmware actuel est un firmware au moins égal au firmware 21.0.0 lorsqu'un firmware inférieur au firmware 21.0.0 tentera d'être installé, permettant d'annuler l'installation de celui-ci. Attention cependant, si une installation du pack et du firmware sont faites ensemble, le firmware n'étant installé qu'à la fin le pack sera tout de même installé et donc ne sera probablement pas compatible avec la version du firmware gardée.</li>
<li>Dans la fonction permettant de mettre à jour le firmware uniquement, le thème, le nettoyage agressif et le nettoyage des modules ne seront pas faits si le firmware ne s'installe pas.</li>
<li>En cas d'erreur durant l'installation du firmware, les services liés à cette fonctionnalité sont quittés correctement.</li>
</ul>
</ul>
&nbsp;
<h2>version 5.22.7B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 21.0.1.</li>
<li>Le script TegraExplorer "shadow256_utilitaires" contient une fonction permettant de fixer le downgrade du firmware 21.0.0+ à un firmware inférieur sur la nand souhaitée (emunand ou sysnand selon la nand de travail sélectionnée dans le script avant de lancer la fonction).</li>
<li>Suppression de NXMP et de SimpleModDownloader car non compatibles pour l'instant avec le dernier firmware.</li>
<li>Ajout du payload DowngradeFixer.</li>
<li>Mise à jour des patches utilisés pour le logo de démarrage.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Mise à jour de Hekate.</li>
<li>Mise à jour de Sys-patch.</li>
<li>Mise à jour de Lockpick-RCM.</li>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour de DBI, sera maintenant en russe, pour accéder au mode MTP il suffit d'appuyer sur la touche "X" sur le menu principal du homebrew.</li>
<li>Mise à jour de Reset-Parental-Controls-NX.</li>
<li>Mise à jour de Linkalho.</li>
<li>Mise à jour de Haku33.</li>
<li>Mise à jour de Aio-switch-updater.</li>
<li>Mise à jour de NXThemeInstaller.</li>
<li>Mise à jour de JKSV.</li>
<li>Mise à jour de NXDumpTool.</li>
<li>Mise à jour de SimpleModManager.</li>
<li>Mise à jour de Ultrahand-nx-ovloader.</li>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour de ovlSysmodules.</li>
<li>Mise à jour de EdiZon-overlay.</li>
<li>Mise à jour de FastCFWswitch.</li>
<li>Mise à jour de Status-Monitor-Overlay.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.09.00 apportant les changements suivants:
<ul>
<li>Compilé pour être compatible avec la dernière version d'Atmosphere.</li>
<li>Les outils inclus dans le homebrew ont aussi été recompilés pour être compatibles avec les dernières versions d'Atmosphere.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.22.6B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.22.5B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.22.4B</h2>
&nbsp;
<ul>
<li>Mise à jour de Status-monitor-overlay.</li>
</ul>
&nbsp;
<h2>version 5.22.3B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.22.2B</h2>
&nbsp;
<ul>
<li>Mise à jour de Status-monitor-overlay.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.08.00 apportant les changements suivants:
<ul>
<li>Les accents seront correctement affichés, globalement grâce à la version modifiée de [la Libnx effectuée par Polonx](https://github.com/PoloNX/libnx/) avec laquelle le projet a été compilée.</li>
</ul>
</ul>
&nbsp;
<h2>version 5.22.1B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour de Status-monitor-overlay.</li>
<li>Mise à jour d'EdiZon-overlay.</li>
</ul>
&nbsp;
<h2>version 5.22.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.5.0.</li>
<li>Mise à jour D'Atmosphere et de Ultrahand-overlay vers la dernière version de ceux-ci.</li>
</ul>
&nbsp;
<h2>version 5.21.2B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.21.1B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
</ul>
&nbsp;
<h2>version 5.21.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.4.0.</li>
<li>Mise à jour d'Atmosphere, de Ultrahand-overlay, de NXThemeInstaller et de Status-Monitor-Overlay vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.07.00 apportant les changements suivants:
<ul>
<li>L'utilisateur pourra maintenant choisir de continuer ou non une action si la vérification sha256 échoue.</li>
<li>Correction de possibles bugs lorsque la vérification du sha256 échouait.</li>
<li>Tentative de correction du bug aléatoire se produisant à la fin de l'installation du pack avec l'installation du firmware, j'espère que cette fois se sera la bonne.</li>
<li>Correction de bugs potentiels et quelques améliorations, voir <a target="_blank" href="https://github.com/shadow2560/AIO_LS_pack_Updater/commit/862ce527b0a4257accc95a477c43abd4b30c8aac">le commit associé sur le Github du projet</a> pour en savoir plus.</li>
<li>Amélioration des logs de debug durant la procédure d'unzip.</li>
<li>La vérification sha256 durant l'unzip utilise une lecture streamé au lieu de lire en une fois le fichier (mieux pour la mémoire utilisé pour ce processus et devient cohérent avec la modification de la copie des fichiers du zip vers la SD effectuée dans la version 7.06.00).</li>
<li>Réécriture des fonctions récupérant le fichier contenant le sha256 pour les différents éléments pour qu'elle utilise moins la heap et pour corriger certains problèmes potentiels en cas d'erreurs.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.20.8B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.07.00 apportant les changements suivants:
<ul>
<li>La vérification sha256 durant l'unzip utilise une lecture streamé au lieu de lire en une fois le fichier (mieux pour la mémoire utilisé pour ce processus et devient cohérent avec la modification de la copie des fichiers du zip vers la SD effectuée dans la version 7.06.00).</li>
<li>Réécriture des fonctions récupérant le fichier contenant le sha256 pour les différents éléments pour qu'elle utilise moins la heap et pour corriger certains problèmes potentiels en cas d'erreurs.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.20.7B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.06.01 apportant les changements suivants:
<ul>
<li>Amélioration des logs de debug durant la procédure d'unzip.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.20.6B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.06.00 apportant les changements suivants:
<ul>
<li>Tentative de correction du bug aléatoire se produisant à la fin de l'installation du pack avec l'installation du firmware, j'espère que cette fois se sera la bonne.</li>
<li>Correction de bugs potentiels et quelques améliorations, voir <a target="_blank" href="https://github.com/shadow2560/AIO_LS_pack_Updater/commit/862ce527b0a4257accc95a477c43abd4b30c8aac">le commit associé sur le Github du projet</a> pour en savoir plus.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.20.5B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-overlay.</li>
<li>Mise à jour de Status-Monitor-Overlay.</li>
<li>Mise à jour de NXThemeInstaller.</li>
</ul>
&nbsp;
<h2>version 5.20.4B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.4.0.</li>
<li>Mise à jour d'Atmosphere.</li>
</ul>
&nbsp;
<h2>version 5.20.3B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.05.00 apportant les changements suivants:
<ul>
<li>L'utilisateur pourra maintenant choisir de continuer ou non une action si la vérification sha256 échoue.</li>
<li>Correction de possibles bugs lorsque la vérification du sha256 échouait.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.20.2B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.04.03 apportant les changements suivants:
<ul>
<li>Encore une tentative de correction de l'erreur qui arrive parfois à la fin de l'installation du pack après l'installation du firmware.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.20.1</h2>
&nbsp;
<ul>
<li>Mise à jour de AIO_LS_pack_utilities en version 1.0.1, corrige une erreur sur le patch pour activer/désactiver le port cartouche, celui-ci était inversé et activait lorsqu'on désactivait et inversement.</li>
<li>Mise à jour de Status-Monitor-Overlay vers la dernière version de celui-ci.</li>
</ul>
&nbsp;
<h2>version 5.20.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.3.0.</li>
<li>Mise à jour d'Atmosphere, de Ultrahand-overlay et de Status-Monitor-Overlay vers la dernière version de ceux-ci.</li>
<li>Ajout d'un package switch_AIO_LS_pack_Utilities pour Ultrahand-Overlay permettant d'effectuer certaines configurations ou actions (réglage de la détection du port cartouche, activation/désactivation des redirections vers le Homebrew Menu, activation/désactivation de l'auto-boot de Hekate et redémarrages divers).</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.04.02 apportant les changements suivants:
<ul>
<li>La vérification des sha256 pour le téléchargement du homebrew, du pack ou du fichier zip complémentaire au pack sont maintenant insensibles à la casse. Notez que si vous avez fait la mise à jour du pack entre la version 5.19.3B et 5.19.6B inclus et/ou que vous avez le homebrew en version 7.04.00 ou 7.04.01 vous devrez réinstaller la dernière version du homebrew manuellement à cause de bugs qui se sont produits durant les mises à jour et qui ont provoqué des erreurs lors de la vérification des sha256.</li>
<li>Correction de bugs lors d'un échec de vérification du sha256 lors du téléchargement d'une mise à jour du homebrew, le traitement ne s'arrêtait pas malgré l'erreur.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.19.8B</h2>
&nbsp;
<ul>
<li>Mise à jour du package switch_AIO_LS_pack_Utilities en version 1.0.0.</li>
</ul>
&nbsp;
<h2>version 5.19.7B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.04.02 apportant les changements suivants:
<ul>
<li>Nouvelle tentative de correction d'un bug lors de la vérification des sha256.</li>
<li>Correction de bugs lors d'un échec de vérification du sha256 lors du téléchargement d'une mise à jour du homebrew, le traitement ne s'arrêtait pas malgré l'erreur.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.19.6B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.04.01 apportant les changements suivants:
<ul>
<li>Tentative de correction d'un bug lors de la vérification des sha256.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.19.5B</h2>
&nbsp;
<ul>
<li>Ajout d'un package switch_AIO_LS_pack_Utilities pour Ultrahand-Overlay permettant d'effectuer certaines configurations ou actions, en phase très expérimentale pour le moment.</li>
</ul>
&nbsp;
<h2>version 5.19.4B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-Overlay.</li>
</ul>
&nbsp;
<h2>version 5.19.3B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.04.00 apportant les changements suivants:
<ul>
<li>La vérification des sha256 pour le téléchargement du homebrew, du pack ou du fichier zip complémentaire au pack sont maintenant insensibles à la casse.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.19.2B</h2>
&nbsp;
<ul>
<li>Mise à jour de Status-Monitor-Overlay.</li>
</ul>
&nbsp;
<h2>version 5.19.1B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.3.0.</li>
<li>Mise à jour d'Atmosphere.</li>
</ul>
&nbsp;
<h2>version 5.19.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.2.0.</li>
<li>Mise à jour d'Atmosphere, du module Ultrahand-ovlmenu, de Ultrahand-overlay, de Sphaira, de Edizon-overlay, de Goldleaf, de SimpleModDownloader, de NXDumpTool et de NXThemeInstaller vers la dernière version de ceux-ci.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
</ul>
&nbsp;
<h2>version 5.18.6B</h2>
&nbsp;
<ul>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
</ul>
&nbsp;
<h2>version 5.18.5B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.2.0.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Mise à jour de Ultrahand-Overlay.</li>
<li>Mise à jour de SimpleModDownloader.</li>
</ul>
&nbsp;
<h2>version 5.18.4B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-Overlay.</li>
</ul>
&nbsp;
<h2>version 5.18.3B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-Overlay.</li>
<li>Mise à jour de NXThemeInstaller.</li>
<li>Mise à jour de NXDumpTool.</li>
</ul>
&nbsp;
<h2>version 5.18.2B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.1.5.</li>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour de Edizon-overlay.</li>
<li>Mise à jour de Goldleaf.</li>
<li>Mise à jour de Ultrahand-Overlay et du module Ultrahand-ovlmenu.</li>
<li>Mise à jour des patches utilisés pour les thèmes.</li>
</ul>
&nbsp;
<h2>version 5.18.1B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.1.1.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour de Ultrahand-Overlay.</li>
</ul>
&nbsp;
<h2>version 5.18.0</h2>
&nbsp;
<ul>
<li>Ajout d'un script de nettoyage de la SD pour Linux et Mac.</li>
<li>Le script de nettoyage ne supprimera plus les modules Sys-patch et Ultrahand durant le nettoyage des modules.</li>
<li>Dernier firmware compatible mis à jour en version 20.1.0.</li>
<li>Mise à jour des patches utilisés pour le logo de démarrage.</li>
<li>Mise à jour des patches utilisés pour les thèmes.</li>
<li>Mise à jour d'Atmosphere, de Hekate, de Sys-patch, de Lockpick-RCM, du module et du homebrew gérant les overlays, de Sphaira, de Status-monitor-overlay, de NXMP, de NXThemeInstaller et de Goldleaf vers la dernière version de ceux-ci.</li>
<li>suppression des homebrews AtmoXL-Titel-Installer, Hb-appstore, FTPD, Gamecard_installer-NX, Haze et Payload_Launcher car toutes ces fonctionnalités se retrouvent dans Sphaira.</li>
<li>Suppression des homebrews Switch_90DNS_tester et Switch-90dns-setter car des fonctions similaires se trouve dans AIO_LS_pack_Updater.</li>
<li>Suppression du dossier "payloads" à la racine de la SD car il n'a maintenant plus aucune utilité.</li>
<li>Mise à jour de la documentation et des crédits.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.03.01 apportant les changements suivants:
<ul>
<li>Les messages des traductions sont maintenant des std::string au lieu de char*, ceci permet d'éviter des problèmes de fuites mémoire qui pouvaient faire planter certaines fonctions.</li>
<li>Mise à jour de certaines traductions pour supprimer des accents.</li>
<li>Les configurations fss0 de Hekate ont été remplacées par des configurations pkg3 qui ne sont utilisables qu'à partir de Hekate 6.3.0, veillez donc bien à se qu'il soit à jour.</li>
<li>Plus aucun warnings lors de la compilation.</li>
<li>Compilé avec la dernière version de la Libnx.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.17.18B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-Overlay.</li>
</ul>
&nbsp;
<h2>version 5.17.17B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.03.01 apportant les changements suivants:
<ul>
<li>Plus aucun warnings lors de la compilation.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.17.16B</h2>
&nbsp;
<ul>
<li>Mise à jour des patches utilisés pour le logo de démarrage.</li>
<li>Mise à jour des patches utilisés pour les thèmes.</li>
<li>Mise à jour de Ultrahand-Overlay.</li>
</ul>
&nbsp;
<h2>version 5.17.15B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.1.0.</li>
<li>Mise à jour de Atmosphere.</li>
<li>Mise à jour de Hekate.</li>
<li>Mise à jour de Sphaira.</li>
</ul>
&nbsp;
<h2>version 5.17.14B</h2>
&nbsp;
<ul>
<li>Mise à jour de Ultrahand-Overlay.</li>
</ul>
&nbsp;
<h2>version 5.17.13B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sphaira.</li>
</ul>
&nbsp;
<h2>version 5.17.12B</h2>
&nbsp;
<ul>
<li>Mise à jour de Status-Monitor-Overlay.</li>
</ul>
&nbsp;
<h2>version 5.17.11B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sphaira.</li>
</ul>
&nbsp;
<h2>version 5.17.10B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour de NXMP.</li>
</ul>
&nbsp;
<h2>version 5.17.9B</h2>
&nbsp;
<ul>
<li>Mise à jour de NXThemeInstaller.</li>
</ul>
&nbsp;
<h2>version 5.17.8B</h2>
&nbsp;
<ul>
<li>suppression des homebrews AtmoXL-Titel-Installer, Hb-appstore, FTPD, Gamecard_installer-NX, Haze et Payload_Launcher car toutes ces fonctionnalités se retrouvent dans Sphaira.</li>
<li>Suppression des homebrews Switch_90DNS_tester et Switch-90dns-setter car des fonctions similaires se trouve dans AIO_LS_pack_Updater.</li>
<li>Suppression du dossier "payloads" à la racine de la SD car il n'a maintenant plus aucune utilité.</li>
<li>Mise à jour du fichier "start.bin" dans le dossier "0" avec la dernière version de Hekate.</li>
<li>Mise à jour des crédits.</li>
</ul>
&nbsp;
<h2>version 5.17.7B</h2>
&nbsp;
<ul>
<li>Mise à jour de NXMP.</li>
<li>Mise à jour de Goldleaf.</li>
</ul>
&nbsp;
<h2>version 5.17.6B</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 20.0.1.</li>
<li>Mise à jour d'Atmosphere.</li>
<li>Mise à jour de Hekate. Les configs de Hekate ont aussi été mises à jour pour utiliser les configs "pkg3" au lieu de "fss0", ne change rien pour l'utilisateur.</li>
<li>Mise à jour de Sys-patch.</li>
<li>Mise à jour de Lockpick-RCM.</li>
<li>Mise à jour des patches utilisés pour le logo de démarrage.</li>
<li>Mise à jour de Sphaira.</li>
<li>Mise à jour des patches utilisés pour les thèmes.</li>
<li>Mise à jour de Ultrahand-ovlmenu.</li>
<li>Mise à jour de Status-Monitor-Overlay.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.03.00 apportant les changements suivants:
<ul>
<li>Les configurations fss0 de Hekate ont été remplacées par des configurations pkg3 qui ne sont utilisables qu'à partir de Hekate 6.3.0, veillez donc bien à se qu'il soit à jour.</li>
<li>Compilé avec la dernière version de la Libnx.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.17.5B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sphaira.</li>
</ul>
&nbsp;
<h2>version 5.17.4B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.02.00 apportant les changements suivants:
<ul>
<li>Les messages des traductions sont maintenant des std::string au lieu de char*, ceci permet d'éviter des problèmes de fuites mémoire qui pouvaient faire planter certaines fonctions.</li>
<li>Mise à jour de certaines traductions pour supprimer des accents.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.17.3B</h2>
&nbsp;
<ul>
<li>Ajout d'un script de nettoyage de la SD pour Linux et Mac.</li>
<li>Mise à jour de la documentation.</li>
</ul>
&nbsp;
<h2>version 5.17.2B</h2>
&nbsp;
<ul>
<li>Le script de nettoyage ne supprimera plus les modules Sys-patch et Ultrahand durant le nettoyage des modules.</li>
</ul>
&nbsp;
<h2>version 5.17.1B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sphaira.</li>
</ul>
&nbsp;
<h2>version 5.17.0</h2>
&nbsp;
<ul>
<li>Ajout de Sphaira qui remplace le Homebrew Menu, une sauvegarde de ce dernier se trouve au chemin "switch/hbmenu.nro" qui peut être restauré via les options de Sphaira.</li>
<li>Mise à jour de Status-monitor-overlay.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.01.00 apportant les changements suivants:
<ul>
<li>Optimisation de l'écriture des logs.</li>
<li>Ajout de fonctions pouvant servir plus tard.</li>
<li>Quelques autres corrections mineures.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.16.0</h2>
&nbsp;
<ul>
<li>Passage aux outils basés sur Libultrahand pour lancer les overlays au lieu de Libtesla qui n'est plus mis à jour depuis un moment. De fait les raccourcis pour lancer le menu des overlays devient "ZL+ZR+croix directionnelle vers le bas".</li>
<li>Suppression des fichiers de configuration liés au menu des overlays basé sur Tesla.</li>
<li>Mise à jour de Sys-patch, de JKSV, de Status-monitor-overlay et de de EdiZon-Overlay vers la dernière version de ceux-ci.</li>
<li>Mise à jour des crédits.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 7.00.00 apportant les changements suivants:
<ul>
<li>Nouvelle fonction permettant d'afficher le dernier changelog du pack via le homebrew en appuyant sur "LS" sur le menu principal ou sur "X" lorsque cela est proposé durant la mise à jour du pack (lancement du homebrew hors mode applet et connexion à internet requis).</li>
<li>Ajout d'une option dans le menu pour synchroniser l'heure de la console.</li>
<li>Synchronisation  de l'heure de la console avec des serveurs distants avant l'affichage du changelog.</li>
<li>La connexion à internet est vérifiée avant de lancer les fonctions la nécessitant.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.15.9B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sys-patch.</li>
</ul>
&nbsp;
<h2>version 5.15.8B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sys-patch.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.99.02 apportant les changements suivants:
<ul>
<li>Ajout d'une option dans le menu pour synchroniser l'heure de la console.</li>
<li>Correction de bugs dans l'affichage du changelog.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.15.7B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sys-patch.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.99.01 apportant les changements suivants:
<ul>
<li>La synchronisation de l'heure sera faite avant l'affichage du changelog, plus au démarrage du homebrew.</li>
<li>Correction de bugs dans l'affichage du changelog.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.15.6B</h2>
&nbsp;
<ul>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.99.00 apportant les changements suivants:
<ul>
<li>Nouvelle fonction permettant de synchroniser l'heure de la console avec des serveurs distants au démarrage du homebrew.</li>
<li>Correction de bugs dans la fonction permettant d'afficher le dernier changelog du pack.</li>
<li>La connexion à internet est vérifiée avant de lancer les fonctions la nécessitant.</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.15.5B</h2>
&nbsp;
<ul>
<li>Passage aux outils basés sur Libultrahand pour lancer les overlays au lieu de Libtesla qui n'est plus mis à jour depuis un moment. De fait les raccourcis pour lancer le menu des overlays devient "ZL+ZR+croix directionnelle vers le bas".</li>
<li>Mise à jour de EdiZon-Overlay.</li>
<li>Mise à jour des crédits de la documentation.</li>
<li>Suppression des fichiers de configuration liés au menu des overlays basé sur Tesla.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.90.00 apportant les changements suivants:
<ul>
<li>Nouvelle fonction permettant d'afficher le dernier changelog du pack via le homebrew en appuyant sur "LS" sur le menu principal ou sur "X" lorsque cela est proposé durant la mise à jour du pack (lancement du homebrew hors mode applet et connexion à internet requis).</li>
</ul></li>
</ul>
&nbsp;
<h2>version 5.15.4B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sys-patch.</li>
</ul>
&nbsp;
<h2>version 5.15.3B</h2>
&nbsp;
<ul>
<li>Mise à jour de Sys-patch.</li>
</ul>
&nbsp;
<h2>version 5.15.2B</h2>
&nbsp;
<ul>
<li>Mise à jour de Status-monitor-overlay.</li>
</ul>
&nbsp;
<h2>version 5.15.1B</h2>
&nbsp;
<ul>
<li>Mise à jour de JKSV.
</ul>
&nbsp;
<h2>Version 5.15.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 19.0.1.</li>
<li>Mise à jour d'Atmosphere, de Hekate, de Sys-patch, de Lockpick-RCM, du module gérant les overlays, de Status-monitor-overlay et de JKSV vers la dernière version de ceux-ci.</li>
<li>La version de Sys-patch contient des fonctionnalités non présentes dans la version classique comme le nettoyage de son fichier de config, un patch "no_erpt" pour désactiver le module ERPT d'Atmosphere (à n'activer que si vous savez se que vous faites), un patch "debug_flag" permettant de rendre compatibles les anciens forwarders entre autres (peut cependant avoir des effets de bord comme l'impossibilité d'utiliser les cheats tant que ce patch est actif) et un patch "debug_flag_off" qui permet d'annuler le patch "debug_flag" (à activer, relancer le module puis désactiver le patch, sinon désactiver le patch "debug_flag" et redémarrer donnera le même effet). Les trois patches uniques sont désactivés par défaut.</li>
<li>Mise à jour des forwarders intégrés pour être compatible avec la dernière version d'Atmosphere, par contre ils deviennent incompatibles avec les anciennes versions de celui-ci.</li>
<li>Mise à jour des patches utilisés pour le logo de démarrage.</li>
<li>Mise à jour des patches utilisés pour les thèmes.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.80.12 apportant les changements suivants:
<ul>
<li>Le nettoyage des modules exclu les modules Sys-patch et le module de gestion des overlays.</li>
<li>Mise à jour des forwarders inclus pour qu'ils fonctionnent avec Atmosphere 1.8.0 mais ceci les rends incompatibles avec les versions inférieures d'Atmosphere.</li>
<li>Correction d'un bug durant l'installation du forwarder de l'application.</li>
<li>Correction de bugs dans la détection de versions.</li>
<li>Correction de potentiels bugs.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.14.0</h2>
&nbsp;
<ul>
<li>Mise à jour de Hekate, de Status-monitor-overlay, de JKSV et de Haku33 vers la dernière version de ceux-ci.</li>
<li>Compilation du homebrew AIO_LS_pack_Updater avec la dernière version de la Libnx et quelques mise à jour pour être compilé en C++23.</li>
</ul>
&nbsp;
<h2>Version 5.13.0</h2>
&nbsp;
<ul>
<li>Payload de Hekate mis à jour pour corriger des bugs importants.</li>
<li>Ajout du patch pour les thèmes pour le firmware 18.1.0.</li>
<li>Compilation du homebrew AIO_LS_pack_Updater avec la dernière version de la Libnx.</li>
</ul>
&nbsp;
<h2>Version 5.12.0</h2>
&nbsp;
<ul>
<li>Payloads de Hekate et d'Atmosphere mis à jour pour corriger des bugs importants.</li>
</ul>
&nbsp;
<h2>Version 5.11.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en 18.1.0.</li>
<li>Mise à jour d'Atmosphere, de Hekate et de SimpleModDownloader vers la dernière version de ceux-ci.</li>
<li>Le module Sys-patch a été mis à jour pour fonctionner sur la dernière version d'Atmosphere car le module Loader de celui-ci a été modifié, entrainant un disfonctionnement des ldr_patches.</li>
</ul>
&nbsp;
<h2>Version 5.10.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en 18.0.1.</li>
<li>Mise à jour de l'overlay de Sys-patch pour afficher l'état d'un patch qui ne s'affichait pas. Le module Sys-patch a aussi été modifié pour ne pas appliquer certains patches aux firmwares 18.0.0 et supérieurs.</li>
<li>Mise à jour de la documentation pour ajouter des informations sur l'utilité des dossiers et fichiers du pack.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.50.01 apportant les changements suivants:
<ul>
<li>Quelques changements mineures sans impacte pour l'utilisateur.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.9.0</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en 18.0.0.</li>
<li>Bootlogo mis à jour pour fonctionner sur le firmware 18.0.0.</li>
<li>Patches pour les thèmes mis à jour pour le firmware 18.0.0.</li>
<li>Suppression de fichiers devenus inutiles, le script Windows de nettoyage se chargera aussi de les supprimer mais le homebrew AIO_LS_pack_Updater lui ne le fera pas, ceci n'est pas grave en soi.</li>
<li>Mise à jour d'Atmosphere, de Hekate, de Lockpick-RCM, de Sys-patch, de SimpleModDownloader et de Haku33 vers la dernière version de ceux-ci.</li>
<li>Changements dans les configurations de Hekate.</li>
<li>Mise à jour du script TegraExplorer servant de boîte à outils pour y corriger un petit bug dans la restauration d'un PRODINFO créé via ProdinfoGen.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.50.00 apportant les changements suivants:
<ul>
<li>Ajout de la possibilité de supprimer le contrôle parental.</li>
<li>Affichage du menu légèrement retravaillé.</li>
<li>Légères modifications des configs de Hekate intégrées au homebrew.</li>
<li>Quelques autres corrections mineures.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.8.0</h2>
&nbsp;
<ul>
<li>La suppression des modules via le script de nettoyage supprimera également se qui se trouve dans le dossier "atmosphere/kips".</li>
<li>Mise à jour de DBI, de Status-Monitor-Overlay et de NXMP vers la dernière version de ceux-ci.</li>
<li>Changement dans les configurations de AIO-Switch-Updater et de FastCFWSwitch.</li>
<li>Mise à jour des tutoriels.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.40.00 apportant les changements suivants:
<ul>
<li>Ajout d'une validation par l'utilisateur durant l'installation du pack, maintenant l'utilisateur doit confirmer qu'il utilise une SD formatée en FAT32 pour continuer. Attention, ceci n'est pas vérifié par le homebrew ensuite, cela sert plutôt d'avertissement.</li>
<li>La suppression des modules supprime également se qui se trouve dans le dossier "atmosphere/kips".</li>
<li>Correction de fautes dans les messages affichés.</li>
<li>Changements pour pouvoir compiler avec les dernières mises à jour de l'environnement de développement.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.7.0 - Frisco</h2>
&nbsp;
<ul>
<li>Dernier firmware compatible mis à jour en version 17.0.1.</li>
<li>Mise à jour de Haku33, de DBI, de Status-monitor-overlay, de AIO-switch-updater et de NXMP vers la dernière version de ceux-ci.</li>
</ul>
&nbsp;
<h2>Version 5.6.0</h2>
&nbsp;
<ul>
<li>Mise à jour d'Atmosphere, du Homebrew Loader et du Homebrew Menu, de DBI et de Haku33 vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.30.00 apportant les changements suivants:
<ul>
<li>Pour valider une réinitialisation de la console il faudra faire le combo de touches "L+R+LT+RT+A".</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.5.0</h2>
&nbsp;
<ul>
<li>Mise à jour du firmware inclue vers la version 17.0.0.</li>
<li>Mise à jour d'Atmosphere et de Sys-patch vers la dernière version de ceux-ci.</li>
<li>Suppression de Incognito-RCM, de PPlay et des overlays de SimpleModManager.</li>
<li>Mise à jour de la documentation.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.20.03 apportant les changements suivants:
<ul>
<li>Ajout d'une fonction permettant de réinitialiser la console (si exécution sur l'emunand cela réinitialisera l'emunand, si exécution sur la sysnand cela réinitialisera la sysnand).</li>
<li>Correction d'un bug de détection d'un modèle de console.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.4.0</h2>
&nbsp;
<ul>
<li>Mise à jour de Hekate, d'Atmosphere, de NXThemesInstaller, de NXMP, de Status-monitor-overlay, de Lockpick-RCM, de ma version de Incognito-RCM et de ma version de TegraExplorer vers la dernière version de ceux-ci.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
<li>Mise à jour du logo Switch pour le futur firmware 17.0.0.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.20.01 apportant les changements suivants:
<ul>
<li>Correction d'un bug au niveau de la détection de mises à jour.</li>
<li>Ajout dune protection durant l'extraction du pack pour éviter que l'extraction ne soit tentée si le fichier dans le zip n'a pas de nom car cela pourrait supprimer le contenu de toute la SD.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.3.0</h2>
&nbsp;
<ul>
<li>Mise à jour du firmware inclue vers la version 16.1.0.</li>
<li>Ajout du homebrew SimpleModDownloader.</li>
<li>Mise à jour de Hekate, d'Atmosphere, de Goldleaf et de DBI vers la dernière version de ceux-ci.</li>
<li>Mise à jour des fichiers de patches pour NXThemesInstaller.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.20.00 apportant les changements suivants:
<ul>
<li>Certains petits fichiers utilisés par l'application sont téléchargés en mémoire plutôt que sur la SD, ceci augmente la vitesse de traitement et réduit l'usage de la SD.</li>
<li>Correction d'un bug qui faisait que l'installation du forwarder du homebrew était activée quoi qu'il arrive si l'installation du forwarder du Homebrew Menu était activée.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.2.0</h2>
&nbsp;
<ul>
<li>Mise à jour de AIO-Switch-Updater et de DBI vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.10.01 apportant les changements suivants:
<ul>
<li>Ajout de la possibilité d'installer un forwarder pour l'application, individuellement ou durant l'installation du pack (aussi configurable dans l'auto-configuration).</li>
<li>Une valeur non configurée dans le fichier d'auto-configuration est maintenant considérée comme étant non active au lieu d'annuler l'auto-configuration.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.1.1</h2>
&nbsp;
<ul>
<li>Mise à jour de l'overlay d'EdiZon vers la dernière version de celui-ci.</li>
<li>Le script de nettoyage de la SD supprime maintenant certains fichiers liés au module MissionControl si la suppression de module est choisi durant le nettoyage.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 6.00.00 apportant les changements suivants:
<ul>
<li>Nouvelle fonction d'auto-configuration ajoutée, celle-ci permet de lancer l'installation du pack avec une configuration des options pré-définie. Cette fonction est totalement contrôlable et configurable via le homebrew, voir le menu d'aide de celui-ci pour en savoir plus. Sinon ceci es configurable via un fichier de configuration du homebrew, voir les fichiers de configuration du homebrew sur la page du projet.</li>
<li>Détection d'une nouvelle version du pack disponible et affichage d'une notification pour lancer son installation. Si l'auto-configuration sans accès complet à toutes les fonctions du homebrew est activée, si aucune nouvelle version du pack n'est détectée l'installation du firmware seule sera proposée et si elle est refusée l'installation du pack sera proposée.</li>
<li>La détection d'une nouvelle version du homebrew fonctionne comme celle du pack, ceci pose un problème aux anciennes versions du homebrew qui ne détecteront pas automatiquement cette nouvelle version, cependant la mise à jour manuelle du homebrew fonctionne toujours et une fois celle-ci faite tout rentrera dans l'ordre.</li>
<li>Durant l'installation du pack et du zip complémentaire au pack le SHA256 de chaque fichier à extraire est comparé avant l'extraction si le fichier est présent sur la SD pour savoir s'il est nécessaire de le remplacer et après la copie pour savoir s'il a bien été extrait. Ceci augmente le temps nécessaire à l'extraction du pack mais augmente la durée de vie de la SD en copiant seulement se qui est nécessaire et cela augmente aussi la fiabilité de l'extraction. Ce paramètre peut être désactivé via les fichiers de configuration du homebrew, voir les fichiers de configuration sur la page du projet du homebrew.</li>
<li>Si une erreur se produit durant l'extraction d'un fichier pendant l'installation du pack et du zip complémentaire au pack la copie du fichier est réessayée deux fois avant de stopper l'installation.</li>
<li>Le nettoyage agressif n'est plus le même lorsqu'il concerne l'installation du pack ou du firmware, les noms des fichiers de configuration de cette fonction ont été mis à jour pour refléter ce changement.</li>
<li>Correction d'un bug qui ne détectait pas correctement le répertoire des bootlogos lors de l'extraction du pack en mode beta et correction d'un bug qui faisait que le répertoire du firmware n'était pas forcément nettoyé en mode beta.</li>
<li>Ajout d'informations dans le fichier de logs.</li>
<li>Certains changements mineurs dans les messages affichés ont été effectués.</li>
<li>Probablement des corrections de bugs et modifications mineurs que j'ai oublié.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.0.1</h2>
&nbsp;
<ul>
<li>Mise à jour du script de nettoyage de la SD pour mieux nettoyer les modules</li>
</ul>
&nbsp;
<h2>Version 5.0.0</h2>
&nbsp;
<ul>
<li>Mise à jour de Hekate vers la dernière version de celui-ci.</li>
<li>Changement mineur dans la configuration de Hekate, deux configurations ont été inversées pour être plus logiquement agencées.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 5.51.00 apportant les changements suivants:
<ul>
<li>La détection du type d'emunand (fichiers ou partition) a été désactivé car non fiable dans certains cas (lancement de l'emunand via une configuration spécifique dans Hekate qui peut intégrer des paramètres de l'emunand non inscrits dans le fichier "emummc/emummc.ini"), cependant le homebrew détecte toujours s'il est lancé sur une emunand ou sur la sysnand.</li>
<li>Un menu d'aide a été ajouté pour épurer le menu principal, il est accessible sur le menu principal en faisant un clique sur un des sticks.</li>
<li>Nouvelles fonctions permettant de redémarrer la console via un combo de touches sur le menu principal ("L+R" pour un redémarrage normal, "ZL+ZR" pour redémarrer sur le payload de l'application qui fait un léger nettoyage après l'installation du pack donc normalement cette option ne devrait pas être utilisée sauf si vous savez se que vous faites).</li>
<li>Nouvelles fonctions permettant d'activer/désactiver l'autoboot de Hekate sur une de ses configurations durant l'installation du pack ou via des combos de touches sur le menu principal ("L+ZL" pour le désactiver, "R+ZR" pour l'activer). En cas d'activation de l'autoboot vous pourrez choisir la configuration qui sera lancée par celui-ci.</li>
<li>Les téléchargements sont affichés comme ils auraient dû l'être depuis bien longtemps, des bugs impactant l'affichage sur ce point ont donc été corrigés.</li>
<li>L'affichage de la couleur du fond du menu en mode applet lorsque celui-ci passe en plein écran ou qu'il revient à la normal (l'affichage des infos de la console était impacté par ce bug) a été corrigé.</li>
<li>Les configurations de Hekate intégrées au homebrew ont été modifiées pour refléter les changements effectués dans le pack.</li>
<li>Certains changements mineurs dans les messages affichés ont été effectués.</li>
<li>Probablement des corrections de bugs et modifications mineurs que j'ai oublié.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.15.0</h2>
&nbsp;
<ul>
<li>Le firmware inclus est maintenant le firmware 16.0.3 Rebootless Update.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.15.0 apportant les changements suivants:
<ul>
<li>Les modules sont fermés avant leur suppression.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.14.0</h2>
&nbsp;
<ul>
<li>Ajout du module Sys-patch.</li>
<li>Mise à jour de DBI, de Tesla-Menu et de Status-Monitor-Overlay vers la dernière version de ceux-ci.</li>
<li>Mise à jour des crédits dans la documentation.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.14.1 apportant les changements suivants:
<ul>
<li>Ajout d'une fonction de vérification d'une mise à jour du homebrew au lancement de celui-ci ou durant le changement de mode dans celui-ci. Si une mise à jour est trouvée il sera proposé à l'utilisateur de l'installer.</li>
<li>Si une mise à jour du homebrew existe, celle-ci devra être faite avant d'installer/mettre à jour le pack ou le firmware.</li>
<li>Ajout de la vérification du sha256 du fichier zip complémentaire au pack.</li>
<li>Compilé avec la dernière version de la Libnx.</li>
<li>D'autres changements mineurs dans le code sources.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.13.0</h2>
&nbsp;
<ul>
<li>La luminosité par défaut dans Hekate est réglée à 100%.</li>
<li>Mise à jour de Atmosphere, de DBI et de AIO-Switch-Updater vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.13.0 apportant les changements suivants:
<ul>
<li>Ajout de la possibilité, via les fichiers de configuration, d'ajouter des fichiers complémentaires au pack (utile pour ceux souhaitant mettre en place des logos personnalisés par exemple).</li>
<li>La luminosité par défaut dans Hekate est réglée à 100%.</li>
<li>Correction d'un bug critique dans le système de traduction.</li>
<li>Correction d'un bug critique dans le système de chargement des fichiers de configuration du homebrew.</li>
<li>Correction d'un bug critique lorsque le homebrew était chargé depuis un autre dossier que son dossier "switch/AIO_LS_pack_Updater"; de plus lorsqu'il est chargé depuis un autre emplacement il est déplacé à cet emplacement au lancement du homebrew.</li>
<li>Correction d'un bug potentiel dans la vérification du type d'emunand.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 5.12.0</h2>
&nbsp;
<ul>
<li>Le firmware inclue est le firmware 16.0.3.</li>
<li>Mise à jour de Atmosphere et de Hekate vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater compilé avec la dernière version de la Libnx.</li>
</ul>
&nbsp;
<h2>Version 5.11.3</h2>
&nbsp;
<ul>
<li>Mise à jour de SimpleModManager, de TeslaMenu et de OvlSysmodule vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.11.0 apportant les changements suivants:
<ul>
<li>Ajout d'un choix permettant de supprimer les modules d'Atmosphere avant l'installation du pack, ceci supprimera tous les modules existants, pratique si vous venez d'un autre pack ou lors d'une mise à jour du firmware histoire de ne pas avoir une erreur au lancement d'Atmosphere  à cause des modules se qui est plutôt fréquent.</li>
<li>Ajout d'un contrôle du téléchargement du pack et de l'application via un contrôle SHA256, ceci permet de s'assurer que le fichier téléchargé est bien celui attendu.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.10.1</h2>
&nbsp;
<ul>
<li>Le firmware inclus est le firmware 16.0.2.</li>
<li>Ajout du payload Picofly-toolbox.</li>
<li>Mise à jour d'Atmosphere, de Hekate, de Haku33, de DBI, de Status-Monitor-Overlay, de AtmoXL-Titel-Installer et de Goldleaf vers la dernière version de ceux-ci.</li>
<li>Mise à jour de EdiZon-Overlay, de FastCFWSwitch, de OvlSysmodules et de TeslaMenu pour intégrer les dernières modifications de la Libtesla.</li>
<li>Petite correction dans le fichier de config d'Atmosphere pour la redirrection des touches, sans importance car non utilisé car toutes les configs sont commentées.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.9.0 apportant les changements suivants:
<ul>
<li>Adaptations mineures pour suivre le développement de Goldleaf et de AtmoXL-Titel-Installer.</li>
<li>Compilé avec la dernière version de la Libnx.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.9.0 - Eïka</h2>
&nbsp;
<ul>
<li>Le firmware inclus est le firmware 16.0.1.</li>
<li>Mise à jour de Haku33, de Hb-appstore, de TeslaMenu et de OvlSysmodules vers la dernière version de ceux-ci.</li>
<li>Le homebrew AIO_LS_pack_Updater sera toujours en mode debug même dans les releases stables, ceci permettra de pouvoir m'envoyer les logs situés dans le dossier "switch/AIO_LS_pack_Updater" en cas de soucis avec le homebrew durant la mise à jour du pack par exemple se qui pourrait me permettre d'identifier des soucis et de les corriger plus facilement. Attention, les logs peuvent contenir le numéro de série de la console ainsi que son identifiant unique, veillez à les supprimer du fichier si vous partager votre fichier en ligne. Pour le reste le homebrew est inchangé.</li>
</ul>
&nbsp;
<h2>Version 4.8.0</h2>
&nbsp;
<ul>
<li>Le firmware inclus est le firmware 16.0.0.</li>
<li>Mise à jour d'Atmosphere (le nouveau paramètre permettant d'utiliser une base de données Bluetooth externe est activé), de Hekate, des overlays et du menu des overlays, de TegraExplorer, de Incognito-RCM, de Lockpick-RCM, de DBI, de Goldleaf et de JKSV vers la dernière version de ceux-ci ou compilés pour fonctionner en firmware 16.0.0.</li>
<li>Mise à jour des patches pouvant être requis par le homebrew NXThemeInstaller.</li>
<li>Ajout d'une nouvelle config dans SimpleModManager pour pouvoir être utilisable avec certains mods, voir l'issue #2.</li>
<li>Une version spécifique de l'overlay de SimpleModManager a été ajoutée. Du coup il y a deux versions de cet overlay dans le pack, la version la plus basse est à utiliser en firmware 15.0.1 et inférieurs et l'autre est pour le firmware 16.0.0.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.8.0 apportant les changements suivants:
<ul>
<li>Compilé avec la dernière version de la Libnx en développement.</li>
<li>Correction d'un bug qui faisait que la sysnand était prise pour une emunand quand on demandait les informations de la console.</li>
<li>Ajout de la possibilité de protéger certains fichiers/dossiers contre la copie durant l'extraction du pack, ceci permet de conserver certains fichiers de configuration par exemple. Cette fonction est configurable via un fichier externe et par défaut elle protège les chemins "atmosphere/config/", "bootloader/hekate_ipl.ini", "bootloader/nyx.ini", "exosphere.ini", "config/", "boot.ini" et "switch/DBI/dbi.config".</li>
<li>Correction de quelques autres bugs mineurs.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.7.0</h2>
&nbsp;
<ul>
<li>Mise à jour d'Atmosphere et de DBI vers la dernière version de ceux-ci.</li>
<li>Ajout des patches pouvant être requis par le homebrew NXThemeInstaller.</li>
<li>Suppression du NSP de Tinfoil.</li>
<li>Suppression du tutoriel d'installation de fichiers via DBI.</li>
</ul>
&nbsp;
<h2>Version 4.6.0</h2>
&nbsp;
<ul>
<li>Mise à jour de Hekate, de DBI, de Atmoxl-titel-installer, de AIO_switch_updater, de Haku33 et de Switch_90DNS_tester vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.5.3 apportant les changements suivants:
<ul>
<li>Ajout d'une fonction permettant de vérifier le status de protection de la console contre les connexions aux serveurs de Nintendo (fonction très largement inspirée par le homebrew Switch_90DNS_tester). Cette fonction est déclenchée lors de l'affichage/enregistrement des informations de la console ou dans le log au démarrage du homebrew si le mode Debug est activé.</li>
<li>La fonction de nettoyage agressif (nettoyage des modules avant) peut maintenant être totalement configurée via des fichiers de configuration.</li>
<li>Modifications mineures du fichier "hekate_ipl.ini" inclus au homebrew et utilisé dans certains cas.</li>
<li>Ajout des dernières modifications incluses dans le homebrew Atmoxl-titel-installer pour l'installation de l'icône du Homebrew Menu.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.5.0</h2>
&nbsp;
<ul>
<li>Le firmware inclus est le firmware 15.0.1.</li>
<li>Dans le script de nettoyage de la SD, un nouveau choix est proposé pour pouvoir supprimer les modules d'Atmosphere, utile quand vous venez d'un autre pack ou lors de mises à jour majeures du firmware ou d'Atmosphere.</li>
<li>Le script TegraExplorer "shadow256 utilitaires.te" intègre une nouvelle fonction permettant de restaurer facilement un PRODINFO créé par le payload ProdinfoGen.</li>
<li>Mise à jour de DBI, de AIO_switch_updater, de Lockpick-RCM et de Status-Monitor-Overlay vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.5.0 apportant les changements suivants:
<ul>
<li>Lors de la mise à jour du pack ou du firmware, un nouveau choix est proposé pour pouvoir supprimer les modules d'Atmosphere, utile quand vous venez d'un autre pack ou lors de mises à jour majeures du firmware ou d'Atmosphere.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.4.0</h2>
&nbsp;
<ul>
<li>Mise à jour de DBI, de Linkalho et d'Ovl-sysmodules  vers la dernière version de ceux-ci.</li>
<li>Mise à jour de l'overlay d'EdiZon pour fonctionner avec le firmware 15.0.0, utile pour les cheats.</li>
<li>Mise à jour des crédits dans la documentation du pack.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.4.0 apportant les changements suivants:
<ul>
<li>Le bug important de la version 4.1.0 à 4.3.0 a été corrigé, si vous avez une de ces versions du homebrew veuillez mettre à jour le pack ou le homebrew manuellement.</li>
<li>Si la mise à jour automatique des logiciels de la console n'est pas désactivé, l'application le fera automatiquement à son lancement (fonction disponible pour les firmwares 2.0.0 et supérieurs).</li>
<li>Mise en place d'un mode debug qui peut être activé via les fichiers de configuration de l'application ou forcé en modifiant et compilant les sources du projet. La version utilisant ces fonctions sera utilisée dans les versions beta du pack. L'activation de cette fonction fait que l'application génère un journal des actions effectuées dans l'application, celui-ci se trouvera dans le fichier "switch/AIO_LS_pack_Updater\debug.log" sur la SD.</li>
<li>Quelques réorganisations et optimisations du code.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.3.0</h2>
&nbsp;
<ul>
<li>Mise à jour d'Atmosphere en version 1.4.0 stable.</li>
<li>Mise à jour du Homebrew Loader vers la dernière version, notamment dans le NSP d'installation du HBMenu et dans l'application AIO_LS_pack_Updater.</li>
<li>Mise à jour de la config de Hekate pour y inclure les dernières fonctionnalités ajoutées.</li>
<li>Mise à jour du NSP de Tinfoil vers la version 15.0 V1 compatible avec le firmware 15.0.0.</li>
<li>Le logo remplaçant le logo Nintendo Switch fonctionne en firmware 15.0.0.</li>
<li>Mise à jour de DBI vers la dernière version de celui-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.0.2 apportant les changements suivants:
<ul>
<li>Retour en arrière dans les versions car un bug important et très problématique a été découvert dans les dernières versions (à partir de la version 4.1.0).</li>
<li>L'installation de l'icône du HBMenu sur le menu principal contient la dernière version du Homebrew Loader.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.2.0B</h2>
&nbsp;
<ul>
<li>Le firmware inclus est maintenant le firmware 15.0.0.</li>
<li>Mise à jour d'Atmosphere en version 1.4.0.</li>
<li>Mise à jour de Hekate en version 5.9.0.</li>
<li>Mise à jour de Lockpick-RCM vers la version master du Github que j'ai compilée, permettant ainsi de récupérer les dernières clés.</li>
<li>Mise à jour de Incognito-RCM et de TegraExplorer pour ajouter le support du firmware 15.0.0.</li>
<li>Mise à jour de DBI et de AIO_switch_updater vers la dernière version de ceux-ci.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.1.0 apportant les changements suivants:
<ul>
<li>Réorganisation du code et réécriture du système de traduction, ceci ne devrait pas changer grand chose à l'expérience de l'utilisateur.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 4.0.1 - Minus et Cortex</h2>
&nbsp;
<ul>
<li>Quelques homebrews sont en favori dans le Homebrew Menu.</li>
<li>La config permettant de démarrer en firmware officiel dans Hekate a été renommée "stock".</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 4.0.1 apportant les changements suivants:
<ul>
<li>Support du multi-langues, tentons de conquérir le monde! :)</li>
<li>Correction de bugs et de certains messages affichés.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 3.3.0</h2>
&nbsp;
<ul>
<li>Mise à jour du forwarder du Homebrew Menu pour inclure la dernière version du Homebrew Loader.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 3.3.0 apportant les changements suivants:
<ul>
<li>Possibilité de supprimer les logos durant l'installation du pack.</li>
<li>Possibilité d'avoir un fichier de configuration pour le mode beta.</li>
<li>Ajout d'informations sur la charge de la batterie et sur le mode de l'application (mode applet ou mode application). Ces infos sont aussi utilisées pour limiter certaines actions, notamment l'installation du pack avec peu de batterie.</li>
<li>Daybreak-cli (la fonction pour mettre à jour le firmware de la console) est maintenant intégré directement dans l'application et est traduit en français, cela ne changera pas grand chose pour l'utilisateur final mais ça s’intègre mieux.</li>
<li>Installation du forwarder du Homebrew Menu durant l'installation du pack ou avec une fonction uniquement dédiée à cela. Notons que j'ai aussi mis à jour le forwarder du Homebrew Menu pour inclure la dernière version du Homebrew Loader.</li>
<li>Possibilité de choisir, avec les fichiers de configuration, comment se ferme l'application.</li>
<li>Corrections de bugs.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 3.2.0 - Explosion</h2>
&nbsp;
<p>
Avant le changelog pourquoi ce nom de release? Parce que pendant ces quatre derniers jours et nuits j'ai galéré à trouver un fichu bug et j'étais au bord de l'explosion.
</p>
<ul>
<li>Changement du nom d'un fichier pour en retirer l'accent sur une lettre (fichier "Tutos/Mise à jour sysnand et emunand via Daybreak.url"), c'était çà qui provoquait le bug dont je parlais plus haut. Certains fichiers de ce dossier ont aussi changé de nom, par contre le dossier ne sera pas nettoyé automatiquement car je ne souhaite pas supprimer aussi des fichiers que l'utilisateur aurait placé dans ce dossier donc faites le nettoyage vous-même pour ce dossier.</li>
<li>Nouvelle configuration ajoutée à Hekate, celle-ci permet de lancer Atmosphere qui choisira lui-même s'il se lance sur l'emunand ou sur la sysnand selon la configuration sur la SD de l'utilisateur (lancement d'Atmosphere via son payload de démarrage).</li>
<li>Auto-boot de la console activé dans Hekate sur la configuration évoquée ci-dessus, il faudra appuyer sur "vol-" durant le premier écran de démarrage pour revenir à Hekate.</li>
<li>Petite mise à jour de la configuration de l'overlay FastCFWSwitch.</li>
<li>Changement du nom de fichier pour détecter la version du pack, en effet le fichier "version.txt" à la racine de la SD peut être aussi utilisé par DBI pour tout autre chose donc le fichier s'appellera "pack_version.txt". Notez que ce changement affectera ceux ayant mis à jour AIO_LS_pack_Updater sans mettre à jour le pack, la version actuelle du pack ne sera plus détectée et pour les autres se sera la dernière version qui ne sera plus détectée.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 3.2.0 apportant les changements suivants:
<ul>
<li>Ajout d'un mode Beta pour ceux souhaitant tester en avance les nouvelles fonctionnalités du pack ou de l'application. Attention tout de même, l'utilisation de ce mode est à réserver à ceux pouvant corriger eux-mêmes d'éventuels problèmes, les fonctions à tester peuvent ne pas être stables.</li>
<li>Pour les téléchargement de l'application en mode stable (et sans le fichier de configuration personnalisé donc presque pour tout le monde), ceux-ci se passeront sur notre serveur se qui augmente sensiblement les vitesses de téléchargement et cela permet aussi d'avoir enfin la barre de progression. Pour le mode beta les adresses sont en fait celles qui étaient utilisées avant.</li>
<li>Retrait de l'information sur le formatage de la SD car ne fonctionne pas correctement pour l'instant.</li>
<li>Corrections de pas mal de bugs et petites optimisations du code.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 3.1.0</h2>
&nbsp;
<ul>
<li>Mise à jour de DBI et de AIO-switch-updater.</li>
<li>Suppression de Tinfoil en NRO, le NSP installable reste toujours disponible.</li>
<li>Ajout d'information dans la documentation du pack.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater en version 3.1.0 apportant les changements suivants:
<ul>
<li>Le bouton "Home" ne sera plus bloqué jusqu'au redémarrage de la console, il se débloquera à la sortie de l'application.</li>
<li>L'application empêche la console de se mettre en veille tant qu'elle est lancée.</li>
<li>Mise à jour de  la possibilité d'obtenir ou d'enregistrer dans un fichier des informations sur la console, maintenant on récupère bien plus d'informations qu'avant, ceci sera très utile pour les dépanages.</li>
<li>Mise à jour de Daybreak-cli pour le rendre plus paramétrable, ceci est un changement plutôt destiné aux développeurs car l'utilisateur ne verra pas la différence.</li>
<li>Corrections de bugs.</li>
</ul></li>
</ul>
&nbsp;
<h2>Version 3.0.0 -  Simplicity</h2>
&nbsp;
<ul>
<li>Le nettoyage de la SD a été mis à jour pour refléter  un changement de nom pour le dossier du firmware dans le pack, maintenant ce dossier aura un nom fixe à savoir "dernier_firmware_compatible".</li>
<li>Diverse mises à jour du homebrew AIO_LS_pack_Updater. Cette mise à jour ajoute la possibilité de mettre à jour automatiquement le firmware durant l'installation  du pack. Le  homebrew permet aussi d'obtenir des informations comme la version d'Atmosphere ou la version du firmware par exemple.</li>
</ul>
&nbsp;
<h2>Version 2.1.0</h2>
&nbsp;
<ul>
<li>Ajout d'un fichier permettant l'identification de la version du pack.</li>
<li>Diverse mises à jour du homebrew AIO_LS_pack_Updater.</li>
</ul>
&nbsp;
<h2>Version 2.0.2</h2>
&nbsp;
<ul>
<li>Modification du fichier de configuration de Hekate pour corriger certaines réactions imprévues avec certaines consoles.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater.</li>
</ul>
&nbsp;
<h2>Version 2.0.1</h2>
&nbsp;
<ul>
<li>Modification des thèmes du Homebrew Menu.</li>
<li>Mise à jour du homebrew AIO_LS_pack_Updater.</li>
</ul>
&nbsp;
<h2>Version 2.0.0</h2>
&nbsp;
<ul>
<li>Ajout du homebrew AIO_LS_pack_Updater qui sert à mettre à jour le pack directement depuis la Switch, il intègre également le script de nettoyage qu'il fera automatiquement.</li>
<li>Diverses modifications d'ordre estétique ou d'ordre organisationnel, trop nombreuses pour être listées.</li>
</ul>
&nbsp;
<h2>Version 1.0.4</h2>
&nbsp;
<ul>
<li>Mise à jour de Hekate en version 5.8.0.</li>
</ul>
&nbsp;
<h2>Version 1.0.3</h2>
&nbsp;
<ul>
<li>Le patch nogc n'est plus forcé lorsqu'Atmosphere est lancé via Fusee, maintenant cela se comportera comme le paramètre "auto-nogc" activé de Hekate.</li>
<li>Le script de nettoyage de la SD n'est plus inclue dans l'archive auto-extractible.</li>
</ul>
&nbsp;
<h2>Version 1.0.2</h2>
&nbsp;
<ul>
<li>Les IDs des configurations de Hekate sont accordés avec la configuration de FastCFWSwitch.</li>
</ul>
&nbsp;
<h2>Version 1.0.1</h2>
&nbsp;
<ul>
<li>Correction d'une configuration oubliée durant les tests qui lançait le Homebrew Menu automatiquement lorsqu'un jeu était lancé, ce comportement est corrigé et il faut maintenir "R" pour lancer le Homebrew Menu via un jeu.</li>
</ul>
&nbsp;
<h2>Version 1.0.0</h2>
&nbsp;
<ul>
<li>Première publication.</li>
</ul>