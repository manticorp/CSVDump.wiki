# Intro

DB processors are an interface to changing whole table data at a time.

DB processing happens in **events**, of which there are four:

* **preImport** processing happens *before* any data has been imported, but **after** the table has been created.
* **postImport** processing happens *after* the import has finished.
* **preRow** happens *before* every **chunk** of rows is imported (e.g. if the chunk size is 100 then it happens at the start of every 100 rows)
* **postRow** happens *after* every **chunk** of rows is imported.

# Methods

There are numerous handy methods in the DB processing class, the four most important of which are:Magento

* `preImport`
* `postImport`
* `preRow`
* `postRow`

These four methods are the callbacks for each of the events above.

There are a number of helper methods alongside these:

* `getTableName` Simply returns the table name
* `getDbName` Simple returns the database name
* `getColumnDefinition($columnName)` Gets the definition for the column as an array as returned by [EXPLAIN](https://dev.mysql.com/doc/refman/5.1/en/explain-output.html)
* `getConnection` Simply returns a mysqli connection object
* `query($SQL)` Gives the result of a MySQL query
* `fetchAll($SQL, $fetchMode)` Fetches all result of the `$SQL` query an array, the type of which is determined by $fetchMode (default: MYSQLI_ASSOC)
* `dropColumn($columnName)` Drops a column in the table
* `modifyColumn($name, $type, $size = null, $options = array(), $comment = null, $newname = null)` Explained below
* `addColumn($name, $type, $size = null, $options = array(), $comment = null, $newname = null)` Explained below
* `tableColumnExists($columnName)` Determines whether the column `$columnName` exists

# Add and modify columns

Adding and modifying columns is done via the `addColumn` and `modifyColumn` methods. They both accept the same arguments and are actually implemented the same way on the backend, except that `modifyColumn` checks the column exists and throws an error if it doesn't!

The addColumn functionality is actually taken from Magento's Varien_Db_Ddl_Table class, so I suggest you look there if you find it confusing!

The arguments are as follows:

* `$name` The name of the column
* `$type` One of the types listed in **Constants** below
* `$size` Length of the data in the column, in the case of decimal/numeric this should be an array of array($precision, $size)
* `$options` An array of options, which should be familiar as they correspond to standard MySQL column definition keywords:
   * `unsigned`
   * `default`
   * `primary`
   * `identity`
   * `scale`
   * `precision`
   * `auto_increment`
   * `primary_position`
   * `nullable`
   * `length`
* `$comment` Column comment, defaults to the column name
* `$newname` When renaming a column, what to rename it to

# Constants

```php
<?php

/**
 * Processor_DB_Abstract
 */
abstract class Processor_DB_Abstract
{
    /**
     * Types of columns
     */
    const TYPE_BOOLEAN          = 'boolean';
    const TYPE_SMALLINT         = 'smallint';
    const TYPE_INTEGER          = 'integer';
    const TYPE_BIGINT           = 'bigint';
    const TYPE_FLOAT            = 'float';
    const TYPE_NUMERIC          = 'numeric';
    const TYPE_DECIMAL          = 'decimal';
    const TYPE_DATE             = 'date';
    const TYPE_TIMESTAMP        = 'timestamp'; // Capable to support date-time from 1970 + auto-triggers in some RDBMS
    const TYPE_DATETIME         = 'datetime'; // Capable to support long date-time before 1970
    const TYPE_TEXT             = 'text';
    const TYPE_BLOB             = 'blob'; // Used for back compatibility, when query param can't use statement options
    const TYPE_VARBINARY        = 'varbinary'; // A real blob, stored as binary inside DB

    // Deprecated column types, support is left only in MySQL adapter.
    const TYPE_TINYINT          = 'tinyint';        // Internally converted to TYPE_SMALLINT
    const TYPE_CHAR             = 'char';           // Internally converted to TYPE_TEXT
    const TYPE_VARCHAR          = 'varchar';        // Internally converted to TYPE_TEXT
    const TYPE_LONGVARCHAR      = 'longvarchar';    // Internally converted to TYPE_TEXT
    const TYPE_CLOB             = 'cblob';          // Internally converted to TYPE_TEXT
    const TYPE_DOUBLE           = 'double';         // Internally converted to TYPE_FLOAT
    const TYPE_REAL             = 'real';           // Internally converted to TYPE_FLOAT
    const TYPE_TIME             = 'time';           // Internally converted to TYPE_TIMESTAMP
    const TYPE_BINARY           = 'binary';         // Internally converted to TYPE_BLOB
    const TYPE_LONGVARBINARY    = 'longvarbinary';  // Internally converted to TYPE_BLOB

    /**
     * Default and maximal TEXT and BLOB columns sizes we can support for different DB systems.
     */
    const DEFAULT_TEXT_SIZE     = 1024;
    const MAX_TEXT_SIZE         = 2147483648;
    const MAX_VARBINARY_SIZE    = 2147483648;

    /**
     * Default values for timestampses - fill with current timestamp on inserting record, on changing and both cases
     */
    const TIMESTAMP_INIT_UPDATE = 'TIMESTAMP_INIT_UPDATE';
    const TIMESTAMP_INIT        = 'TIMESTAMP_INIT';
    const TIMESTAMP_UPDATE      = 'TIMESTAMP_UPDATE';

    /**
     * Actions used for foreign keys
     */
    const ACTION_CASCADE        = 'CASCADE';
    const ACTION_SET_NULL       = 'SET NULL';
    const ACTION_NO_ACTION      = 'NO ACTION';
    const ACTION_RESTRICT       = 'RESTRICT';
    const ACTION_SET_DEFAULT    = 'SET DEFAULT';

    /**
     * Indexes
     */
    const INDEX_TYPE_PRIMARY    = 'primary';
    const INDEX_TYPE_UNIQUE     = 'unique';
    const INDEX_TYPE_INDEX      = 'index';
    const INDEX_TYPE_FULLTEXT   = 'fulltext';

    const FK_ACTION_CASCADE     = 'CASCADE';
    const FK_ACTION_SET_NULL    = 'SET NULL';
    const FK_ACTION_NO_ACTION   = 'NO ACTION';
    const FK_ACTION_RESTRICT    = 'RESTRICT';
    const FK_ACTION_SET_DEFAULT = 'SET DEFAULT';

    const INSERT_ON_DUPLICATE   = 1;
    const INSERT_IGNORE         = 2;

    const ISO_DATE_FORMAT       = 'yyyy-MM-dd';
    const ISO_DATETIME_FORMAT   = 'yyyy-MM-dd HH-mm-ss';

    const INTERVAL_SECOND       = 'SECOND';
    const INTERVAL_MINUTE       = 'MINUTES';
    const INTERVAL_HOUR         = 'HOURS';
    const INTERVAL_DAY          = 'DAYS';
    const INTERVAL_MONTH        = 'MONTHS';
    const INTERVAL_YEAR         = 'YEARS';
}
```

# Example:

```php
<?php
include "Abstract.php";

/**
 * Processor_DB_Example
 */
class Processor_DB_Example extends Processor_DB_Abstract
{
    public function preImport(){
        // Adding/modifying a column using the built in method
        $options = array(
            'nullable' => true,
            'default'  => null
        );
        $this->modifyColumn('Barcode', Processor_DB_Abstract::TYPE_TEXT, 64, $options, null);
        $this->modifyColumn('Supplier code', Processor_DB_Abstract::TYPE_TEXT, 64, $options, null);
        $this->modifyColumn('Height', Processor_DB_Abstract::TYPE_DECIMAL, array(2,6), $options, null);
        $this->modifyColumn('Width',  Processor_DB_Abstract::TYPE_DECIMAL, array(2,6), $options, null);
        $this->modifyColumn('Length', Processor_DB_Abstract::TYPE_DECIMAL, array(2,6), $options, null);
        $this->modifyColumn('Weight', Processor_DB_Abstract::TYPE_DECIMAL, array(2,6), $options, null);
        $this->modifyColumn('Purchase price', Processor_DB_Abstract::TYPE_DECIMAL, array(2,6), $options, null);
        $this->modifyColumn('MOV', Processor_DB_Abstract::TYPE_DECIMAL, array(2,6), $options, null);
        $this->modifyColumn('RRP', Processor_DB_Abstract::TYPE_DECIMAL, array(2,6), $options, null);
        $this->modifyColumn('MOQ', Processor_DB_Abstract::TYPE_INTEGER, 3, $options, null);
        $this->modifyColumn('Lead-time', Processor_DB_Abstract::TYPE_INTEGER, 3, $options, null);
        $this->modifyColumn('Pack Size', Processor_DB_Abstract::TYPE_INTEGER, 3, $options, null);

        $this->addColumn('room', Processor_DB_Abstract::TYPE_TEXT);
        $this->addColumn('meta_description', Processor_DB_Abstract::TYPE_TEXT, 255);
        $this->addColumn('meta_keywords', Processor_DB_Abstract::TYPE_TEXT, 255);
        $this->addColumn('media_gallery', Processor_DB_Abstract::TYPE_TEXT);
        $this->addColumn('categories', Processor_DB_Abstract::TYPE_TEXT);
        return $this;
    }

    public function postImport(){
        $SQL = "UPDATE `" . $this->getTableName() . "` SET `Attributes Sets`=REPLACE(`Attributes Sets`,\"é\",\"e\") WHERE 1";
        $this->query($SQL);
        return $this;
    }
}
```