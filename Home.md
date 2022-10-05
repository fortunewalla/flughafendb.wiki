Welcome to the flughafendb wiki!

References for understanding the database:
https://dev.mysql.com/doc/airportdb/en/
https://dev.mysql.com/doc/heatwave/en/airportdb-quickstart.html
https://dev.mysql.com/doc/heatwave/en/heatwave-quickstarts.html
https://www.youtube.com/watch?v=ppolVUzOBSQ

https://dev.mysql.com/doc/heatwave/en/heatwave-machine-learning.html

625MB SIZE of .ZIP file:
https://downloads.mysql.com/docs/airport-db.zip 

Another one:
https://github.com/chen-zhu/Airport-database/blob/chenzhu1/ER-Diagram.png

1) Strategy to use this database fully in English.
2) English Schema has parts in German instead of fully English
3) Small Database is in German only
4) S
so
steps

a) load the german small data database
b) carefully substitute each German term with the English Term
c) Export out.

### Study the table and field structure to identify all the German terms.

```bash
mysql> show tables;
+-----------------------------+
| Tables_in_flughafendb_small |
+-----------------------------+
| airline                     |
| airplane                    |
| airplane_type               |
| airport                     |
| airport_geo                 |
| airport_reachable           |
| booking                     |
| employee                    |
| flight                      |
| flight_log                  |
| flightschedule              |
| passenger                   |
| passengerdetails            |
| weatherdata                 |
+-----------------------------+
14 rows in set (0.00 sec)
```

#### Table `airline`

 ```bash
mysql> describe airline;
+--------------+-------------+------+-----+---------+----------------+                                                        
| Field        | Type        | Null | Key | Default | Extra          |                                                        
+--------------+-------------+------+-----+---------+----------------+                                                        
| airline_id   | smallint    | NO   | PRI | NULL    | auto_increment |                                                        
| iata         | char(2)     | NO   | UNI | NULL    |                |                                                        
| airlinename  | varchar(30) | YES  |     | NULL    |                |                                                        
| base_airport | smallint    | NO   | MUL | NULL    |                |                                                        
+--------------+-------------+------+-----+---------+----------------+                                                        
4 rows in set (0.01 sec)

-- As seen below, the airline name field length of 30 is insufficient at this stage.

mysql> select iata, airlinename from airline limit 3;
+------+----------------------+
| iata | airlinename          |
+------+----------------------+
| AF   | Afghanistan Airlines |
| AL   | Albania Airlines     |
| AM   | American Samoa Airli |
+------+----------------------+                                                                                                      
```
#### Table `airplane`
```sql
mysql>describe airplane;                                                                                                                              
+-------------+--------------------+------+-----+---------+----------------+                                                  
| Field       | Type               | Null | Key | Default | Extra          |                                                  
+-------------+--------------------+------+-----+---------+----------------+                                                  
| airplane_id | int                | NO   | PRI | NULL    | auto_increment |                                                  
| capacity    | mediumint unsigned | NO   |     | NULL    |                |                                                  
| type_id     | int                | NO   |     | NULL    |                |                                                  
| airline_id  | int                | NO   |     | NULL    |                |                                                  
+-------------+--------------------+------+-----+---------+----------------+                                                  
4 rows in set (0.00 sec)                                                                                                      

-- no translation seems required
```
#### Table `airplane_type`
```sql
mysql>describe airplane_type;                                                                                                                              
+-------------+-------------+------+-----+---------+----------------+                                                         
| Field       | Type        | Null | Key | Default | Extra          |                                                         
+-------------+-------------+------+-----+---------+----------------+                                                         
| type_id     | int         | NO   | PRI | NULL    | auto_increment |                                                         
| identifier  | varchar(50) | YES  | MUL | NULL    |                |                                                         
| description | text        | YES  |     | NULL    |                |                                                         
+-------------+-------------+------+-----+---------+----------------+                                                         
3 rows in set (0.00 sec)

-- Some columns like `identifier` which contains values like Ultraleichtflugzeug, Flugboot seem to need translation. Also columns like `description`.

mysql> select distinct identifier from airplane_type limit 11; 
+---------------------+                                        
| identifier          |                                        
+---------------------+                                        
| Concorde            |                                        
| Tupolew Tu-144      |                                        
| Ultraleichtflugzeug |                                        
| Flugboot            |                                        
| Dornier Do X        |                                        
| Airbus A380         |                                        
| Airbus A310         |                                        
| Bristol Brabazon    |                                        
| Boeing B-377        |                                        
| Antonow An-225      |                                        
| Antonow An-124      |                                        
+---------------------+                                        
11 rows in set (0.00 sec)                                      
                                                                                                      
```
#### Table `airport`
```sql
mysql>describe airport;                                                                                                                              
+------------+-------------+------+-----+---------+----------------+                                                          
| Field      | Type        | Null | Key | Default | Extra          |                                                          
+------------+-------------+------+-----+---------+----------------+                                                          
| airport_id | smallint    | NO   | PRI | NULL    | auto_increment |                                                          
| iata       | char(3)     | YES  | MUL | NULL    |                |                                                          
| icao       | char(4)     | NO   | UNI | NULL    |                |                                                          
| name       | varchar(50) | NO   | MUL | NULL    |                |                                                          
+------------+-------------+------+-----+---------+----------------+                                                          
4 rows in set (0.00 sec)                                                                                                      

-- no translation seems required
```
#### Table `airport_geo`
```sql
mysql>describe airport_geo;                                                                                                                              
+-------------+---------------+------+-----+---------+-------+                                                                
| Field       | Type          | Null | Key | Default | Extra |                                                                
+-------------+---------------+------+-----+---------+-------+                                                                
| airport_id  | smallint      | NO   | MUL | NULL    |       |                                                                
| name        | varchar(50)   | NO   |     | NULL    |       |                                                                
| city        | varchar(50)   | YES  |     | NULL    |       |                                                                
| country     | varchar(50)   | YES  |     | NULL    |       |                                                                
| latitude    | decimal(11,8) | NO   |     | NULL    |       |                                                                
| longitude   | decimal(11,8) | NO   |     | NULL    |       |                                                                
| geolocation | point         | NO   | MUL | NULL    |       |                                                                
+-------------+---------------+------+-----+---------+-------+                                                                
7 rows in set (0.00 sec)                                                                                                      

-- no translation seems required
```
#### Table `airport_reachable`
```sql
mysql>describe airport_reachable;                                                                                                                              
+------------+------+------+-----+---------+-------+                                                                          
| Field      | Type | Null | Key | Default | Extra |                                                                          
+------------+------+------+-----+---------+-------+                                                                          
| airport_id | int  | NO   | PRI | NULL    |       |                                                                          
| hops       | int  | YES  |     | NULL    |       |                                                                          
+------------+------+------+-----+---------+-------+                                                                          
2 rows in set (0.01 sec)                                                                                                      

-- no translation seems required
```
#### Table `booking`
```sql
mysql>describe booking;                                                                                                                              
+--------------+---------------+------+-----+---------+----------------+                                                      
| Field        | Type          | Null | Key | Default | Extra          |                                                      
+--------------+---------------+------+-----+---------+----------------+                                                      
| booking_id   | int           | NO   | PRI | NULL    | auto_increment |                                                      
| flight_id    | int           | NO   | MUL | NULL    |                |                                                      
| seat         | char(4)       | YES  |     | NULL    |                |                                                      
| passenger_id | int           | NO   | MUL | NULL    |                |                                                      
| price        | decimal(10,2) | NO   |     | NULL    |                |                                                      
+--------------+---------------+------+-----+---------+----------------+                                                      
5 rows in set (0.00 sec)                                                                                                      

-- no translation seems required
```
#### Table `employee` FULLY TRANSLATED
```sql
mysql>describe employee;                                                                                                                              
+--------------+--------------------------------------------------------------------+------+-----+---------+----------------+ 
| Field        | Type                                                               | Null | Key | Default | Extra          | 
+--------------+--------------------------------------------------------------------+------+-----+---------+----------------+ 
| employee_id  | int                                                                | NO   | PRI | NULL    | auto_increment | 
| firstname    | varchar(100)                                                       | NO   |     | NULL    |                | 
| lastname     | varchar(100)                                                       | NO   |     | NULL    |                | 
| birthdate    | date                                                               | NO   |     | NULL    |                | 
| sex          | char(1)                                                            | YES  |     | NULL    |                | 
| street       | varchar(100)                                                       | NO   |     | NULL    |                | 
| city         | varchar(100)                                                       | NO   |     | NULL    |                | 
| zip          | smallint                                                           | NO   |     | NULL    |                | 
| country      | varchar(100)                                                       | NO   |     | NULL    |                | 
| emailaddress | varchar(120)                                                       | YES  |     | NULL    |                | 
| telephoneno  | varchar(30)                                                        | YES  |     | NULL    |                | 
| salary       | decimal(8,2)                                                       | YES  |     | NULL    |                | 
| department   | enum('Marketing','Buchhaltung','Management','Logistik','Flugfeld') | YES  |     | NULL    |                | 
| username     | varchar(20)                                                        | YES  | UNI | NULL    |                | 
| password     | char(32)                                                           | YES  |     | NULL    |                | 
+--------------+--------------------------------------------------------------------+------+-----+---------+----------------+ 
15 rows in set (0.00 sec)                                                                                                     

-- `department` needs translation of enum('Marketing','Buchhaltung','Management','Logistik','Flugfeld')
```
#### Table `flight`
```sql
mysql> describe flight;                                                                                                                              
+-------------+----------+------+-----+---------+----------------+                                                            
| Field       | Type     | Null | Key | Default | Extra          |                                                            
+-------------+----------+------+-----+---------+----------------+                                                            
| flight_id   | int      | NO   | PRI | NULL    | auto_increment |                                                            
| flightno    | char(8)  | NO   |     | NULL    |                |                                                            
| from        | smallint | NO   | MUL | NULL    |                |                                                            
| to          | smallint | NO   | MUL | NULL    |                |                                                            
| departure   | datetime | NO   | MUL | NULL    |                |                                                            
| arrival     | datetime | NO   | MUL | NULL    |                |                                                            
| airline_id  | smallint | NO   | MUL | NULL    |                |                                                            
| airplane_id | int      | NO   | MUL | NULL    |                |                                                            
+-------------+----------+------+-----+---------+----------------+                                                            
8 rows in set (0.01 sec)                                                                                                      

-- no translation seems required
```
#### Table `flight_log`
```sql
mysql>describe flight_log;                                                                                                                              
+-----------------+--------------+------+-----+---------+-------+                                                             
| Field           | Type         | Null | Key | Default | Extra |                                                             
+-----------------+--------------+------+-----+---------+-------+                                                             
| log_date        | datetime     | NO   |     | NULL    |       |                                                             
| user            | varchar(100) | NO   |     | NULL    |       |                                                             
| flight_id       | int          | NO   |     | NULL    |       |                                                             
| flightno_old    | char(8)      | NO   |     | NULL    |       |                                                             
| flightno_new    | char(8)      | NO   |     | NULL    |       |                                                             
| from_old        | smallint     | NO   |     | NULL    |       |                                                             
| to_old          | smallint     | NO   |     | NULL    |       |                                                             
| from_new        | smallint     | NO   |     | NULL    |       |                                                             
| to_new          | smallint     | NO   |     | NULL    |       |                                                             
| departure_old   | datetime     | NO   |     | NULL    |       |                                                             
| arrival_old     | datetime     | NO   |     | NULL    |       |                                                             
| departure_new   | datetime     | NO   |     | NULL    |       |                                                             
| arrival_new     | datetime     | NO   |     | NULL    |       |                                                             
| airplane_id_old | int          | NO   |     | NULL    |       |                                                             
| airplane_id_new | int          | NO   |     | NULL    |       |                                                             
| airline_id_old  | smallint     | NO   |     | NULL    |       |                                                             
| airline_id_new  | smallint     | NO   |     | NULL    |       |                                                             
| comment         | varchar(200) | YES  |     | NULL    |       |                                                             
+-----------------+--------------+------+-----+---------+-------+                                                             
18 rows in set (0.00 sec)                                                                                                     

-- no translation seems required
```
#### Table `flightschedule`
```sql
mysql>describe flightschedule;                                                                                                                              
+------------+------------+------+-----+---------+-------+                                                                    
| Field      | Type       | Null | Key | Default | Extra |                                                                    
+------------+------------+------+-----+---------+-------+                                                                    
| flightno   | char(8)    | NO   | PRI | NULL    |       |                                                                    
| from       | smallint   | NO   | MUL | NULL    |       |                                                                    
| to         | smallint   | NO   | MUL | NULL    |       |                                                                    
| departure  | time       | NO   |     | NULL    |       |                                                                    
| arrival    | time       | NO   |     | NULL    |       |                                                                    
| airline_id | smallint   | NO   | MUL | NULL    |       |                                                                    
| monday     | tinyint(1) | YES  |     | 0       |       |                                                                    
| tuesday    | tinyint(1) | YES  |     | 0       |       |                                                                    
| wednesday  | tinyint(1) | YES  |     | 0       |       |                                                                    
| thursday   | tinyint(1) | YES  |     | 0       |       |                                                                    
| friday     | tinyint(1) | YES  |     | 0       |       |                                                                    
| saturday   | tinyint(1) | YES  |     | 0       |       |                                                                    
| sunday     | tinyint(1) | YES  |     | 0       |       |                                                                    
+------------+------------+------+-----+---------+-------+                                                                    
13 rows in set (0.00 sec)                                                                                                     

-- no translation seems required
```
#### Table `passenger`
```sql                                                                                                                              
mysql> describe passenger;                    
+--------------+--------------+------+-----+---------+----------------+ 
| Field        | Type         | Null | Key | Default | Extra          | 
+--------------+--------------+------+-----+---------+----------------+ 
| passenger_id | int          | NO   | PRI | NULL    | auto_increment | 
| passportno   | char(9)      | NO   | UNI | NULL    |                | 
| firstname    | varchar(100) | NO   |     | NULL    |                | 
| lastname     | varchar(100) | NO   |     | NULL    |                | 
+--------------+--------------+------+-----+---------+----------------+ 
4 rows in set (0.00 sec)                                                

-- no translation seems required
```
#### Table `passengerdetails` FULLY TRANSLATED
```sql
mysql>describe passengerdetails;                                                                        
+--------------+--------------+------+-----+---------+-------+          
| Field        | Type         | Null | Key | Default | Extra |          
+--------------+--------------+------+-----+---------+-------+          
| passenger_id | int          | NO   | PRI | NULL    |       |          
| birthdate    | date         | NO   |     | NULL    |       |          
| sex          | char(1)      | YES  |     | NULL    |       |          
| street       | varchar(100) | NO   |     | NULL    |       |          
| city         | varchar(100) | NO   |     | NULL    |       |          
| zip          | smallint     | NO   |     | NULL    |       |          
| country      | varchar(100) | NO   |     | NULL    |       |          
| emailaddress | varchar(120) | YES  |     | NULL    |       |          
| telephoneno  | varchar(30)  | YES  |     | NULL    |       |          
+--------------+--------------+------+-----+---------+-------+          
9 rows in set (0.00 sec)                                                

-- `sex` needs change from m,w to m,f.
```
#### Table `weatherdata` FULLY TRANSLATED
```sql
mysql> describe weatherdata;
+---------------+-------------------------------------------------------------------------------------------------------------------------------------------+------+-----+---------+-------+
| Field         | Type                                                                                                                                      | Null | Key | Default | Extra |
+---------------+-------------------------------------------------------------------------------------------------------------------------------------------+------+-----+---------+-------+
| log_date      | date                                                                                                                                      | NO   | PRI | NULL    |       |
| time          | time                                                                                                                                      | NO   | PRI | NULL    |       |
| station       | int                                                                                                                                       | NO   | PRI | NULL    |       |
| temp          | decimal(3,1)                                                                                                                              | NO   |     | NULL    |       |
| humidity      | decimal(4,1)                                                                                                                              | NO   |     | NULL    |       |
| airpressure   | decimal(10,2)                                                                                                                             | NO   |     | NULL    |       |
| wind          | decimal(5,2)                                                                                                                              | NO   |     | NULL    |       |
| weather       | enum('Nebel-Schneefall','Schneefall','Regen','Regen-Schneefall','Nebel-Regen','Nebel-Regen-Gewitter','Gewitter','Nebel','Regen-Gewitter') | YES  |     | NULL    |       |
| winddirection | smallint                                                                                                                                  | NO   |     | NULL    |       |
+---------------+-------------------------------------------------------------------------------------------------------------------------------------------+------+-----+---------+-------+
9 rows in set (0.10 sec)

-- column `weather` enum('Nebel-Schneefall','Schneefall','Regen','Regen-Schneefall','Nebel-Regen','Nebel-Regen-Gewitter','Gewitter','Nebel','Regen-Gewitter') DEFAULT NULL, needs to be translated.
```