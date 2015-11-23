Dynamic-WPAD is a small project to deploy different wpad.dat files in a network depend on the source ip-address.

# Requirements

* Apache2
* PHP5
* MySQL-Database

# Installation

## Create the Database

Create database for dynamic_wpad
`echo "create database wpad;" | mysql`

Clone Project to local web directory
`git clone https://github.com/arogarth/dynamic_wpad /var/www/dynamic_wpad`

Install database
`mysql < /var/www/dynamic_wpad/etc/database.sql`

Copy and edit config.php
`cp /var/www/dynamic_wpad/config.php.example /var/www/dynamic_wpad/config.php`
`nano /var/www/dynamic_wpad/config.php`
