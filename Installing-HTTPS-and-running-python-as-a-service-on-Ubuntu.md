## This example was based on using a Django Project on Apache but should be similar for running a normal project on WSGI. 

## How to get Secure - Written by the co-op.

### firstly run the following bash commands
```
  sudo add-apt-repository ppa:certbot/certbot
  sudo apt-get update
  sudo apt-get install python-certbot-apache
  sudo certbot --apache -d facialstats.com
```

This will crash saying there's a duplicate name issues. forget about it and continue.

Next up is to change the 000-default.conf in /etc/apache2/sites-available/

If anything about django is in there delete it and add the following.

```
    RewriteEngine On
    RewriteCond %{SERVER_PORT} !^443$
    RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]
```

then we have to add the lines for django into 000-default-le-ssl.conf in /etc/apache2/sites-available/
 
  **MAKE SURE THESE LINES AREN'T IN ANY OTHER CONF FILES**

```
  Alias /static /home/alireza/Website/static
    <Directory /home/alireza/Website/static>
      Require all granted
    </Directory>

    <Directory /home/alireza/Website/myproject>
        <Files wsgi.py>
            Require all granted
	</Files>
    </Directory>

    WSGIDaemonProcess myproject python-path=/home/alireza/Website python-home=/home/alireza/Website/env
    WSGIProcessGroup myproject
    WSGIScriptAlias / /home/alireza/Website/myproject/wsgi.py
```

save and exit that file. Then run the commands

```sudo certbot --apache -d facialstats.com```
    
It'll ask if you want to reinstall it or renew the certs - enter 1 to reinstall the certs it'll then ask to enter an email address, enter an admin email address then enter 2 for forcing the Apache to redirect to a secure connection this should finish without throwing any errors

```sudo service apach2 restart```

This resets the apache server to add all the changes - should be error free and server running now

****Following is optional but recommended as certs expire every 90 days****
In terminal type ```sudo crontab -e```

add the following line at the end of the file `15 3 * * * /usr/bin/certbot renew --quiet`

this renews the cert and restarts apache if the cert is set to expire in the next month.
