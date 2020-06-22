## **Install Linux, Apache, MySQL, PHP (LAMP) stack on Ubuntu 20.04**

1. Install apache via apt <br>
   `$ sudo apt update` <br>
   `$ sudo apt install apache2`

2. Update Firewall <br>
   `$ sudo ufw allow in "Apache Full"`

3. Install MySQL via apt <br>
   `$ sudo apt install mysql-server`

4. Run Security Script <br>
   `$ sudo mysql_secure_installation`

5. Install PHP via apt <br>
   `$ sudo apt install php libapache2-mod-php php-mysql`
<hr>

## **Membuat VirtualHost**

1. Buat folder di /var/www/ <br>
   `$ mkdir /var/www/nama_domain`

2. Set Ownership untuk foldernya <br>
   `$ sudo chown -R $USER:www-data /var/www/nama_domain` <br>
   `$ sudo chmod -R g+w /var/www/nama_domain`

3. Buat konfigurasi baru pada sites-available
   `$ sudo nano /etc/apache2/sites-available/nama_domain.conf`

`<VirtualHost *:80>` <br>
    `ServerName your_domain` <br>
    `ServerAlias www.your_domain` <br>
    `ServerAdmin webmaster@localhost` <br>
    `DocumentRoot /var/www/your_domain` <br> 
    `ErrorLog ${APACHE_LOG_DIR}/error.log` <br>
    `CustomLog ${APACHE_LOG_DIR}/access.log combined` <br>
`</VirtualHost>`

4. Enable VirtualHost <br>
   `$ sudo a2ensite nama_domain`

5. Disable default VirtualHost <br>
   `$ sudo a2dissite 000-default`

6. Reload Apache <br>
   `$ sudo systemctl reload apache2`
<hr>

## **Set DirectoryIndex**

1. edit file /etc/apache2/mods-enabled/dir.conf <br>
   `$ sudo nano /etc/apache2/mods-enabled/dir.conf`

2. pindahkan index.php paling depan

3. Reload Apache2
<hr>

## **Rule .htaccess untuk redirect ke folder tertentu**

RewriteCond %{HTTP_HOST} ^(www.)?example.com$<br>
RewriteCond %{REQUEST_URI} !^/subdirectory/<br>
RewriteCond %{REQUEST_FILENAME} !-f<br>
RewriteCond %{REQUEST_FILENAME} !-d<br>
RewriteRule ^(.*)$ /subdirectory/$1<br>
RewriteCond %{HTTP_HOST} ^(www.)?example.com$<br>
RewriteRule ^(/)?$ subdirectory/index.html [L]<br>
<hr>