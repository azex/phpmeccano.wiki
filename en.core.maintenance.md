**[>>> Contents <<<](en.index)**

## Module maintenance.php ##

### General description ###

Includes class ```Maintenance```, that is purposed to manage the maintenance mode.

### Methods of class ```Maintenance``` *(class ```Maintenance``` extends ```ServiceMethods```)* ###

**```__construct(\mysqli $dbLink)```**

**Description**  
Sets a connection to database.

**Parameters**  
*```dbLink```* - object ```mysqli```.

** **

**```array / bool state()```**

**Description**  
Displays state of the maintenance mode.

**Return values**  
In case of success returns an array structured like:

```
array(
    'enabled' => status_of_the_maintenance_mode,
    'prmsg' => 'primary message',
    'secmsg' => 'secondary message',
    'timeout' => timeout_value,
    'startpoint' => start_point_of_the_timeout,
    'expired' => status_of_the_maintenance_mode_expiration
)
```

Returns ```false``` in case of failure.
