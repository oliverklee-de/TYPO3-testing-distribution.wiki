# Components of a TYPO3 extension

## Making the extension installable

* add `example-extension/composer.json`
  * composer name (invisible in Extension Manager)
  * composer type
  * extension description
  * dependencies
  * extension key

A minimal example:

```json
{
  "name": "vendor/example-extension",
  "description": "description for example extension",
  "type": "typo3-cms-extension",
  "require": {
    "php": "~8.2.0 ||  ~8.3.0",
    "typo3/cms-core": "^12.4.0",
    "typo3/cms-extbase": "^12.4.0",
    "typo3/cms-fluid": "^12.4.0",
    "typo3/cms-frontend": "^12.4.0"
  },
  "extra": {
    "typo3/cms": {
      "extension-key": "example_extension"
    }
  }
}
```

* add `example-extension/Resources/Public/Icons/Extension.svg`

## Make a new Database Model accessible via TYPO3 backend

### Create SQL database schema

* add `example-extension/ext_tables.sql`
* create database schema
  * each entity is represented by one database table 
    * table name has following structure: `tx_{extension key without underscores}_domain_model_{entity name}`
    * each entity property is represented by one database column  

```sql
CREATE TABLE tx_exampleextension_domain_model_example (
    title       varchar(255)     DEFAULT ''  NOT NULL,
    description text             DEFAULT '',
    foo_foo     tinyint(1)       DEFAULT '1'
);

```

### Create TCA configuration

* add `./Configuration/TCA/{table name}.php`
  * in the example: `example-extension/Configuration/TCA/tx_exampleextension_domain_model_example.php`
* the TCA configures types, validation and backend-UI-related stuff for each entity property
  * see [Documentation](https://docs.typo3.org/m/typo3/reference-tca/main/en-us/) for further information
* add localization files
  * `./Resources/Private/Language/locallang_db.xlf`
  * `./Resources/Private/Language/de.locallang_db.xlf`
* add table icon
  * `./Resources/Public/Icons/{entity name}.svg`

## Making data persistable by Extbase

### Create an entity class and repository

* add `./Classes/Domain/Model/{entity name}.php`
  * extend `TYPO3\CMS\Extbase\DomainObject\AbstractEntity`
  * add database columns as class properties
  * add getter and setter for each property
* add `./Classes/Domain/Repository/{entity name}Repository.php`
  * extend `TYPO3\CMS\Extbase\Persistence\Repository`
* add tests
  * test getters and setters for entity class
  * test find methods of repository
  * test if test subject is instance of correct super class