# About
The API is the connection between the Sensors and the Database. It's written in PHP and uses HTTP calls to send and retrieve data from the SQL Database.

To use the API with your Database, the servername, username, password and database name have to be set in the PHP files separately. This is likely to be changed to one setup file later.

# Usage
To use the API the PHP files have to be loaded onto a webserver with PHP installed.

Another file called 'dbsecrets.php' has to be created in the same folder containing the database login credentials.
The base dbsecrets file should look like this:
```
<?php
    $servername = "<server ip>";
    $username = "<db username>";
    $password = "<db password>";
    $dbname = "<db name>";
?>
```

# Call Functions
All of these functions shoudl support GET and POST requests. Below are examples of GET requests.
* [addDataType](https://github.com/floasp/data_logger/wiki/API#adddatatype)
* [dbTest](https://github.com/floasp/data_logger/wiki/API#dbtest)
* [getDataTypes](https://github.com/floasp/data_logger/wiki/API#getdatatypes)
* [getSensor](https://github.com/floasp/data_logger/wiki/API#getsensor)
* [getSensors](https://github.com/floasp/data_logger/wiki/API#getsensors)
* [getValues](https://github.com/floasp/data_logger/wiki/API#getvalues)
* [logValue](https://github.com/floasp/data_logger/wiki/API#logvalue)
* [registerSensor](https://github.com/floasp/data_logger/wiki/API#registersensor)

## addDataType
Adds a new datatype to the database

Usage: `<your url to api>/addDataType.php?name=<datatype name>&unit=<unit>&datatype=<sql datatype>`
* name: the name of the datatype. e.g. "Temperature"
* unit: the unit of the datatype. e.g. "°C"
* sql datatype: datatype of in SQL format. e.g. "DECIMAL(6,2)"

Returns a JSON object containing all information of the new datatype (e.g. ID).

## dbTest
Test call to check if the database and API work.
Returns "Connected successfully" when called.

Usage: `<your url to api>/dbTest.php`

## getDataTypes
Returns a list of JSON encoded entries from the database.

Usage: `<your url to api>/getDataTypes.php`

Return example: `{"typeID":"1","datatype":"DECIMAL(6,2)","name":"Temperature","unit":"\u00b0C"}`

## getSensor
Returns information of the sensor specified by it's ID encoded in JSON.

Usage: `<your url to api>/getSensor.php?sensorID=<sensor ID>`
* sensor ID: the integer ID of the sensor. e.g. "48"

Return example: `{"ID":"48","token":"56cf1f7ab75ee727","name":"Air Sensor Test","short_name":"AST","datatypes":"1;5;2;6;7"}`

"token" is likely to be removed and is unused for now.

## getSensors
Returns information of all Sensors in a list of JSON objects separated by </br>. 

Usage: `<your url to api>/getSensors.php>`

Return example: `{"ID":"44","token":"c44e2d40a04a7076","name":"Test","short_name":"T","datatypes":"1;1;2;1;2"}</br>{"ID":"48","token":"56cf1f7ab75ee727","name":"Air Sensor Test","short_name":"AST","datatypes":"1;5;2;6;7"}`

"token" is likely to be removed and is unused for now.

## getValues
Returns values for a specified sensor as JSON objects separated by "</br>. Results can by filtered by "from " and "to" timestamps or tghe last few values.

* Usage with "time" filter: `<your url to api>/getValues.php?sensorID=<sensor ID>&filter=top&top=<top>`
* Usage with "top" filter: `<your url to api>/getValues.php?sensorID=<sensor ID>&filter=time&from=<from>&to=<to>`

Usage example: `<your url to api>/getValues.php?sensorID=48&filter=time&from=2022-01-01%2000:00:00&to=2022-12-31%2023:59:59`

* sensor ID: ID of the sensor. e.g. "48"
* filter: Filter type. "top" or "time"
* top: number of latest entries to select from the sensors database table. e.g. "10"
* from: First timestamp from which on to select the data. e.g. "2022-01-01 000:00:00"
* to: Secont timestamp which determines the last possible selected datapoint. e.g. "2022-12-31 23:59:59"

Return example: `{"timestamp":"2022-01-09 18:02:06","value0":"26.06","value1":"109866.87500000","value2":"33.28","value3":"425","value4":"3"}<\br>{"timestamp":"2022-01-09 18:03:04","value0":"25.99","value1":"109966.76562500","value2":"33.38","value3":"428","value4":"4"}`

## logValue
Used to log the values for a specified sensor.

Usage: `<your url to api>/logValue.php?sensorID=<sensor ID>&token=<token>&values=<values>`
* sensor ID: ID of the sensor. e.g. "48"
* token: Unique string for each Sensor. Currently unused. e.g. "766600c622529b40"
* values: Semicolon separated list of values. Corresponding to the sensors datatypes. e.g. "0;1;2;3.678;4.5"

Returns 1 on success. 

## registerSensor
Used to register a new sensor in the database. Creates a new Table for the Sensor called "Sensorvalues_\<sensor ID\>".

Usage: `<your url to api>/registerSensor.php?name=<name>&short_name=<short name>&datatypes=<datatypes>`
* name: Display name of the Sensor for the interface. e.g. "Aie Sensor Test"
* short name: Shortened name to display name on small margins. e.g. "AST"
* datatypes: Semicolon separated list of datatype IDs. e.g. "1;5;2;6;7"



