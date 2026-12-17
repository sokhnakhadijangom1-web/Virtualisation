# Projet 2 — Snapshots et plan de reprise d'une VM critique
## 1. Présentation
Nous allons créer à partir des snapshots à l'aide d'une VM teste dans laquelle s'y trouve une application simple à installer.

## 2. Préparation de l'environnement de travail.
on va sur vmworkstation puis on crée une vm avec l’iso windows ensuite on configure la vm
![Capture d'écran 2026-10-05 103341](https://hackmd.io/_uploads/HyESqMziGg.png)
![Capture d'écran 2026-10-05 103603](https://hackmd.io/_uploads/r1KLcMzize.png)
![Capture d'écran 2026-10-05 103718](https://hackmd.io/_uploads/B1_DqMGsMe.png)
![Capture d'écran 2026-10-05 103819](https://hackmd.io/_uploads/rJyK5zfiGx.png)
![Capture d'écran 2026-10-05 104003](https://hackmd.io/_uploads/Bk0t9fzofx.png)
![Capture d'écran 2026-10-05 104049](https://hackmd.io/_uploads/B1R59fzize.png)
![Capture d'écran 2026-10-05 104150](https://hackmd.io/_uploads/By025zMiGg.png)
Après les configuration et les mises à jour,on obtient l’écran d’acceuil
![Capture d'écran 2026-10-05 182717](https://hackmd.io/_uploads/SyoyszfoMx.png)
on met le mot de passe puis on installe les tools
![Capture d'écran 2026-10-06 090337](https://hackmd.io/_uploads/H12JJ7zofx.png)
on clique sur windows +R puis on tape D:\setup.exe
![Capture d'écran 2026-10-06 090439](https://hackmd.io/_uploads/H1Z8xQMjfx.png)
on clique sur installer puis on attend
![Capture d'écran 2026-10-06 090606](https://hackmd.io/_uploads/HkLdgmziMx.png)
on clique sur suivant 
![Capture d'écran 2026-10-06 090625](https://hackmd.io/_uploads/HJPcgmGjGx.png)
on choisie sur typique 
![Capture d'écran 2026-10-06 090639](https://hackmd.io/_uploads/BJUal7fjfx.png)
on clique sur installer 
![Capture d'écran 2026-10-06 090659](https://hackmd.io/_uploads/BkuxZQzjze.png)
puis on attend
![Capture d'écran 2026-10-06 091953](https://hackmd.io/_uploads/HkOBWQzifx.png)
après l’attente,on clique sur installer puis on redemarre la machine
![Capture d'écran 2026-10-06 092015](https://hackmd.io/_uploads/BkzqZ7fjze.png)
on attend le démarrage
![image](https://hackmd.io/_uploads/HyMR-mGoGl.png)
puis on retourne sur le bureau et on installe une application simple et mon choix est 7-Zip
![Capture d'écran 2026-10-06 095742](https://hackmd.io/_uploads/B1LBh7fsfl.png)
on va sur edge puis on tape 7-zip ensuite
![Capture d'écran 2026-10-06 095831](https://hackmd.io/_uploads/Sy__2QzjMe.png)
on sélection 64-bit windows x64 .exe puis on attend le téléchargement
![Capture d'écran 2026-10-06 095903](https://hackmd.io/_uploads/SkW40Xfjzl.png)
on appuit sur oui puis on attend 
![Capture d'écran 2026-10-06 100014](https://hackmd.io/_uploads/HkHqAmMsGg.png)
Après l’installation on clique sur close et on regarde sur le bureau
![Capture d'écran 2026-10-06 100041](https://hackmd.io/_uploads/BJk8yEzsMe.png)
on crée un dossier que l’on renomme projet 2 puis dans ce dossier je crée un document texte 
![Capture d'écran 2026-10-06 100452](https://hackmd.io/_uploads/HJQ61Vfozg.png)
![Capture d'écran 2026-10-06 100442](https://hackmd.io/_uploads/Hyy0kNzszx.png)
![Capture d'écran 2026-10-06 100521](https://hackmd.io/_uploads/HkoAyVGofx.png)


Prendre un snapshot avant une modification volontaire (ex. installation d'une mise à jour).
## 3. Snapshot
Après toute cette préparation de la VM,on prendre un snapshot 

![Capture d'écran 2026-10-06 102848](https://hackmd.io/_uploads/rJZCZEfoGe.png)
on va sur VM puis sur snapshot et on clique sur take a snapshot puis je le renome snapshot avant modification

![image](https://hackmd.io/_uploads/BkT3W4fizg.png)
j’attend la sauvegarde 
![image](https://hackmd.io/_uploads/HkPSEEfsGx.png)
Après la sauvegarde,on retourne sur le bureau

## 4.Simuler un incident (suppression de fichier, panne applicative)
 on va simuler un incident et celui que j’ai choisis est la suppresion du fichier important.txt
 ![image](https://hackmd.io/_uploads/SyfYSVfjGx.png)
je supprime le fichier

## 5.Restaurer la VM à partir du snapshot. 
https://1drv.ms/v/c/1ecccc70aef0227f/IQBVGzeRtsqaQqFiPcoKp-eRAVrt3H0hr1CjbKsiSJ1viSY?e=02Hcvb 

## 6.Mesurer le temps de restauration
le snapshot a commencé 10h52 et s’est terminé à 10h59 car certain dossier du snapshot etait vérrouillé donc je devais les supprimer.

## Résumer du projet 2 

### 1. Présentation

VM Windows 11 utilisée pour tester la restauration
d'une machine virtuelle après un incident.

Application installée : 7-Zip

### 2. État initial

- Windows 11 fonctionnel
- 7-Zip installé
- important.txt présent
- Snapshot créé avant l'incident

### 3. Snapshot

Nom : Avant incident - Windows 11 + 7-Zip



### 4. Incident simulé

Le fichier important.txt a été supprimé volontairement.



### 5. Restauration

La VM a été restaurée à partir du snapshot.


Le fichier important.txt est de nouveau présent.

### 6. Temps de restauration

| Élément | Résultat |
|---|---|
| Début | 10:52 |
| Fin | 10:59 |
| Durée | environ 7 min  |

### 7. Plan de reprise

#### RTO
Objectif : restaurer la VM en moins de 10 minutes.

#### RPO
Objectif : limiter la perte de données au dernier snapshot.

#### Procédure
1. Identifier l'incident.
2. Arrêter l'application si nécessaire.
3. Sélectionner le snapshot valide.
4. Restaurer la VM.
5. Redémarrer Windows.
6. Vérifier 7-Zip et les fichiers.
7. Confirmer que le service fonctionne.

## 8. Conclusion

La restauration à partir du snapshot a permis de
récupérer l'état fonctionnel de la VM après l'incident.


