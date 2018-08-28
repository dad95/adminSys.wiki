**1. Installation de Inginx** : 
* `sudo docker run --name=nginx -d -p 80:80 -p 443:443 -v /home/gauthier/siteWeb:/usr/share/nginx/html:rw nginx`

**2. Création du dossier _site_** : 
* ce dossier contient 3 sous-dossiers : 
    * www ;
    * b2b ;
    * intranet.

**3. Configuration de Nginx** : 
    1. Rentrer dans le conteneur : `sudo docker exec -it nginx bash`
    2. modification du fichier _default.conf_ (situé dans /etc/nginx/conf.d/) : 
        * Site statique www : 
             `server{ listen 80;`
             `root /usr/share/nginx/html/www;`
             `index index.html index.htm wwwSite.html;`
             `server_name www.gauthier.ephec-ti.be;`
             `location / {`
                     `try_files $uri $uri/ =404;`
             `}`
        `}`
        *  Site dynamique b2b : 
            `server{ listen 80;`
              `root /usr/share/nginx/html/b2b;`
              `index index.html index.htm B2B.html;`
              `server_name b2b.gauthier.ephec-ti.be;`
              `location / {`
                 `try_files $uri $uri/ =404;`
              `}`
           `}`
        *  Intranet : 
            `server{ listen 80;`
                `root /usr/share/nginx/html/intranet;`
                `index index.html index.htm Intranet.html;`
                `server_name intranet.gauthier.ephec-ti.be;`
                `location / {`
                   `allow 54.37.65.59;`
                   `deny all;`
                   `try_files $uri $uri/ =404;`
               `}`
            `}`

**4. Test des configurations** : 
* `sudo nginx -t`