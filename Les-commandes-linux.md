## cd  (change directory)
`cd ..` (du répertoire courant vers le répertoire parent)  
`cd /`  (répertoire racine)  
`cd -`  (répertoire précédent)  
`cd ~`  (revenir au répertoire home)  
`cd /home/utilisateur/dossier` (chemin à accéder)

## ls  (liste)
`ls `   (répertoire courant)  
`ls -a` (affiche le contenu 'caché')  
`ls -l` (affiche la version longue)  

## cp  (copy)
`cp t.txt p.txt ` (copie un fichier du répertoire courant à un autre fichier)  
`cp t.txt test`   (copie un fichier d'un répertoire à un autre)  
`cp -R test pest` (copie un répertoire)  

## mv (move)
`mv test ~/pest` (déplace des fichiers ou répertoires sans les renommer)  
`mv test pest`   (renomme des fichiers ou répertoires (ici du test en pest))  

## mkdir (make directory)
`mkdir wiki` (crée un répertoire wiki)  
`mkdir -p wiki/piki` (crée un sous-répertoires)  

## chmod 
_(u=user/utilisateur; g=group; o=others/autres; r=read/lire; w=write/écrire; x=execute/exécution)_  
`chmod o+r` (permet les autres à lire)  
`chmod u+w, go+r` (permet à utilisateur d'écrire et groupe et autres à lire)  

## touch 
`touch t.txt` (crée un fichier t.txt)  

## rm (remove) **(ATTENTION)**
`rm test`   (supprime un fichier)  
`rm -rf pest` (supprime le dossier du répertoire)  

## man 
`man rm` (affiche des informations sur la commande rm)  

## rmdir (remove directory)
`rmdir wiki` (supprime le répertoire wiki)  

## pwd (present working directory)
`pwd` (affiche le chemin absolu du répertoire actuel)  

## grep
`grep brol t.txt` (prend les phrase dans le fichier t.txt qui contient le mot brol)  


## nano
`nano t.txt` (ouvre un éditeur de texte pour le fichier t.txt)


[La commande clear](https://github.com/He202120/Cheatsheet-linux/wiki/Les-commandes-de-base#la-commande-clear)
Permet de nettoyer l'interface de commande
clear