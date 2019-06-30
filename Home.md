Welcome to the moulin wiki!

Mathias a tellement parlé du jeu du moulin !  
Après.... des années... j'ai appris le jeu.  
Juste assez pour en faire un petit projet.  

Le but de ce projet est de modéliser la mécanique simple de ce jeu d'une façon élégante en java.  
Je m'amuse sur ce projet pendant mes allers et retours en train du travail.  

La première version fonctionnelle du jeu avait le plus strict minimum de classes.  
Mon seul regret est de ne pas avoir commencé à committer plus tôt les versions intermédiaires du code.  

Par exemple, la classe "Game" a passablement évolué sans que ce soit visible dans l'historiques des commits.  
Cette classe applique les règles de jeu et pilote les interactions avec le joueur.  
Au début, l'affichage en texte du jeu y était directement codé.  
Aussi, l'input d'où jouer y était aussi codé.  

C'est un peu après que j'ai ajouté le concept de game handler.  
Je tente de compenser ces lacunes de raisonnements évolutifs en itérations par l'ajout de commentaires.  
L'idée est donc de partir de rien d'autre que java "vanille" et faire avancer par petits pas le jeu.
