Dynamic-WPAD is a small project to deploy different wpad.dat files in a network depend on the source ip-address.

# Requirements

* Apache2
* PHP5
* MySQL-Database

# Installation

## Create the Database

Create database for dynamic_wpad<br/>
`echo "create database wpad;" | mysql`

Clone Project to local web directory<br/>
`git clone https://github.com/arogarth/dynamic_wpad /var/www/dynamic_wpad`

Install database<br/>
`mysql < /var/www/dynamic_wpad/etc/database.sql`

Copy and edit config.php<br/>
`cp /var/www/dynamic_wpad/config.php.example /var/www/dynamic_wpad/config.php`<br/>
`nano /var/www/dynamic_wpad/config.php`
