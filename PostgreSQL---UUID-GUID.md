## Postgres Extensions:

In RedHat Linux:  
```/usr/pgsql-11/share/extension```

Files:
```plpgsql--1.0.sql  
plpgsql.control  
plpgsql--unpackaged--1.0.sql  
```

In Windows:  
```C:/Program Files/PostgreSQL/11/share/extension```  

### uuid-ossp Extension

File: uuid-ossp.control  
```
# uuid-ossp extension
comment = 'generate universally unique identifiers (UUIDs)'
default_version = '1.1'
module_pathname = '$libdir/uuid-ossp'
relocatable = true
```

File: 
