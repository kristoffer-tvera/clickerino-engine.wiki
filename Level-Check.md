## function check_level(level)
* **true** if the level is fully functional with the correct syntax in level.json
* **false** if the level.json is missing values in objects

## function check_name(name)
* **true** if the level.json has a valid name which is not a string and char lenght less than 50
* **false** if one of the above is not correct

## function check_number(number)
* **true** if the number is not an empty string or float
* **false** if the number is negative or empty string