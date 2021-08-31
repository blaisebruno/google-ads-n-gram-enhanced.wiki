Instructions pour l'installation de n-gram enhanced

1. Créer un nouveau Sheet (tableau) dans Google Sheet 

2. Installer le script [n-gram enhanced](https://github.com/blaisebruno/google-ads-n-gram-enhanced/blob/main/n-gram%20byConversionType%201.0) sur votre compte Google Ads.

3. Ajouter l'URL de votre tableau Google Sheet dans le script
 
   `var spreadsheetUrl = "https://docs.google.com/spreadsheets/d/1d987MosgHeXgEUpbEQYRswQBTv1VdF2qu1eF3BY5B1Q/edit#gid=0";`

4. Renseigner le nom de la conversion pour laquelle vous voulez créer votre n-gram  (ou un mot contenu dans le nom pour des multiples conversions, ou laisser vide pour toutes les conversions)  `var ConversionTypeName = "Nom de la conversion à analyser"; `

5. Exécuter le script


Le fonctionnement est sinon similaire à la version originale de n-gram avec les ajouts suivants:

- Les en-têtes de colonnes sont figées pour une meilleure lisibilité des tableaux
- Les cellules contenant des valeurs de clé sont présentées avec un dégradé de couleur pour faciliter l'interprétation des résultats 
- Un problème a été réglé lorsqu'un nom de campagne n'était pas renseigné (analyse globale du compte)