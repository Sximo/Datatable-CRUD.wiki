## Server & PHP Requirment

To make Sximo5 DataTables running on your , you need to make sure your server match with minimum requirment 

* Apache, nginx, or another compatible web server. 
* PHP 5.2.x >> Higher
* MySQL Database server 
* Module Re_write server
* PHP_CURL Module Enable 
* Realtime Internet Connection ( Module Management )

## Installation 
* Download ZIP package and unzip it. 
* In unzipped folder you will find folder directory like bellow. 
  * source 
  * database 
  * documentation 
* Create app directory on your web directory server 
* Simply put all files inside directory source to your app folder.

#### Create new database installation 

You need to create new database , you can use phpmyadmin or any mysql databse tools such maestro , sqlyog etc 
--- 
After new database created , now import database/database.sql file into your new database 

#### Configuration Installation 

1. Open application/config/config.php file using your favorite php editor 
2. Setting Url And Licence 
	$config['base_url']	= ''http://127.0.0.1/yourapp';
3. Setting Database Info 
Open application/config/database.php file using your favorite php editor 
```
		$db['default']['hostname'] = 'localhost';
		$db['default']['username'] = 'dbuser';
		$db['default']['password'] = 'dbpassword';
		$db['default']['database'] = 'dbname';
		$db['default']['dbdriver'] = 'mysqli';
``` 	
#### Access your application 
* Now access your application via your favorite browser
http://127.0.0.1/myapp
* Default Login : 
   Email Address : superadmin@mail.com 
   Password : password 
* Awesome your application is ready now !
