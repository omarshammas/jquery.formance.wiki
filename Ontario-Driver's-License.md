Formats the Ontario Driver's License Number in the format `A1234 - 12345 - 12345`:

* Limits length to 1 letter and 14 numbers
* Restricts input to alphanumeric characters
* Inserts a ` - ` every 5 characters.

```javascript
$('input.odln').formance('format_ontario_drivers_license_number');
```

Validates the Ontario Driver's License Number:

* *Does NOT validate whether the driver's license number actually exists.*
* Validates length 
* Validates of the format 1 letter followed by 14 numbers

```javascript
$("<input value='A12341234512345' />").formance('validate_ontario_drivers_license_number'); // true
$("<input value='A1234 - 12345 - 12345' />").formance('validate_ontario_drivers_license_number'); // true
$("<input value='A1234 - 12345 - 123456' />").formance('validate_ontario_drivers_license_number'); // false
$("<input value='A1234 - 1234 - 12345' />").formance('validate_ontario_drivers_license_number'); // false
```
