You can use messages by `messages` property, like ...
```php
var_dump($pouria->messages);
```

# Listing Messages
For listing messages you can do like it
```php
<?php if (!$pouria->check) { ?>
    <ul>
        <?php foreach ($pouria->messages as $message) { ?>
            <li><?php echo $message; ?></li>
        <?php } ?>
    </ul>
<?php } ?>
```

# Languages
You can use any languages in Pouria valid
## Create Custom
For create a custom language you must write a JSON like it
```json
{
    "CONDITION_NAME" : "MESSAGE"
}
```
For example ...
```json
{
    "required" : "Field is required",
    "min" : "Field length must be greater"
}
```
And you can use `:key` for field name and `:value` for condition value
```json
{
    "required" : ":key is required",
    "min" : ":key length must be greater than :value"
}
```
Currently, you must import json file to pouria valid
```php
$pouria->messages(json_decode(file_get_contents("JSON_FILE_PATH")));
```
This code must be before `conditions` &uarr;&uarr;&uarr;

## Persian
Persian messages is ready!

For use it, you must add this code before `conditions`
```php
$pouria->messages(json_decode(file_get_contents("https://raw.githubusercontent.com/mohammadali-arjomand/pouria-valid/main/languages/persian.json")));
```

# Labels
You can use labels for change fields names in messages, like
```php
$pouria->labels([
    "name" => "Name",
    "email" => "E-Mail",
    "password" => "Password"
]);‍
```
In this code, if validation send a message, ‍‍‍‍`Name` is written instead `name`, `E-Mail` instead `email` and `Password` instead `password`

And you can use labels for translate fields names in messages, like
```php
$pouria->labels([
    "name" => "نام",
    "email" => "رایانامه",
    "password" => "گذرواژه"
]);‍
```