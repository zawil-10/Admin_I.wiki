# Contexte:
Le site web interne de l'entreprise que vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?    

### Première situation   
D'abord, nous démarrons toutes les machines du réseau. Ensuite, nous procédons à la collecte des symptômes en vérifiant le fonctionnement habituel des différentes machines. Nous tentons également d'accéder au site internet en utilisant la commande :  links http://www.formation.lab
![image](https://github.com/zawil-10/Admin_I/assets/104717728/5d0f3b96-3938-42e4-952b-177cf85943c6)  
Nous constatons l'indisponibilité d'accès au site. Afin de mieux comprendre ce qui se passe, nous allons effectuer une capture Wireshark sur le client-1.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/e95b53e1-2ed1-4324-be28-580a7445c200)
**collecte des symptômes**  

Il est clair qu'après l'utilisation de la commande links, aucune page n'est trouvée et une erreur "Connexion refusée" apparaît. Cette situation est confirmée dans la trace Wireshark où l'adresse du directeur (IP=192.168.0.16) tente de contacter le serveur WWW (IP=192.168.0.4). En analysant de manière plus détaillée une trame spécifique que le serveur WWW renvoie au directeur, on observe que le serveur WWW envoie continuellement les flags (RST, ACK). Le flag ACK indique que le serveur a bien reçu les demandes du directeur, mais il envoie ensuite un flag RST, ce qui signifie que la connexion est interrompue.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/80fcd427-6bf2-4968-9b3e-c9813b75693f)  
Nous allons examiner le côté du serveur web et constatons qu'Apache ne démarre pas.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/14ea14f9-6618-4cdc-999b-5e736939ed44)
Nous constatons qu'il y a une erreur du côté du serveur Apache, ce qui m'a amené à exécuter les commandes suivantes :









