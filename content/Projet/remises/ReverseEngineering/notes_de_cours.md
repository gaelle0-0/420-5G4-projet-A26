+++
title = "Notes de cours"
weight = 2
+++

# Le Reverse Engineering

Ici, on va voir le reverse engineering appliqué au logiciel, ce qui n'est qu'un
sous-ensemble de ce que couvre le reverse engineering. On va voir ce que c'est, pourquoi on
l'utilise, comment un programme passe du code source au binaire, et comment on peut faire le
chemin inverse avec des outils comme Ghidra. On va aussi aborder les protections utilisées
pour empêcher l'analyse, l'impact de l'intelligence artificielle sur le domaine, ainsi que
les aspects légaux à respecter. Le but est de comprendre comment analyser un programme dont
on n'a pas le code source.

## Qu'est-ce que le reverse engineering

Le reverse engineering, ou rétro-ingénierie en français, est une méthode qui tente
d'expliquer, par déduction et analyse systémique, comment un mécanisme, un dispositif, un
système ou un programme existant accomplit une tâche, sans connaissance précise de la
manière dont il fonctionne. Le reverse engineering s'applique notamment dans les domaines
de l'ingénierie mécanique, informatique, électronique, chimique, biologique et dans celui
du design.

## Différence entre développement classique et reverse engineering

Dans du developpement logiciel classique, un developpeur écrit du code source de facon traditionnel que ce soit dans n'importe quel language comme du c ou du Java. Le code qu'il vien d'écrire sera ensuite compilé pour produire un programme éxecutable en binaire qui va pouvoir être exécuter par l'ordinateur. Au finale, le dévelloppeur connait parfaitement le fonctionnement de son programme puisqu'il a tout concu lui-même.

Dans le reverse engineering, c'est complètement le chemin inverse qui est fait. Il faut d'abord partir du binaire puisequ'on a pas accès au code source puis on va ensuite essayer de comprendre ce que fait le programme. Puisque le code est refait à partir du binaire, la compilation fait perdre énormément d'information comme les nom de variables, les commentaires et la structure du code, il est donc impossible de retrouver exactement le code original. On va plutot obtenir une interprétatie de ce qui est supposer être le code source.

Développement : code source → compilation → binaire
Reverse engineering : binaire → désassemblage / décompilation → compréhension

## Pourquoi utilisé le reverse engineering

Il est utlise d'utiliser le reverse engineering dans plusieurs contexte différents d'informatiques:

**Analyse de malwares** : Il est utiliser en analyse de malware lorsqu'un virus ou ranconlogiciel est décourvert et que les chercheurs en sécurité doivent analyser le ninaire pour comprendre ce que fait le programme, comment il se propage et comment l'arrêter.

**Recherche de vulnérabilités** : Il est utilisé en recherche de vulnérabilité par les experts en sécurité qui analysent les logiciels pour trouver des failles et les corriger avant que des pirates ne les exploitent.

**Interopérabilité** : Il est utilisé pour l'interopérabilité afin que les logiciels qui communiquent avec d'autres ou qui doivent lire les fichiers, puissse comprendre un format ou un protocole non documenter. C'est comme ca que LibreOffice peut ouvrir des fichiers Word.

**Maintenance de vieux logiciels** : Il est utilisé pour la maintenance de vieux logiciel dont l'entreprise qui l'utilise n'a plus accès a son code source parce qu'il a été perdu ou encore parce que le fournisseur n'existe plus. Ca permet de corriger ces programmes ou de les migrers vers une technologie plus récente.

**Jeux vidéo et émulateurs** : Il est utilisé pour les jeux vidéos et émulateurs afin que les créateurs de mods analysent les jeux pour les modifers. Les émulateurs reproduisent le fonctionnement de vielles console en étudiant leur matériels et leur logiciel.

## Le processus du code source au binaire

Pour comprendre le reverse engineering, il faut comprendre le processus de créaion d'un programme. Un développeur écrit le code source dans un language qui est lisible par un humain. Ce code est ensuite transformer en code binaire pour être exécuter par un ordinateur.

Pour un language comme le c ou le c++, le processus se fait en plusieurs étapes. En premier, le compilateur traduit le code source en assembleur qui est un language de bas niveau et composer d'instructions simples. Ensuite, l'asssembleur est converti en code machine qui du code binaire que le processeur exécute directement. Finalement, on obtient un fichier binaire.

Pendant ce processus, plusieurs informations comme les nom de variables, les commentaires et les noms de fonctions, sont perdus. Le compilateur peut réorganiser le code pour l'optimiser. La perte d'information est en grande partie ce qui rend le reverse engineering difficile.

Pour les language comme le Java, le C# (.NET) ou le Python, c'est un peu différent. Ils sont compiler en bytecode qui est un format intermédiaire exécuté par une machine virtuelle (JVVM pour Java et CLR pour .NET). Le bytecode conserve beaucoup plus d'informations comme les noms de classe ou encore les noms de méthodes. Il rend donc la décompilation plus facile grâce aux informations en plus. Il y a des outils comme jadx ou ILSpy qui sont capables de reproduire un code qui va être presque identique à celui d'origine.

Code source (C) → Compilateur → Assembleur → Code machine (binaire)
Code source (Java) → Compilateur → Bytecode → Machine virtuelle

## Analyse statique et dynamique

Il y a deux approches principales pour analyser un programme.

**L'analyse statique** consiste à étudier le programme sans l'éxecuter. On utilise un désassembleur qui convertit le code machine en instructions assembleur lisibles pour nous et on utilise un décompilateur qui tente de reconstruire un code qui ressemble à du C. Avec ca, on peut parcourir les fonctions, repérer les chaines de caractère et comprendre la logique générale d'un programme. L'avantage de l'analyse statique c'est qu'on peut analyser tout le code, même ceux qui sont moins executer. Aussi, c'est plus sécuritaire parce qu'on a jamais à lancer le programme, ce qui sert énormément lors de l'analyse d'un malware.

**L'analyse dynamique** consiste à exécuter le prigramme et à observer ce qu'il fait. On utilise un débogueur qui permet de mettre en pause le programme en utilisant des points d'arrêt à des endroit précis, d'éxecuter les instructions une par une et de voir le contenu de la mémoire et du registres. Aussi, on peut surveiller les fichier ouvert ou les connexions du réseau. L'avantage de l'analyse dynamique, c'est qu'on peut voir les vraies valeurs utililsé pendant l'exécution, ce qui rend le travaille plus simple à comparer de juste deviner les valeurs.

Généralement, les deux sont utilisé : l'analyse staitque va nous donner une vue d'ensemble et l'analyse dynamique va nous confirmer ce qu'on a compris.

## Installation de Ghidra

## Premiers tests

### Exemple

## Commandes et outils usuels

## Les protections contre le reverse engineering

## Reverse engineering et IA

Depuis l'arrivée de l'IA, le reverse engineering est devenu plus rapide et plus accessible.
Auparavant, il fallait analyser le code manuellement, ce qui pouvait prendre des jours, voire
des semaines, et demandait beaucoup d'expertise. Aujourd'hui, l'IA peut expliquer des
fonctions, renommer des variables et même se connecter à des outils d'analyse comme Ghidra
ou IDA Pro. Certaines analyses qui prenaient plusieurs jours se font maintenant en quelques
heures.
