```sql
mysql> select type_id,count(type_id) from airplane group by type_id;                                                            
+---------+----------------+                                                                                                    
| type_id | count(type_id) |                                                                                                    
+---------+----------------+                                                                                                    
|     228 |            443 |                                                                                                    
|      38 |            430 |                                                                                                    
|      60 |            439 |                                                                                                    
|     232 |            409 |                                                                                                    
|      21 |            448 |                                                                                                    
|      48 |            400 |                                                                                                    
|      41 |            443 |                                                                                                    
|      40 |            436 |                                                                                                    
|       6 |            466 |                                                                                                    
|     301 |            414 |                                                                                                    
|     316 |            367 |                                                                                                    
|      18 |            450 |                                                                                                    
|      75 |            438 |                                                                                                    
+---------+----------------+                                                                                                    
13 rows in set (0.00 sec)                                                                                                       
                                                                                                                                
mysql> select b.identifier,a.type_id,count(a.type_id) from airplane as a inner join airplane_type as b where a.type_id=b.type_id
 group by type_id;                                                                                                              
+-------------------------+---------+------------------+                                                                        
| identifier              | type_id | count(a.type_id) |                                                                        
+-------------------------+---------+------------------+                                                                        
| Airbus-A320-Familie     |     228 |              443 |                                                                        
| Boeing 767              |      38 |              430 |                                                                        
| McDonnell Douglas DC-10 |      60 |              439 |                                                                        
| Embraer-ERJ-145-Familie |     232 |              409 |                                                                        
| Boeing 747              |      21 |              448 |                                                                        
| Douglas DC-9            |      48 |              400 |                                                                        
| Fokker 100              |      41 |              443 |                                                                        
| Fokker 70               |      40 |              436 |                                                                        
| Airbus A380             |       6 |              466 |                                                                        
| Boeing 777              |     301 |              414 |                                                                        
| Boeing 737              |     316 |              367 |                                                                        
| Airbus A330             |      18 |              450 |                                                                        
| Bombardier Q Series     |      75 |              438 |                                                                        
+-------------------------+---------+------------------+                                                                        
13 rows in set (0.14 sec)                                                                                                       
                                                                                                                                
mysql>                                                                                                                          
```
