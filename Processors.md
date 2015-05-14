# Intro

Processors give you the option to process your data before, after, or during the dump. They implement an easy to use interface for doing row by row, column by column, or whole table changes to your data.

The process for creating a new processor for each type is pretty simple, you just include & inherit the Abstract class of the type of processor you're looking to create and name your file according to [PSR-4 autoloader naming standards](http://www.php-fig.org/psr/psr-4/). (note that CSVDump does not use namespaces at the moment, but follows the same methodology for finding the correct file to load)

# Simple Example

```php
File: ./CSVDump/core/Processor/Row/Example.php

<?php

include "Abstract.php";

/**
 * Processor_Row_Example
 */
class Processor_Row_Example extends Processor_Row_Abstract
{
    // stuff goes here!
}
```

# Types of Processors

There are currently 2 (soon to be 3) types of processor:

* **DB** processors that are capable of operating on a whole table at a time.
* **Row** that do manipulation on a row at a time.
* **Column** Soon to be implemented, these will operate on one column of data at a time.
