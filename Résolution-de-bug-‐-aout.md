# Rapport de résolution de bug

- **Auteurs du rapport :Aerts Justin
- **Lien vers l'issue GitHub du bug considéré : https://github.com/Caribouspatial/ADMINII_Aerts_Justin/issues/1

## 1. Retour sur la reproduction du bug

- Le bug concerne le conteneur BIND9 (image `internetsystemsconsortium/bind9:9.18`) construit à partir de la structure (Dockerfile + `named.conf` + `zone/l1-5.zone`) fournie dans le TP4 dans un repository créé pour l'occasion.

- Aucune adaptation nécessaire par rapport à l'énoncé du bug report.

## 2. Analyse du problème

Symptômes et étapes rapportés dans le bug report d'origine, à reproduire et documenter sur votre propre infrastructure :

### Symptôme 1: Le conteneur ne démarre pas et s'éteint silencieusement

- **Schéma** 

  ```
  /troubleshooting

  ---- named.conf

  ---- Dockerfile

  ---- zone

  ---- ---- l1-5.zone
  ```
<img width="1907" height="406" alt="Capture d&#39;écran 2026-08-28 203752" src="https://github.com/user-attachments/assets/50ad7aba-845b-4ad8-8c9e-ed1024c272c5" />

<img width="1916" height="72" alt="Capture d&#39;écran 2026-08-28 204235" src="https://github.com/user-attachments/assets/ae9d4c5e-90e7-4bfa-b5a8-aee6fb4b68f0" />

<img width="1912" height="632" alt="Capture d&#39;écran 2026-08-28 204257" src="https://github.com/user-attachments/assets/ed5d6ff1-44d9-43c1-b538-80ac5391259d" />

- Le conteneur n'apparaît pas dans `docker ps` mais apparaît dans `docker ps -a` avec le statut ` Exited (1)`.
- **Conclusion :** la construction du container se fait, mais il casse au démarage.

### Symptôme 2: Le log docker a une nouvelle entrée

- **Commande :**
  ```
  docker logs dns
  ```
<img width="1912" height="757" alt="image" src="https://github.com/user-attachments/assets/8e912b52-1a3a-4bc5-9710-052cf9fae1fa" />

- **Conclusion :** le problème doit être lié avec la configuration du fichier named.conf que l'on a créer.

### Validation de l'hypothèse via `named-checkconf`

- **Commande :** exécution d'un conteneur temporaire basé sur la même image, avec le `named.conf` monté en bind-mount, pour isoler le problème de configuration indépendamment du build complet :

  ```
  docker run -it --rm --entrypoint /bin/sh --mount type=bind,source=$(pwd)/named.conf,target=/etc/bind/named.conf internetsystemsconsortium/bind9:9.18
  Puis dans le conteneur:
  /# named-checkconf /etc/bind/named.conf
  ```

<img width="1917" height="110" alt="image" src="https://github.com/user-attachments/assets/5286d2c8-3608-4d72-8222-d6942de38dd3" />

- **Conclusion :** la ligne 3 du fichier `named.conf` (l'option `versions "not currently available";` qui fait partie de la configuration donnée dans le TP 4) n'est pas reconnue par cette version de BIND9 et casse le démarrage.

## 3. Explication du problème

Le fichier `named.conf`` contient l'option `versions "not currently available";`, qui n'est pas une option supportée par la version 9.18 de BIND9 utilisée dans l'image `internetsystemsconsortium/bind9:9.18`. Le parseur de configuration rejette le fichier entier et le processus `named` se termine immédiatement avec un code d'erreur (`Exited (1)`), sans qu'aucun service DNS ne soit jamais réellement lancé. C'est pourquoi le conteneur apparaît comme créé (`docker ps -a`) mais jamais comme actif (`docker ps`).

## 4. Correction du bug

1. Supprimer la ligne `versions "not currently available";` du bloc `options {}` dans `named.conf`.

<img width="708" height="407" alt="image" src="https://github.com/user-attachments/assets/20e722e9-d1a4-4bb0-90cc-be0ddfd2b7a0" />

2. Supprimer l'ancien conteneur défaillant :
   ```
   docker rm dns
   ```
3. Reconstruire l'image avec la configuration corrigée :
   ```
   docker build -t troubleshoot-dns .
   ```
4. Relancer le conteneur :
   ```
   docker run -d --name=dns -p 53:53/udp -p 53:53/tcp troubleshoot-dns
   ```
## 5. Validation

1. `docker ps` — résultat attendu : le conteneur `dns` apparaît avec un statut actif (`Up`).

<img width="1917" height="567" alt="image" src="https://github.com/user-attachments/assets/2d0ef694-b320-4738-b98d-dff4db9a37cc" />

2. `dig @localhost www.l1-5.ephec-ti.be` résultat attendu : réponse avec un statut `NOERROR` dans le header, et l'enregistrement `A` correspondant à l'IP du VPS renvoyé dans la section `ANSWER`.

<img width="1087" height="502" alt="image" src="https://github.com/user-attachments/assets/fcbea2a1-abfc-4258-988c-00c5ffc35ec6" />