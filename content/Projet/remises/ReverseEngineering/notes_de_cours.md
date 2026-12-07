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

## Différence développement - reverse engineering

Dans le développement logiciel classique, le développeur écrit du code source dans un
langage comme le C ou le Java. Ce code est ensuite compilé pour produire un programme
exécutable en binaire, que l'ordinateur peut exécuter. Le développeur connaît donc
parfaitement le fonctionnement de son programme puisqu'il l'a lui-même conçu.

Le reverse engineering fait le chemin inverse. On part du binaire, sans avoir accès au code
source, et on essaie de comprendre ce que fait le programme. Comme la compilation fait perdre
beaucoup d'informations (noms de variables, commentaires, structure du code), il est
impossible de retrouver exactement le code original. On obtient plutôt une approximation
qu'il faut interpréter.

Développement : code source → compilation → binaire
Reverse engineering : binaire → désassemblage / décompilation → compréhension

## Pourquoi faire du reverse engineering

Le reverse engineering est utilisé dans plusieurs contextes en informatique.

**Analyse de malwares** : lorsqu'un virus ou un rançongiciel est découvert, les chercheurs en
sécurité n'ont évidemment pas accès à son code source. Ils doivent analyser le binaire pour
comprendre ce qu'il fait, comment il se propage et comment le neutraliser. Par exemple, en
2017, l'analyse du rançongiciel WannaCry a permis de découvrir un « kill switch » qui a
ralenti sa propagation.

**Recherche de vulnérabilités** : les experts en sécurité analysent des logiciels pour y
trouver des failles avant que des pirates ne les exploitent. Plusieurs entreprises offrent
d'ailleurs des récompenses (bug bounty) pour ce type de découverte.

**Interopérabilité** : pour qu'un logiciel puisse communiquer avec un autre ou lire ses
fichiers, il faut parfois comprendre un format ou un protocole non documenté. C'est ainsi que
le projet Samba permet à Linux de partager des fichiers avec Windows, ou que LibreOffice peut
ouvrir des fichiers Word.

**Maintenance de vieux logiciels** : certaines entreprises utilisent encore des programmes
dont le code source a été perdu ou dont le fournisseur n'existe plus. Le reverse engineering
permet de les corriger ou de les migrer vers une technologie plus récente.

**Jeux vidéo et émulateurs** : les créateurs de mods analysent les jeux pour les modifier, et
les émulateurs reproduisent le fonctionnement de vieilles consoles en étudiant leur matériel
et leur logiciel.

## Du code source au binaire

Pour comprendre le reverse engineering, il faut d'abord comprendre comment un programme est
créé. Le développeur écrit du code source dans un langage lisible par un humain. Ce code doit
ensuite être transformé pour que l'ordinateur puisse l'exécuter.

Pour un langage compilé comme le C ou le C++, cette transformation se fait en plusieurs
étapes. Le compilateur traduit d'abord le code source en **assembleur**, un langage de bas
niveau composé d'instructions simples (déplacer une valeur, additionner, comparer, sauter à
une autre instruction). L'assembleur est ensuite converti en **code machine**, une suite
d'octets que le processeur exécute directement. Le résultat final est un fichier binaire,
comme un `.exe` sous Windows ou un fichier ELF sous Linux.

Lors de cette transformation, beaucoup d'informations sont perdues : les noms de variables,
les commentaires et souvent les noms de fonctions disparaissent. Le compilateur peut aussi
réorganiser le code pour l'optimiser. C'est ce qui rend l'analyse d'un binaire C/C++
difficile.

Les langages comme le **Java**, le **C# (.NET)** ou le **Python** fonctionnent
différemment. Ils sont compilés en **bytecode**, un format intermédiaire exécuté par une
machine virtuelle (la JVM pour Java, le CLR pour .NET). Ce bytecode conserve beaucoup plus
d'informations, comme les noms de classes et de méthodes. Il est donc beaucoup plus facile à
décompiler : des outils comme jadx ou ILSpy peuvent produire un code presque identique à
l'original.

Code source (C) → Compilateur → Assembleur → Code machine (binaire)
Code source (Java) → Compilateur → Bytecode → Machine virtuelle

## Analyse statique et dynamique

Il existe deux grandes approches pour analyser un programme.

**L'analyse statique** consiste à étudier le programme sans l'exécuter. On utilise un
**désassembleur**, qui convertit le code machine en instructions assembleur lisibles, et un
**décompilateur**, qui tente de reconstruire un code ressemblant à du C. On peut ainsi
parcourir les fonctions, repérer les chaînes de caractères et comprendre la logique générale
du programme. L'avantage est qu'on peut analyser tout le code, même les parties qui ne
s'exécutent que rarement. C'est aussi plus sécuritaire, puisque le programme n'est jamais
lancé, ce qui est important lorsqu'on analyse un malware.

**L'analyse dynamique** consiste à exécuter le programme et à observer son comportement. On
utilise un **débogueur**, qui permet de mettre le programme en pause à un endroit précis
(point d'arrêt), d'exécuter les instructions une par une et de voir le contenu de la mémoire
et des registres. On peut aussi surveiller les fichiers ouverts ou les connexions réseau.
Cette approche permet de voir les vraies valeurs utilisées pendant l'exécution, ce qui est
souvent plus simple que de les deviner.

En pratique, on combine les deux : l'analyse statique donne une vue d'ensemble, et l'analyse
dynamique confirme ce qu'on a compris.

## Installation de Ghidra

<!-- Commandes d'installation (Java requis), lancement (~150 mots) -->

{{% notice info %}}
Ghidra est gratuit et open source, développé par la NSA.
{{% /notice %}}

## Premiers tests

### Hello world

<!-- Petit programme C, compilation avec gcc, ouverture dans Ghidra,
     comparer le code décompilé au code original (~250 mots) -->

### Trouver un mot de passe

<!-- Programme C qui vérifie un mot de passe codé en dur, le retrouver avec
     `strings` puis dans Ghidra (~200 mots) -->

## Commandes et outils usuels

<!-- strings, file, objdump -d, gdb, ltrace/strace (~150 mots) -->

## Les protections contre le reverse engineering

<!-- Obfuscation, packers, anti-debug (~150 mots) -->

{{% notice warning %}}
Aspects légaux : licences (CLUF), droit d'auteur, exceptions pour l'interopérabilité.
Ne faites du RE que sur des logiciels que vous avez le droit d'analyser.
{{% /notice %}}

## Reverse engineering et IA

Depuis l'arrivée de l'IA, le reverse engineering est devenu plus rapide et plus accessible.
Auparavant, il fallait analyser le code manuellement, ce qui pouvait prendre des jours, voire
des semaines, et demandait beaucoup d'expertise. Aujourd'hui, l'IA peut expliquer des
fonctions, renommer des variables et même se connecter à des outils d'analyse comme Ghidra
ou IDA Pro. Certaines analyses qui prenaient plusieurs jours se font maintenant en quelques
heures.

<!-- Ajouter : limites de l'IA (hallucinations, code obfusqué, besoin de vérifier) -->

{{% notice tip %}}
Toujours vérifier ce que l'IA explique en le comparant au code désassemblé.
{{% /notice %}}

## Intégration VS Code

<!-- Extensions utiles : Hex Editor, C/C++ (débogage GDB) (~100 mots) -->

## Alternatives à Ghidra

<!-- IDA Pro, Binary Ninja, radare2 / Cutter, x64dbg, jadx (Android),
     dnSpy/ILSpy (.NET) (~150 mots) -->
