Formats the Ontario Outdoors Card Number in the format `708158 123456789`:

* Limits length to 15 numbers
* Restricts input to numbers
* All numbers begin with `708158`
* Inserts a ` ` after the standard first 6 characters.

```javascript
$('input.oocn').formance('format_ontario_outdoors_card_number');
```

Validates the Ontario Outdoors Card Number:

* *Does NOT validate whether the outdoors card number actually exists.*
* Validates length 
* Validates 9 numbers after `708158`

```javascript
$("<input value='708158123456789' />").formance('validate_ontario_outdoors_card_number'); // true
$("<input value='708158 123456789' />").formance('validate_ontario_outdoors_card_number'); // true
$("<input value='708158 123456789012' />").formance('validate_ontario_outdoors_card_number'); // false
$("<input value='708158 123456' />").formance('validate_ontario_outdoors_card_number'); // false
$("<input value='708158 123456789abce' />").formance('validate_ontario_outdoors_card_number'); // false
```
