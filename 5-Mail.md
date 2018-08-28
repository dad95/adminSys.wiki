**1. Installation d'un conteneur pour le mail** : 
* `docker pull tvial/docker-mailserver:latest`

**2. Installation de docker-compose et autres composants nécessaires au fonctionnement du mail** : 
* `sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; sudo chmod a+x ./setup.sh`
* `sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist`
* `sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist`
* `sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose`

**3. Activation des antispam, de l'antivirus et de fail2ban** : (la modification est à faire dans les fichier .env et docker-compose.yml)
* `environment: ENABLE_SPAMASSASSIN=1`
* `environment: ENABLE_CLAMAV=1`
* `environment: ENABLE_FAIL2BAN=1`

**4. Allouer les permissions au docker-compose pour lui fournir l'accès aux fichiers désirés** : 
* `sudo chmod +x /usr/local/bin/docker-compose`

**5. Ajouter une adresse mail** : 
* `sudo ./setupsh email add contact@gauthier.ephec-ti.be MDP`

**6. Création de la clé dkim** : 
* `sudo ./setup.sh config dkim`

**7. Ajout de la clé dans le fichier /config/opendkim/keys/gauthier.ephec-ti.be/mail.txt** .