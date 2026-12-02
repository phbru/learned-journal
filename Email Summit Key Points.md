- Niveau Marketing: don't overeach
- -  New DKIM(2) and DMARC 
- Google .. some change
	- SPF not much useful anymore
	- IPs are not looked at a lot anymore
	- Domain has the reputation now
- Validation ne peut pas être juste un point: Il faut valider le DMARC en continue


- Respecter les timezone des endroits où on envoie
- Avoir des stats par domaines de réception et pouvoir faire pause par domaine

- Impact du contenu sur Sent/Delivered : 
	- Essentiellement le contenu n'a pas vraiment d'impact sur la livraison
	- Le plus important c'est la réputation du domaine


- Monitoring : 
	- Il faut monitorer dans le temps, pas juste un point
	- Si on détecte un problème de délivrabilité, oui mettre en pause, mais pas nécessairement mettre sans dessus-dessous : ça arrive que les systèmes de filtres plantent. Dans ce cas-là il faut juste attendre et voir si le problème se résorbe


- Open/Click : on le sait déjà, mais assez martelé dans les différentes présentations : ca ne veut pas dire que le client a ouvert le email
	- Point de vu marketing, on s'en fout. On doit simplement avoir d'autres metriques
	- Et on continue à monitorer, car si ca change drastiquement, ca veut dire que quelque chose se passe
	- Pour nous, il n'y a pas vraiment de remplacement
- Ce qu'on peut conclure d'un Open: le email a atteint le mailbox. 
	- Ce n'est pas le cas 
-Si on regarde les clicks rendu dans la page, on peut s'assurer que la personne a un comportement humain


Intéressant pour clientèle Octav:
- CyberImpact screen tous les nouveaux clients pour s'assurer que le domaine a une réputation acceptable