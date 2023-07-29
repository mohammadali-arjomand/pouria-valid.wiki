For start, use `Pouria` class
```php
use Arjomand\PouriaValid\Pouria;
```

And create new instance of `Pouria` class and pass `$_REQUEST`, `$_POST`, `$_GET` or any array to constructor
```php
$pouria = new Pouria($_REQUEST);
```

Now, you can set conditions for array index, like ...
```php
$pouria->conditions([
    "name" => [
        "required",
        "min=5",
        "max=16"
    ]
]);
```
In this example, `name` is required, minimum length is 5 and maximum length is 16 characters

For check to conditions is `true` or `false`, use `check` property, like ...
```php
echo $pouria->check ? "Name is valid" : "Name is invalid";
```