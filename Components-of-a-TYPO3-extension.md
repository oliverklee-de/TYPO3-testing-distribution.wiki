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

## Create Database Model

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
