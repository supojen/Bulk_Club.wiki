## In this project, there are four tables in the database.
     ### member
         create table IF NOT EXISTS member(                            
         id              integer primary key,                          
         name            varchar(50) not null,                         
         type            varchar(50) not null,                         
         year            integer     not null,                        
         month           integer     not null,                     
         day             integer     not null,                
         spent           real        not null,                   
         rebate          real        not null );         
     ### record
         create table IF NOT EXISTS record(                         
         id              integer primary key  autoincrement not null,  
         member_id       integer     not null,                         
         year            integer     not null,                         
         month           integer     not null,                         
         day             integer     not null,                         
         item            varchar(50) not null,                         
         quantity        integer     not null ); 
     ### commodity
         create table IF NOT EXISTS coommodity(                        
         item            varchar(50) primary key,                      
         quantity        real not null );     
     ### admins
         create table IF NOT EXISTS admin(           
         username        varchar(50) primary key,    
         password        varchar(50),                     
         rank            integer );    