**1. Construction d'un conteneur bind** : 
* `sudo docker pull sameersbn/bind:latest`

**2. Démarrage de bind** : 
* `sudo docker run --name=bind -d --restart=always --publish 53:53/tcp --publish 53:53/udp --env='WEBMIN_ENABLED=false' -v /home/gauthier/bind/:/data sameersbn/bind:latest`

**3. Accéder au conteneur** : 
* `sudo docker exec -it bind bash`

**4. Modification du fichier _named.conf.local_** : 
* ` zone "gauthier.ephec-ti.be"{ 
   type master; 
   file "/etc/bind/zones/db.gauthier.ephec-ti.be"; 
  };`

**5. Modification du fichier _named.conf.options_** : 
* `options {`
`directory "/var/cache/bind";`
`forwarders {`
`8.8.8.8;`
`8.8.4.4; };`
`dnssec-validation auto;`
`auth-nxdomain no;`
`listen-on {any;};`
`listen-on-v6 {any;};`
`};`

**6. Création du fichier db.gauthier.ephec-ti.be dans le dossier nouvellement crée : "_zones_"** :
* `$TTL    24H`
`$ORIGIN gauthier.ephec-ti.be.`
`@ IN SOA        ns1.gauthier.ephec-ti.be. root.gauthier.ephec-ti.be. (`
`201804231       ; Serial`
`3H      ; Refresh`
`30M     ; Retry`
`2W      ; Expire`
`6H ; Minimum TTL`
`)`
`@ IN NS ns1.gauthier.ephec-ti.be. ;`
`ns1 IN A 54.37.65.59;`
`siteweb IN A 54.37.65.59;`
`www IN CNAME siteweb`
`intranet IN CNAME siteweb`
`b2b IN CNAME siteweb`
`mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "        "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAyR3DiDG6W3M+yengjFCgtxOQL0eNmU8sAcu35TUXWZF3P7/01d8b5sZrXhzzemd69KF6wYVcRLZ/wHHotlqNHGO4obdQtFNZSuzG3yB+9nFWctYtu5VNrwWy4wIO/bVC/mSW4ZILtAlmMGxKHPBmyX8G/OPFhOUKWG8ZJcpGEqdE5uJnl8EvhC7lHN0sHHL4JJl7zr6qWhTmQA"         "ONGXA/qPKvLlh4wuPz8TX88bhEgjHmeWQO1TvkUZqLFGhuL3ib/UfNvwcGTD5AqV9H18jWPp4qIl/sgUxUiY5m2BG4Q+i/RBLHOAFRqiM3aPHqY+jTpTQ90yu3KjxYPDj/ldX0uQIDAQAB" )  ; ----- DKIM key mail for gauthier.ephec-ti.be `

**7. Test de Bind et des fichiers de zones** :
* `named-checkconf /etc/bind/named.conf`
* `named-checkzone gauthier.ephec-ti.be db.wt4.ephec-ti.be`

**8. Redémarrage de Bind** : 
* `sudo docker restart bind`