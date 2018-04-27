# kuorra
## Quick Guide

## Introduction


Kuorra is a WebApp Model, it's based on MVC Pattern, and use Web.py like Microframework.

Use Kuorra to create a MVC skeleton for work with Web.py, MySQL and Heroku App.

****

## Kuorra Model

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra.png?raw=true "Kuorra model")

***

## Install Kuorra

+ In a terminal write **python -m pip install kuorra**, this download all requirements packages.

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/install_kourra.png?raw=true "Install Kuorra")

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_installed.png?raw=true "Kuorra installed")


****

## Upgrade Kuorra

+ In a terminal write **python -m pip install kuorra ---upgrade**, this update all requirements packages.

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_upgrade.png?raw=true "Kuorra upgrade")

****

## Functions

+ Script for create a demo DB.

+ Config one DB conection.

+ Create a products **Controller**.

  - *Index* **[index.py]**
  - *View* **[view.py]**
  - *Edit* **[edit.py]**
  - *Delete* **[delete.py]**
  - *Insert* **[insert.py]**

+ Create a products **Model**. **[model_products.py]**

  - *get_all_products*
  - *get_products*
  - *delete_products*
  - *insert_products*
  - *edit_products*

+ Create a products **Views**:

  - *Index* **[index.html]**
  - *View* **[view.html]**
  - *Edit* **[edit.html]**
  - *Delete* **[delete.html]**
  - *Insert* **[insert.html]**
  - *Master* **[master.html]** Web Template

+ Create a products **API**. **[api_products.py]**

  - *GET all products* (GET)
  - *GET one product* (GET id)
  - *INSERT one product* (PUT id, fields)
  - *DELETE one product* (DELETE id)
  - *UPDATE one product* (UPDATE id, fields)

7. Active a SSL connection

****
# How to Use Kuorra

## Create new project

**kuorra new project_name**

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_new.png?raw=true "kuorra new")

+ Acme Store MVC Skeleton

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/vs_code.png?raw=true "VS code")

****

## Config new project

+ The new project have a demo database  called **acme_store_mvc**, with a products table.

+ The database script is written in the file **data + schema.sql**.

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/schme.png?raw=true "Schema")

+ Connect to MySQL server using *mysql cli*, *mysql workbench* or any other application.

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/mysql_0.png?raw=true "Mysql cli")

+ Execute the script **schema.sql** for create the DB.

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/mysql_1.png?raw=true "source schema.sql")

+ Products table

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/products.png?raw=true "Products table")

+ In the file **application + models + model_products.py** modify the connection parameters

  - **db_host** = 'localhost'
  - **db_name** = 'acme_store_mvc'
  - **db_user** = 'your user name'
  - **db_pw** = 'your password'

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/config.png?raw=true "Config")

****

## Deploy project

+ Into de folder where is the **app.py** file execute **kuorra dep** for deploy de WebApp.

**kuorra dep**

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_dep.png?raw=true "kuorra dep")

+ For stop de server press **Ctrl + C**.

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_stop.png?raw=true "Stop")

****

## Acme store Demo

+ https://localhost:8080/

![Index](https://github.com/salvadorhm/kuorra/blob/master/docs/images/kuorra_index.png)

****

+ https://localhost:8080/products/view/1

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_view.png?raw=true "view.html")

****

+ https://localhost:8080/products/insert

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_insert.png?raw=true "insert.html")

****

+ https://localhost:8080/products/delete/1

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_delete.png?raw=true "delete.html")

****

+ https://localhost:8080/products/edit/1

![Alt text](https://github.com/salvadorhm/kuorra/tree/master/docs/images/kuorra_edit.png?raw=true "edit.html")

****

##### Author Salvador Hernández Mendoza
##### Email salvadorhm@gmail.com
##### Twitter @salvadorhm
##### http://kuorra.com
