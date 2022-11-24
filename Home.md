**Configuration: **
* Aller sur Visual Studio code et aller sur l'extension PHP Intelephense.
Sur les paramètres ajouter wordpress.
* Installer un serveur, IDE et Wordpress
  Voir: [Wordpress installation](https://fr.wordpress.org/support/article/how-to-install-wordpress/)

Pour créer un thème il suffit de:
1. wp-content/theme/votre-theme
2. Ajouter les fichiers suivants header.php, footer.php, function.php, index.php et style.css
3. Ensuite aller dans style.css et décrivez votre thème.
   Voir:[Wordpress theme description ](https://developer.wordpress.org/themes/basics/main-stylesheet-style-css/)

4. Aller sur le dashboard et installer votre tème sur Apparence/theme/Ajouter votre thème.


**La structuration des fichiers **
* Wordpress fonction par une hiérarchie précise en fonction des articles ou des pages.
* index.php: le fichier pour l'affichage de votre page d'acceuil. Attention cela varie en fonction des pages et articles.
  Voir: [Wordpress hiearchie](https://developer.wordpress.org/themes/basics/template-hierarchy/)
* header.php: fichier qui correspond à la partie où on met les configuration de styles/scripts, navigation et 
  éventuellement une bannière.
* footer.php: pareil que le header mais en bas de page.
*style.css: contient tous les designs du site web vous pouvez aussi les divisez en plusieurs fichiers css à parts
 dans /assets/css/vos-styles pareils pour les scripts /assets/js/vos-scripts.
 Pour les faire fonctionner, voir: 
 [Add styles and scritpts](https://developer.wordpress.org/themes/basics/including-css-javascript/#stylesheets)
* Définit les différentes fonctions du sites get_header, get_footer etc ...  pour plus de fonctions
  voir: [functions](https://developer.wordpress.org/themes/basics/theme-functions/)
