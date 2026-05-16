# TP : Analyse Dynamique d'une Application Android avec MobSF

## Objectif
L'objectif de ce TP est de configurer un environnement d'analyse de malware/vulnérabilités sur Android et d'effectuer une analyse dynamique de l'application `DivaApplication.apk` en utilisant **MobSF (Mobile Security Framework)**.

## Étape 1 : Lancement de l'émulateur Android
Pour que MobSF puisse interagir avec l'émulateur (installer des certificats, injecter des scripts Frida, etc.), il est nécessaire de lancer l'AVD (Android Virtual Device) avec les droits d'écriture sur le système.

On liste d'abord les AVD disponibles, puis on lance l'émulateur cible (ici `Pixel_3_XL`) avec les options `-writable-system` et `-no-snapshot` :

![Lancement de l'émulateur](4.png)

## Étape 2 : Préparation de l'environnement avec ADB
Une fois l'émulateur démarré, nous devons nous assurer qu'il est bien détecté et le configurer pour qu'il accepte les modifications système de MobSF. 
Les commandes suivantes permettent de passer en mode root et de remonter la partition système en lecture/écriture :
- `adb devices` (vérification)
- `adb root`
- `adb remount`

![Configuration ADB](3.png)

## Étape 3 : Analyse Statique avec MobSF
Avant de passer à l'analyse dynamique, l'application `DivaApplication.apk` est soumise à MobSF. Le tableau de bord affiche les informations générales du fichier (MD5, SHA1, SHA256), le score de sécurité, ainsi que les composants exportés (Activités, Services, Fournisseurs de contenu) qui représentent une surface d'attaque potentielle.

![Analyse Statique MobSF](1.jpg)

## Étape 4 : Analyse Dynamique
Une fois l'analyse statique terminée, on lance l'analyse dynamique. MobSF se connecte à l'émulateur configuré précédemment.
L'interface de l'analyseur dynamique permet de :
- Surveiller l'écran de l'appareil en temps réel.
- Capturer et intercepter le trafic HTTP(S).
- Utiliser et éditer des scripts **Frida** pour contourner les protections (SSL Pinning Bypass, Root Detection Bypass, etc.) ou pour monitorer les API en temps réel.

![Analyse Dynamique MobSF](2.jpg)

---
*Fin du README.*
