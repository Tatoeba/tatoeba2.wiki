## Basic rules

1. We use 4 spaces for indentation. No tabs.
2. Lines should not exceed 85 characters.
3. Brackets for `class` and `function` are on a new line. All other brackets are on the same line as the statement.
4. It is not allowed to omit brackets for `if`'s, and it is not allowed to use ternary operator.
5. We use underscores for function names in the controllers, camelCase in the models. CSS is a mess, but if you'll be creating new CSS classes, use hyphens.
6. There's no actual rule regarding the use of single vs. double quotes. Just use the type of quote that makes the most sense to you.

Other rules are more easily explained by an example rather than words. So below is a piece of code that illustrates the main rules for the code style in Tatoeba. This is just to give you a general idea where to put spaces, brackets, parenthesis, etc.

```php
<?php
class MyController extends SomeController
{
    public $uses = array('SomeModel');

    /**
     * Documentation.
     *
     * @param string $a Description of $a.
     * @param string $b Description of $b.
     *
     * @return void
     */
    public function controller_actions_have_underscores($a = null, $b = null)
    {
        $value = null;

        if ($a) {
            $value = $this->_some_private_controller_function();
        } else if ($b) {
            $value = $this->Model->modelFunctionsAreCamelCase();
        } else {
            $value = __("Doesn't matter.", true);
        }

        $this->set('value', $value);
    }

    /**
     * Private functions start with an underscore.
     *
     * @return int
     */
    private function _some_private_controller_function()
    {
        $array1 = array('a', 'b', 'c');

        // If the array is too long, indent it like this.
        $array2 = array(
            'key1' => 'value1'
            'key2' => array(
                'subkey1' => 'subvalue1',
                'subkey2' => 'subvalue2'
            )
        );

        switch ($number) {
            case '1':
                // some code
                break;
            case '2':
                // some code
                break;
            default:
                // some code
                break;
        }

        while ($number < $otherNumber) {
            $number++;
        }

        for ($i; $i < $number; $i++) {
            // some code
        }

        return 42;
    }
}
?>
```


## PHP CodeSniffer

In the project's code, in `tools/PHP_CodeSniffer-1.2.1`, you will find the scripts for a tool called PHP CodeSniffer. You can (but are not required to) use this tool to detect code style errors in the files that you've modified.

Here's for example how to run PHP CodeSniffer on the file `app/controllers/activities_controller.php`, from the project root directory:

```
php tools/PHP_CodeSniffer-1.2.1/scripts/phpcs app/controllers/activities_controller.php
```

The output will look like this:

```
FILE: C:\xampp\htdocs\tatoeba2\app\controllers\activities_controller.php
--------------------------------------------------------------------------------
FOUND 10 ERROR(S) AND 0 WARNING(S) AFFECTING 10 LINE(S)
--------------------------------------------------------------------------------
   1 | ERROR | End of line character is invalid; expected "\n" but found "\r\n"
  69 | ERROR | Missing comment for param "$lang" at position 1
  70 | ERROR | Missing @return tag in function comment
  77 | ERROR | Expected "if (...) {\n"; found "if(...) {\n"
  97 | ERROR | Missing @return tag in function comment
 128 | ERROR | Missing @return tag in function comment
 133 | ERROR | Expected "if (...) {\n"; found "if (...)\n        {\n"
 133 | ERROR | There must be a single space between the closing parenthesis and
     |       | the opening brace of a multi-line IF statement; found 2 spaces
 153 | ERROR | Expected 1 space after the longest variable name
 155 | ERROR | Missing @return tag in function comment
 156 | ERROR | Opening brace should be on a new line
--------------------------------------------------------------------------------
```


## About fixing existing code style errors

You are more than welcome to fix existing code style errors along with your pull requests, but if you do so:

1. Make these fixes in separate commits, otherwise it makes your diff's less easy to review. 
2. Restrict your fixes only to the functions you have modified for your pull request, to reduce the risk that your fixes create conflicts with other people's pull requests.
