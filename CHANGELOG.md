# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.8.1] - 2026-12-21

### Fixed

 - Fixed exception on yml file without any config

## [3.8.0] - 2026-08-11

### Added
- `dest_path` in `import_configurator_model_file` accepts a file name (`.yml` / `.yaml`) in addition to a directory
- Missing destination directories are created when exporting a configurator model file

## [3.7.9] - 2026-04-17

### Added
- Odoo v19 support via JSON-RPC v2 transport (auto-selected when `version >= 19`).

## [3.7.8] - 2026-01-29
### Fixed
- load_batch logs now outputs correct per-object duration when >1s

### Added
- colored logger output, including a compatibility mode for Pycharm
- **languages** option available at the data group level

## [3.7.7] - 2025-12-08

### Fixed
- Many2many field export

## [3.7.6] - 2025-10-25

### Added
- create_xmlid option in import_configurator_model_file
- Allows to use many2one fields with /id suffix in write/create mode

## [3.7.5] - 2025-09-22

### Added
- Suggest to add version parameter on search error

## [3.7.4] - 2025-09-15

### Added
- Extra OdooConnection context language can now be set by adding 'lang' in the auth section.

## [3.7.3]

### Added 

 - OdooConnection context language can now be set using '--lang' argument

## [3.7.2] - 2025-07-28

### Added 

 - Allows to use system_parameter in script files. /!\ This may set some parameters that were ignored before.


## [3.7.1] - 2025-05-12

### Fixed 

 - Avoid unexpected behavior on res.config.settings update


## [3.7.0] - 2025-04-17

### Added

 - Add `SLACK_TOKEN` environment variable
 - Add `dest_path` parameter for imports
 - Add `configurator_version` parameter to define Odoo Configurator version in yml file
 - moved `get_dir_full_path` and `get_file_full_path` static functions to Utils Class

## Fixed

 - Improve slow datas updates with load parameter

## [3.6.10] - 2025-04-06

### Added

 - Add `--slack-token` parameter

## [3.6.9] - 2025-04-04

### Added

 - Add Slack notifications


## [3.6.8] - 2025-02-06

### Fixed

 - Fix imports group_by and record name prefix
 - Update s6r-odoo

## [3.6.7] - 2025-01-23

### Added

 - Allows to use "field_name_ids.ids" to provide a string that will be evaluated to compute the raw values for a many2many field. 
 - Add mysql sql connector and fix duplicates columns

## [3.6.6] - 2024-12-17

### Added

 - Allows to import all the datas of a module with 'import_configurator_module'

## [3.6.5] - 2024-11-25

### Added

 - Update s6r-odoo to version 2.0.0 introducing Record and RecordSet concepts


## [3.6.4] - 2024-11-13

### Fixed

 - Import module no longer auto-apply when initialized before scripts execution
 - Added requests and unidecode dependencies that were missing

### Added
 - Allows to use MySQL connection in python script files
 - Added a new class for utility functions => utils.py
 - new method get_env_var() to get variable environment from yaml files

## [3.6.2] - 2024-11-04

### Added

 - Allows to pass a list of xmlid to import
 - Allows to do csv imports in script mode
 - load_batch method now returns response from API
 - Caching of external_ids is now executed only when explicitly needed
 - Caching of modules is now executed only when explicitly needed

## [3.6.1] - 2024-09-30

### Added

 - Allows to add several connections to different Odoo databases
 - Allows to add sql connections to PostgresSQL and MSSQL databases and use them in script files

## [3.6.0] - 2024-09-25

### Added

 - Create the XLMID on the database when a new one is computed during data import
 - Allows to call script_files in script files
 - Allows to call Config, Users and Modules in script files
 - Improve logging

## [3.5.3] - 2024-09-10

### Fixed

 - Update s6r-odoo


## [3.5.2] - 2024-07-26

### Added

 - Create connection with ORM
 - Improve connection error handling
 - Avoid Odoo Config repetition in script mode

## [3.5.1] - 2024-07-12

### Added

 - Allows to use Scalizer Odoo light ORM in Python specific import files

### Fixed

 - Remove cache system from get_image_local function

## [3.5.0] - 2024-06-27

### Changed

 - Users configuration

### Added 

 - JSON field type:
    ```yml
       field_name/json: [{'key': 'value'}]
    ```
 - Context parameter in import yml file
 - Load optimization
 - XMLID cache optimization

## [3.4.11] - 2024-06-17

### Added 

 - Using many2many fields in export record prefix

## [3.4.10] - 2024-06-11

### Added 

 - Compatibility with Odoo 17.0

## [3.4.9] - 2024-06-05

### Fixed 

 - Improve update of many2many list of xmlid when the record has no xml_id
 - Improve update of Many2one field with a xmlid when the record has no xml_id

## [3.4.8] - 2024-05-23

### Added

 - Allows to import many2many field values with xml_id

### Fixed

 - Improve get_local_file function to avoid to set working directory environment variable 

## [3.4.7] - 2024-05-02

### Added

 - Add get_bitwarden_username and get_bitwarden_field functions


## [3.4.6] - 2024-04-12

### Fixed

 - add allowed_company_ids in context to properly config accounting fields such chart_template_id on res.config.setting
 - update_domain function can be used with several conditions in domain


## [3.4.5] - 2024-03-14

### Added

 - Compute missing xmlid on export

## [3.4.4] - 2024-02-07

### Added

 - Allows multi-company configuration
 - add a context parameter in config

## [3.4.3] - 2024-01-23

### Added

 - Handle Bitwarden two-step login code

## [3.4.2] - 2024-01-18

### Fixed

 - Fix data update when id is retrieved by field key

## [3.4.1] - 2024-01-10

### Changed

 - Update s6r_bitwarden_cli to 1.0.3

## [3.4.0] - 2023-12-27

### Added

 - Allow to retrieve passwords from Bitwarden
 - Allow to type Keepass master password if not provided by env variables or --keepass parameter
 - Allow to get Bitwarden credentials from Keepass. Refactor Keepass functions.

## [3.3.0] - 2023-11-27

### Added

 - Add system_parameter keyword to set ir.config_parameter values
 - Allow to set release_directory and backup release configuration files when release configuration is done

## [3.2.0] - 2023-11-17

### Added

 - Allow to update records in batch with the load function

## [3.1.0] - 2023-07-22

### Added

 - Allow to update records in batch with the load function
 - Allow to set odoo auth params with system environment values
