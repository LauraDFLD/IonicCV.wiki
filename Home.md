# Ionic CV

## Explication du choix technologique

Nous avons choisi d'utiliser le framework Ionic pour développer notre application CV pour plusieurs raisons. Premièrement Ionic est multiplateforme, ce qui nous permet d'avoir notre application sur Android, iOS et Windows Phone tout en gagnant du temps de développement. 

Le choix du développement natif, en dehors du temps de développement plus important, n'était pas pertinent car notre application n'a pas besoin de grandes performances, il s'agit principalement d'afficher des informations sous forme de listes ou de cards. Toutefois, nous utilisons des fonctionnalités du téléphone telles que l'appareil photo, l'envoi de mails via un client mail ou la traduction grâce à la langue du téléphone. Celles-ci ont pu être développées grâce à des plugins Cordova.

Le design est un point important mais nous n'avions pas suffisamment de temps ni un réel besoin de personnalisation pour en élaborer un pour chaque plateforme. Ionic offre un design de base correct qui correspondait à nos attentes, nous n'avions pas besoin de plus.

Pour conclure, Ionic semble le meilleur compromis entre rapidité de développement et performances pour une petite application, il nous a donc semblé être le choix le plus judicieux pour notre application CV.

## Points techniques approfondis niveau développement

### Traduction

Nous avons choisi de traduire notre application en 4 langues:
* Français
* Anglais
* Espagnol
* Italien

La langue utilisée par l'application est celle du téléphone. Si la langue du téléphone n'existe pas dans nos traductions, l'application sera lancée en anglais.

Pour cela, nous avons utilisé le plugin Ng-translate.

### La caméra

Pour afficher notre photo de "profil", nous affichons une image par défaut, et celle-ci peut être remplacée lorsque l'utilisateur clique sur le bouton pour changer la photo. L'application par défaut de l'appareil photo s'ouvre et il peut prendre une photo. Celle ci remplacera la photo par défaut.

Pour cela, nous avons utilisé le plugin Cordova Camera.

### SplashScreen & Icon

Pour réaliser l'icône et le splashscreen, nous avons utilisé l'icône faite par [Madebyoliver](http://www.flaticon.com/authors/madebyoliver) de www.flaticon.com 

Afin d'avoir toutes les résolutions d'icônes et de splashscreen, nous avons dû utiliser la commande `ionic resources`, cela génère toutes les icones et splashscreen pour les plateformes qui ont été ajoutées au préalable.

### Envoi d'email

Pour pouvoir contacter l'auteur de l'application, nous avons utilisé simplement le `mailto` d'HTML. Par contre tout le contenu du mail est rempli dynamiquement grâce aux `Ng-Model`. Tout le contenu du mail est aussi traduit dans les 4 langues de notre application.

### Liens utiles: 
Voici le lien du fichier de conception de notre application : [Document PDF de conception](https://github.com/LauraDFLD/IonicCV/blob/master/Conception_IonicCv_DAUFELD_FAFOURNOUX.pdf)

Voici le lien vers l'apk : [APK](https://github.com/LauraDFLD/IonicCV/blob/master/IonicCV.apk)

Voici le lien vers le code de l'application : [Code de l'application](https://github.com/LauraDFLD/IonicCV)


