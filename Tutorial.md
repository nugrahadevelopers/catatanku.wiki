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

   