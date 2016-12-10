## Prerequisites     

* PHP >= 5.6.4 (PHP 7 Recommended)
* OpenSSL PHP Extension
* PDO PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension
* Composer
* Any Command Line Interface(If you are using windows)
* Mysql

## Setting up The Web-Interface locally

* The `ViPER` Web Interface is built with [Laravel](https://laravel.com/docs/5.3/installation) PHP framework. Laravel utilizes `Composer` to manage its dependencies. So, before using Laravel, make sure you have `Composer` installed on your machine.

* After Composer is properly installed you have to clone ViPER git repo [here](https://github.com/DedSecInside/ViPER) using `git clone` command

`git clone https://github.com/DedSecInside/ViPER.git`

* Now cd to the cloned ViPER Directory and install

`cd ViPER && composer install`

* Now before running the server you need to setup the database for ViPER. In order to do that you have to create a new database in mysql.

`mysql -u<username> -p`<br>
and type the password for the user and after that,<br>
`create database ViPER;`<br>
`exit`<br>
This will create a new database called ViPER.

* Now that your database is ready, you need to configure the environment file in the ViPER directory.<br>
`cp .env.example .env`<br>
this will create a copy of `.env.example` (example env file)

* Open .env with a text editor and make changes to the below part in your env file.

`DB_CONNECTION=mysql`<br>
`DB_HOST=127.0.0.1`<br>
`DB_PORT=3306`<br>
`DB_DATABASE=ViPER`<br>
`DB_USERNAME=YOUR MYSQL USER`<br>
`DB_PASSWORD=YOUR MYSQL PASSWORD`<br>

* After making proper changes to your .env file you are ready to migrate the database<br>
`php artisan migrate`<br>
This will migrate the database schema required for ViPER.

* Type <br>
`php artisan key:generate`<br>
to generate the unique app key

* After that you may start the server using serve command<br>
`php artisan serve`<br>
This will run a server in your `http://localhost:8000`(by default) 

                                        