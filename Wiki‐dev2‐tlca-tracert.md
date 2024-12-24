# Context 


"Consignes
Le script doit prendre en argument une URL ou une adresse IP, et fournir en output la liste des adresses IPs des différents sauts du chemin IP.
Le script doit posséder deux options :

    une option "-p"/"--progressive" qui, au lieu d'afficher la liste lorsque le traceroute est terminé (mode par défaut), permet de les afficher au fur et à mesure. (suggestion : utliser subprocess.Popen pour cette étape plutot que subprocess.run())
    une option "-o"/"--output-file" qui prend un nom de fichiers en paramètre. Le résultat du traceroute sera enregistré dans ce fichier.
"
source : consignes tlca

# Réalisation avec codéium 

Pour l'aide à la réalisation de ce programme j'ai utiliser codéium (copilot like) qui ma permit de rédigé sans faute les parties les plus prédictible de mon code en relations avec ce que j'était entrains de taper celui-ci me suggérant en temps réelle il est difficile de refuser certaines des proposition faites quand elle semblais pertinent notamment pour les paramètre des fonctions !

j'ai également demander a chatgpt comment détecter mon os facilement et j'ai donc adapter les commandes selon l'os!

### NOTE SUR LA TENTATIVE N°2:

j'ai également dans cette 2eme tentative ajouter une expression régulière , celle ci n'est pas a mon origine mais est obtenue par chatgpt : 
```
    ip_pattern = r'\b(?:\d{1,3}\.){3}\d{1,3}\b' 

```
voici celle que j'avais écrite : `r'\d+\.\d+\.\d+\.\d+'` je savais que celle ci n'était pas optimale car 0199.888.772227.1 serais passer pour une ip valide, j'ai donc demander a chatgpt de m'en donner une meilleur ce qu'il ma retourner permet en effet de limiter avec des frontière \b les ip et il y fait un modèle qu'il applique aux différent partie de l'expression , il va par exemple vérifier pour chaque expression entre les point; les frontières de mots (\b) pour s'assurer que l'adresse IP est un mot isolé, et limite chaque segment de l'IP à 1 à 3 chiffres (\d{1,3}).

note : `r'\b((25[0-5]|2[0-4][0-9]|1?[0-9]?[0-9])\.){3}(25[0-5]|2[0-4][0-9]|1?[0-9]?[0-9])\b'
`

il m'avait également proposé ceci pour vérifier que les segment de l'ip soit comprise entre 0 et 255 mais vue que on analyse concrètement les résultats de la commande tracert j'ai trouvé cela excessive car je ne voit pas tracert données des ip avec des octet qui dépasserais la valeur normale .
 

# Lien vers la ressource vidéo 

### NOTE SUR LA TENTATIVE N°2:

J'ai échouer à présenter une première version de ce code qui répondais aux consignes ; j'ai donc modifier le code pour lui ajouter / répondre à la remarque qu'il ma été fournit a savoir : "Ton output n'est pas correct, il est demandé d'afficher la liste des IPs, pas l'output de traceroute."
Ceci est donc le fonctionnent viser dans la tentative n°2, j'ai ajuster le code pour le rendre plus ergonomique , ajouter quelques detection d'erreurs supplémentaire et surtout trier les résultat du traceret pour n'afficher que la liste des ip obtenues )
  

Non commenter tentative n°1 (version du Publié le mer. 18 déc. 2024): 

- https://youtu.be/MgQHPB5txV4

Commenter tentative n° 2:

- https://www.youtube.com/watch?v=hqyekTJabks


Note: dans la vidéo pour ne pas que la vidéo soit trop long je n'ai pas été dans le détaille du code et de la gestion d'erreurs dans celui-ci , le code se trouve ici pour de plus ample analyse: [code-github](https://github.com/Ajkll/dev2_tlca_tracert/blob/main/tracert.py)

j'ai tester les erreur avec des exception pour notamment détecter si le subprocess créer une erreur ou si l'os utiliser n'est pas bon , je léve une erreur personnaliser , j'ai fait du code préventive pour avoir un message en console si la commande tracert a échouer (la fonction tracert), ect ..

Pour les options je n'ai pas présenter dans la vidéo tout les cas de figures et j'ai oublier de présenter l'option -t qui attends simplement l'ip ou l'url viser .


