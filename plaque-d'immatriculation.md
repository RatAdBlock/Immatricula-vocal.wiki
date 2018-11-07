La lecture d'une plaque d'immatriculation requiert de passer par un logiciel de reconnaissance optique de caractère (optical character recognition)

## algorithme (pris sur Wikipédia)

1.	Localiser la plaque sur l'image
2.	Compenser l'orientation de l'image et les dimensions
3.	Ajuster l'intensité et le contraste de l'image
4.	Localiser les caractères (segmentation)
5.	Identification des caractères (reconnaissance)


         



## Identification des caractères :

       * Classification par caractéristique (Feature) :
La forme du charactère est décomposée en plusieurs vecteurs numérique de façon
à obtenir un nuage de point. Ce nuage de point est ensuite comparée à ceux
référencés. La comparaison se fait souvent par un système de réseaux de neurones

       * Méthode métriques :
Compare la forme au moyen d'algorithme de distance avec une base de donnée
comprenant les caractères possible.

       * Méthode statistique :
 méthode statistique pour déterminer la probabilité que telle entité
corresponde à telle caractère.


## Difficultés pouvant être rencontrées (pris sur Wikipédia) :

      * Mauvaise résolution de l'image (véhicule loins ou mauvaise qualité de la caméra)
      * Image floue du à la vitesse du véhicule
      * Mauvais éclairage, reflet, ombre
      * Objet masquant une partie de la plaque : une barre de remorquage, de la poussière
      * Police de caractère non reconnue par le système
      * la surchauffe des caméras
      * Des techniques de fraude




## logiciel
   ### logiciel libre :
        - GOCR (Unix, Windows)
        - OCRopus (Unix)
        - Tesseract (Unix, Windows)
        - CuneiForm (Unix)

   ### logiciel gratuit mais non libre :
        - ManaCount (Windows, Mac OS) (freemium)
        - Moredata (Windoxs)
        - MoredataFast (Windows)

   ## logiciel payant :
        Ad'doc IIM (Windows)
        BotServer de Multimédia SOLUTIONS (Windows, Linux)
        Adobe Acrobat Professional (Windows, Mac OS)
        ExactScan ExactScan Pro et OCRKit (Mac OS)
        ABBYY FineReader (Unix, Windows, Mac OS)
        Nuance Omnipage (Windows) 
        I.R.I.S. Readiris (Unix, Windows, Mac OS)
        Nicomsoft OCR (Windows, Unix)
        Omnipage PRO (Windows 95 et suivants)


On a essayé un logiciel appelé OCRFeeder. logiciel permet de reconnaitre un texte sur une image et de l'afficher dans un document texte par exemple. Nous avons essayé en écrivant sur un document texte, une fois le texte écrit sur le document on l'a donc exporté en pdf pour qu'ensuite le logiciel puisse reconnaître les caractères sur le pdf. Avec une police de base sur le document texte le logiciel réécrivais bien le texte affiché mais avec une police spéciale le logiciel n'arrivait pas à reconnaître toutes les lettres.Dans notre cas, par exemple, le logiciel n'arrivait pas à bien reconnaître les lettres d'une plaque. Ce qui est problématique vu que nous voulons lire les plaques d'immatriculations.

Installation du logiciel OpenALPR sur Windows effectué.
Test avec un vidéo d'une plaque, le logiciel reconnait bien la plaque. Enregistre la plaque sur le cloud sur le site OpenALPR et ensuite j'ai exporté les résultats en format .csv donc en fichier texte qui peut être lu par des tableaur.


commande : curl -X POST -F image=@/car1.jpg 'https://api.openalpr.com/v2/recognize?recognize_vehicle=1&country=us&secret_key=sk_DEMODEMODEMODEMODEMODEMO'
http://doc.openalpr.com/cloud_api.html 



## sources :
https://fr.wikipedia.org/wiki/Reconnaissance_optique_de_caractères
https://fr.wikipedia.org/wiki/Lecture_automatique_de_plaques_minéralogiques 