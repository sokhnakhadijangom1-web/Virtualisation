# Projet 3 — Réseau virtuel isolé (labo de test)
Le projet consiste à créer un réseau virtuel isolé dans VMware Workstation, puis à y connecter deux machines virtuelles Windows 11. Le réseau VMnet3 utilise l’adresse 192.168.50.0 avec le masque 255.255.255.0, sans serveur DHCP. Les deux machines reçoivent des adresses IP fixes (192.168.50.10 et 192.168.50.20) et n’ont pas de passerelle.
## 1. Créer un commutateur/réseau virtuel interne
![Capture d'écran 2026-10-07 090255](https://hackmd.io/_uploads/rklXgdXsGx.png)
Dans VMware Workstation,j'ouvre edit puis  virtual network editor .
![Capture d'écran 2026-10-07 090341](https://hackmd.io/_uploads/H1DdgdXifg.png)
je clique sur change settings puis j’attends
![Capture d'écran 2026-10-07 090356](https://hackmd.io/_uploads/rkgTgu7ife.png)
je clique sur add network pour créer un nouveau réseau, VMnet3.Je désactive  use local DHCP service to distibute ip address to vms afin de configurer le réseau comme suite:
* Network:192.168.50.0
* Mask:255.255.255.0

![Capture d'écran 2026-10-07 090517](https://hackmd.io/_uploads/H1SWZuQsGx.png)
je clique sur ok puis j’attend la création![Capture d'écran 2026-10-07 090758](https://hackmd.io/_uploads/BkLYMdXoGx.png)

## 2.Connecter au moins 2 VM à ce réseau.
j’ai choisis la vm qui se nomme windows 11x64 et son clone numéro 1.
![Capture d'écran 2026-10-07 092303](https://hackmd.io/_uploads/rJkw_dQofg.png)
Commancons par le clone .

![Capture d'écran 2026-10-07 092630](https://hackmd.io/_uploads/HyUlcumjMg.png)

D’abord  on démarrer la VM puis on ouvre  VM puis settings puis network adapter et on sélectione custom et  VMnet3(host-only).Après ce changement on va sur la vm.
![Capture d'écran 2026-10-07 093557](https://hackmd.io/_uploads/r1bk5u7szx.png)
on va sur le panneau de configuration
![Capture d'écran 2026-10-07 093614](https://hackmd.io/_uploads/Syv7c_XoGl.png)
on clique sur réseau et internet
![Capture d'écran 2026-10-07 093626](https://hackmd.io/_uploads/SkrIcu7ifl.png)
on clique sur centre réseau et partage
![Capture d'écran 2026-10-07 093645](https://hackmd.io/_uploads/SJ8tqumsGe.png)
![Capture d'écran 2026-10-07 093719](https://hackmd.io/_uploads/SJO59dmsfg.png)
![Capture d'écran 2026-10-07 094103](https://hackmd.io/_uploads/S1Idi_Xife.png)
![Capture d'écran 2026-10-07 094124](https://hackmd.io/_uploads/rkdFjuXoGe.png)

on va sur ethernet0,puis sur propriétés et encore sur propriété et on configure l’addresse IP(192.168.50.10) et le Mask(255.255.255.0) sans passerelle. On vérifie ensuite sur détail après la sauvegarde.
on fait la même chose pour windows 11x64.
![Capture d'écran 2026-10-07 094308](https://hackmd.io/_uploads/Hk4M2dXjGx.png)
![Capture d'écran 2026-10-07 094340](https://hackmd.io/_uploads/HyrQ2uQoMl.png)
je configure l’addresse ip(192.168.50.20) et le Mask(255.255.255.0) puis je vérifie sur détail.
Après ces configurations,on vérifie si elles pinguent entre elle.
![Capture d'écran 2026-10-07 102337](https://hackmd.io/_uploads/HkJLEFQjMg.png)
![Capture d'écran 2026-10-07 103152](https://hackmd.io/_uploads/HyBY4KXjzl.png)
![Capture d'écran 2026-10-07 103252](https://hackmd.io/_uploads/BJD5EFmsMe.png)
on voit que :
* le clone pingue windows,
* le ping entre inetrne et la vm ne fonctionne pas 
*  le ping entre celui de google et de la vm ne fonctionne pas.
De plus après avoir vérifier en tapant ipconfig sur la console ,on fait la meme chose avec windows 11x64
![Capture d'écran 2026-10-07 103333](https://hackmd.io/_uploads/S11XLF7ifg.png)
![Capture d'écran 2026-10-07 103355](https://hackmd.io/_uploads/SJ9BLYmjGl.png)

![Capture d'écran 2026-10-07 103415](https://hackmd.io/_uploads/BJ8LIY7izx.png)
![Capture d'écran 2026-10-07 103436](https://hackmd.io/_uploads/SJXdUtQofl.png)

Que ce soit window 11x64 et le clone ils pinguent entre eux,ne sont pas connectées à internet et la configuration est conforme. En conclusion,les deux VM sont dans un réseau isolé.


## 3. le schéma réseau 
Voir le schéma en cliquant sur le lien Excalidraw ci-dessous:

https://excalidraw.com/#json=XVgl-ZPDhcl1JYpSI2znw,qdTufdm7iE75TtaMbZQ_7Q

 ## 4. les règles d'isolation.
 
| Communication         | Autorisée ? | Règle                      |
| --------------------- | ----------- | -------------------------- |
| VM1 ↔ VM2             |  Oui       | Les VM peuvent communiquer |
| VM1 → Internet        | Non       | Internet bloqué            |
| VM2 → Internet        |  Non       | Internet bloqué            |
| VM1 → réseau physique |  Non       | Réseau physique isolé      |
| VM2 → réseau physique |  Non       | Réseau physique isolé      |
| Passerelle            |  Aucune    | Pas de sortie du réseau    |

**Conclusion** : les deux machines virtuelles communiquent sur un réseau virtuel isolé, sans accès à Internet ni au réseau physique.

**Petite précision technique**: avec un réseau VMware Host-only, l’hôte peut généralement communiquer avec les VM via son adaptateur virtuel.
