# Intro

CSVDump - a tool for dumping CSV files to a MySQL database _fast_.

CSVDump isn't your ordinary, run of the mill dumping tool, though - it allows you to process your data as it's going in, either row by row or column by column (not implemented yet, but soon!).

Using CSVDump is pretty simple:

1. [Download & extract the repo](https://github.com/manticorp/CSVDump/archive/master.zip)
2. Edit `./core/Config.example.php` with your MySQL credentials and save as `./core/Config.php`
3. Copy a CSV file into the `./input` directory
4. Fire up a modern browser, navigate to the install, and you're ready to go!

To clone the repo:

```
git clone https://github.com/manticorp/CSVDump.git ./public_html/CSVDump
```

And to navigate to it:

[http://localhost/CSVDump](http://localhost/CSVDump)

# Usage

## Basic Usage

1. Edit /Core/Config.example.php with your database details and save as Config.php.
2. Place a CSV file in /CSVDump/input.
3. Navigate to the CSVDump directory in your web browser.
4. Type your database name in the input box at the top
5. Click on 'Dump to database.tablename'

# Wiki Contents

1. [Intro](https://github.com/manticorp/CSVDump/wiki/Home) (this page)
2. [Processors](https://github.com/manticorp/CSVDump/wiki/Processors)
    1. [DB Processors](https://github.com/manticorp/CSVDump/wiki/DB-Processors)

# Advanced Usage

CSVDump includes a number of facilities to process your data before, during, and after it's being/been inserted