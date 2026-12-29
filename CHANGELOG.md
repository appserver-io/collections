# Version 3.0.0

## Bugfixes

* None

## Features

* Compatibility with PHP 8 (requires at least 8.2)
* Use Objct instead of Object of appserver-io/lang, the name is reserved
* Switch unit tests to PHPUnit 10.5

# Version 2.0.0

## Bugfixes

* None

## Features

* Refactoring to work with PHP 7
* Switch to latest appserver-io/lang branch ~4.0

# Version 1.1.0

## Bugfixes

* None

## Features

* Switch to latest appserver-io/lang branch ~3.0

# Version 1.0.2

## Bugfixes

* None

## Features

* Replace array_key_exsist() with isset() function where possible to improve performance

# Version 1.0.1

## Bugfixes

* Bugfix for un-initialized collections within multi threading contexts

## Features

* None

# Version 1.0.0

## Bugfixes

* None

## Features

* Switched to stable dependencies due to version 1.0.0 release

# Version 0.2.0

## Bugfixes

* Several minor bugfixes

## Features

* Applied new file name and comments convention

# Version 0.1.1

## Bugfixes

* None

## Features

* Refactoring ANT PHPUnit execution process
* Composer integration by optimizing folder structure (move bootstrap.php + phpunit.xml.dist => phpunit.xml)
* Switch to new appserver-io/build build- and deployment environment