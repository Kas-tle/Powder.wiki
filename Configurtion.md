***
### configVersion
* Default: `4`
* Type: `int`
* For internal use only; Do not edit unless you know what you're doing.
***
### maxPowdersAtOneTime
* Default: `3`
* Type: `int`
* This is the most Powders that a single user may have applied at one time.
***
### allowSamePowdersAtOneTime
* Default: `true`
* Type: `boolean`
* If true, a user may apply the same Powder multiple times. If false, a user may only apply the same Powder once at a time.
***
### secondsBetweenPowderUsage
* Default: `5`
* Type: `int`
* This specifies a cooldown (in seconds) between which a user may apply additional Powders.
***
### pageLength
* Default: `7`
* Type: `int`
* This caps the number of Powders that will be displayed on a single page when using commands that list Powders, such as `/powder list`.
***
### listOfLoadedPowders
* Default: `true`
* Type: `boolean`
* If true, the a list of Powders loaded from `powderSources` will be printed to console on a restart or reload. If false, a list of Powders will not be printed on restart or reload.
***
### asyncMode
* Default: `false`
* Type: `boolean`
* If true, Powder's creation task will be preformed on a separate thread. While this has not caused problems in testing, there is also some degree of inherent danger with asynchronous tasks, so you should eanble it at your own risk. If false, all Powder creation tasks will be performed on the main server thread.
***
### categoriesEnabled
* Default: `true`
* Type: `boolean`
* If true, Powders will be divided into categories in certain lists, with categories accessible via `/powder categories [page]` to list categories, and `/powder category <category> [page]` to enumerate Powders within a category.
***
### categories
* Type: `array`
* Lists categories. Within this section, the placeholders `{total}` may be used for the number of Powders in the given category, and the placeholder `{total-hidden}` may be used for the number of visible Powders in the given category.
* Categories may be specified as follows in yaml format, with "CategoryName" referring to the desired name of the category:
```yml
categories:
  CategoryName:
    desc: '{total} Emojis'
```
#### desc
* Type: `string`
* A written description of the category. Within the description, the placeholders `{total}` may be used for the number of Powders in the given category, and the placeholder `{total-hidden}` may be used for the number of visible Powders in the given category.
***
### maxCreated
* Default: `100`
* Type: `int`
* This refers to the maximum amount of powders that may be created by players with the `powder.create` permission. Players with the `powder.createany` permission will not be bound by these entry.
***
### towny
* Type: `array`
* Lists the settings for Towny integration.
* Settings in this array may be specified as follows:
```yml
towny:
  maxCreatedTown: 40
```
#### maxCreatedTown
* Default: `40`
* Type: `int`
* Specifies the number of Powders that may be created in any single town.
***
### plotsquared
* Type: `array`
* Lists the settings for PlotSquared integration.
* Settings in this array may be specified as follows:
```yml
plotsquared:
  maxCreatedPlot: 20
```
#### maxCreatedPlot
* Default: `20`
* Type: `int`
* Specifies the number of Powders that may be created in any single plot.
***
### storage
* Type: `array`
* Defines how Powder will store active Powders. Only one storage method should be enabled at a time. If no storage settings are enabled, Powders attached to entities will unload if the chunks containing those entities are unloaded.
* The array is defined as follows:
```yaml
storage:
  mysql:
    use: false
    host: hostname
    port: 3306
    database: databasename
    table: powders
    username: root
    password: password
  sqlite:
    use: false
    file: powders.db
  json:
    use: false
    file: powders.json
```
#### mysql
* Type: `array`
* Defines the connection settings for a MySQL database. More detailed setup information is available on the MySQL feature page. This setting should be used if syncing player Powders across a Minecraft proxy network (Velociy, Waterfall, Bungee, ect.) is required. 
##### use
* Default: `false`
* Type: `boolean`
* If true, a MySQL database will be used to store Powders on the specified connection settings. If false, MySQL will not be used.
##### host
* Default: `localhost`
* Type: `string`
* Specifies the host domain or IP for the MySQL database.
##### port
* Default: `3306`
* Type: `int`
* Specifies the port on which the MySQL database will send outgoing connections to the server.
##### database
* Default: `minecraft`
* Type: `string`
* Specifies the name of the MySQL database.
##### table
* Default: `powders`
* Type: `string`
* Specifies the table on the named MySQL database.
##### username
* Default: `root`
* Type: `string`
* Specifies the username to access the MySQL database.
##### password
* Default: `password`
* Type: `string`
* Specifies the password to access the given user account.
#### sqlite
* Type: `array`
* Defines the settings for an SQlite database. If enabled, the database file will be created within Powder's configuration folder. This setting should be used if you are not familiar with setting up a MySQL database.
##### use
* Default: `false`
* Type: `boolean`
* If true, a SQlite database will be used to store Powders at the specified location. If false, SQlite will not be used.
##### file
* Default: `powders.db`
* Type: `string`
* Defines the filename under which Powder will create an SQlite database.
#### json
* Type: `array`
* Defines the settings for an JSON file storage. If enabled, Powders will be stored within JSON files inside Powder's configuration folder. While this storage solution is easily editable, it is less efficient than SQL storage. It is not recommended for large servers and production environments.
##### use
* Default: `false`
* Type: `boolean`
* If true, JSON file storage will be used to store Powders at the specified location. If false, JSON file storage will not be used.
##### file
* Default: `powders.json`
* Type: `string`
* Defines the filename under which Powder will create the JSON file store.
***
### locale
* Default: `en-us.yml`
* Type: `string`
* Specifies the locale file to use, in relation to the locale folder within Powder's configuration folder. More information about configuring locales can be found on the Locale feature page.
***
### powderSources
* Default: `powders.yml`
* Type: `list`
* Lists file locations within the Powder configuration folder from which to load Powders. A URL to a YML file may also be specified. For more information about creating these YML files, see the Creating Custom Powders page.
***
## Default Configuration
```yaml
configVersion: 4
maxPowdersAtOneTime: 3
allowSamePowdersAtOneTime: true
secondsBetweenPowderUsage: 5
pageLength: 7
listOfLoadedPowders: true
asyncMode: false
categoriesEnabled: true
categories:
  Emojis:
    desc: '{total} Emojis'
  Flags:
    desc: '{total} Flags of Countries'
  Effects:
    desc: '{total} Random Particles / Effects'
  Songs:
    desc: '{total} Songs with Effects'
  Crowns:
    desc: '{total} Particles Around your Head'
maxCreated: 100
towny:
  maxCreatedTown: 40
plotsquared:
  maxCreatedPlot: 20
storage:
  mysql:
    use: false
    host: localhost
    port: 3306
    database: minecraft
    table: powders
    username: root
    password: password
  sqlite:
    use: false
    file: powders.db
  json:
    use: false
    file: powders.json
locale: 'en-us.yml'
powderSources:
  - 'powders.yml'
```