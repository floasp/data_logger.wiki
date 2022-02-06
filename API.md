# About
The API is the connection between the Sensors and the Database. It's written in PHP and uses HTTP calls to send and retrieve data from the SQL Database.

To use the API with your Database, the servername, username, password and database name have to be set in the PHP files separately. This is likely to be changed to one setup file later.

# Call Functions
* [addDataType](https://github.com/floasp/data_logger/wiki/API#adddatatype)
* [dbTest](https://github.com/floasp/data_logger/wiki/API#dbtest)
* [getDataTypes](https://github.com/floasp/data_logger/wiki/API#getdatatypes)
* [getSensor](https://github.com/floasp/data_logger/wiki/API#getsensor)
* [getSensors](https://github.com/floasp/data_logger/wiki/API#getsensors)
* [getValues](https://github.com/floasp/data_logger/wiki/API#getvalues)
* [logValues](https://github.com/floasp/data_logger/wiki/API#logvalues)
* [registerSensor](https://github.com/floasp/data_logger/wiki/API#registersensor)

## addDataType
adds a new datatype to the database

Usage: \<your url to api\>/addDataType.php?name=\<**datatype name**\>&unit=\<**unit**\>&datatype=\<**sql datatype**\>
* name: the name of the datatype. e.g. "Temperature"
* unit: the unit of the datatype. e.g. "°C"
* sql datatype: datatype of in SQL format. e.g. "DECIMAL(6,2)"

## dbTest

## getDataTypes

## getSensor

## getSensors

## getValues

## logValues

## registerSensor


