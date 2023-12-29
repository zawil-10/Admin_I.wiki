# Situation 1            
## Symptôme    
Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.   
### Première manipulation    
Mettre en marche l'ensemble des serveurs distincts (DHCP, Resolver, SOA, Mail )  

**Collecte de données**  
État vérifié des serveurs HHCP et MAIL à l'aide des commandes (ps -A et netstat -nltp) : OK     
Ping réussi vers 192.168.0.2 depuis le serveur pour confirmer la connectivité avec le serveur mail : OK   
Tentative d'envoi d'un email via Mutt depuis le poste client 1 sous l'utilisateur toto : Échec de la session SMTP    
![image](https://github.com/zawil-10/Admin_I/assets/104717728/e65ad272-e337-4249-8066-f25cca057839)  

**Observations**   
La connexion au serveur est bonne. Comme le problème concerne l'envoi d'e-mails, cela indique probablement un problème de configuration avec Postfix, qui est probablement à l'origine du souci  

**Souligner le problème **   
Une erreur est repérée dans le fichier de configuration main.cf à la ligne dédiée à l'adresse du réseau  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/ecf84fef-d665-49aa-af08-15819c3cbd7c)  
Étant donné que l'adresse du réseau autorisant les connexions SMTP est définie comme 182.168.0.0/24, les clients situés sur le réseau 192.168.0.0/24 ne peuvent pas établir de connexion avec Postfix sur le serveur, empêchant ainsi l'envoi de courriels  

**Résolutions**  
Modifier l'adresse dans la section 'mynetworks' en remplaçant par 192.168.0.0/24. Ensuite, redémarrer le serveur pour valider la mise à jour de la configuration et tester l'envoi d'un nouvel e-mail.  
Ensuite, de retour sur le poste client, nous passons à l'utilisateur toto et répétons la commande Mutt pour envoyer un courriel à l'adresse mail tutu@formation.lab. Le résultat obtenu confirme la réussite de l'envoi du courrier électronique   
![image](https://github.com/zawil-10/Admin_I/assets/104717728/23a27c4b-be4a-44a3-876d-501456695b28)   

Ensuite, je tente d'envoyer des e-mails entre ces deux utilisateurs pour vérifier que la communication entre eux est établie.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/f3dcfb48-20ff-4b97-a912-0d460d5b8988)  

![image](https://github.com/zawil-10/Admin_I/assets/104717728/46e5931e-685f-4a8d-97bb-cc652abfadad)  

# Situation 2      
## Symptôme     
Les employés se plaignent de ne pas savoir consulter leurs mails via mutt    

  


 


    