## Configurar la Base de Datos.

### Se configura en el fichero .env con estas cuatro variables:
`DB_HOST=localhost  
DB_DATABASE=sample  
DB_USERNAME=user  
DB_PASSWORD=password`

### Si la base de datos tiene un puerto distinto al habitual (3306)

Indícalo a continuación del host:  
`DB_HOST=localhost:3308`

### Crear las tablas:
Ejecutar el comando: `php artisan migrate` para que se ejecuten los scripts de la carpeta: `database\migrations`

## Errores (Troubleshooting)

### PDOException: could not find driver

Es probable que no hayas habilitado las extensiones PDO de la base de datos que estás usando en el fichero `php.ini`. Comprueba las siguientes líneas y descomenta la que corresponda:

<pre>
;extension=php_pdo_firebird.dll    
;extension=php_pdo_mssql.dll   
extension=php_pdo_mysql.dll   
;extension=php_pdo_oci.dll   
;extension=php_pdo_odbc.dll   
;extension=php_pdo_pgsql.dll   
;extension=php_pdo_sqlite.dll
</pre>

### SQLSTATE[HY000] [2002]

`PDOException in Connector.php line NN:
SQLSTATE[HY000] [2002] No se puede establecer una conexión ya que el equipo de destino denegó expresamente dicha conexión.`

Comprueba que has configurado bien el host de tu base de datos en: `DB_HOST=`

### SQLSTATE[42S02]

`QueryException in Connection.php line NNN:
SQLSTATE[42S02]: Base table or view not found: 1146 Table 'tablesample' doesn't exist (SQL: select xx from 'table' where 'aaa' = bbb limit 1)`

Probablemente no has creado la tabla `'tablesample'`
