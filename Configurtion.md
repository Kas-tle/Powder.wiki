### configVersion
* Default: `4`
* Type: `int`
* For internal use only; Do not edit unless you know what you're doing.

### maxPowdersAtOneTime
* Default: `3`
* Type: `int`
* This is the most Powders that a single user may have applied at one time.

### allowSamePowdersAtOneTime
* Default: `true`
* Type: `boolean`
* If true, a user may apply the same Powder multiple times. If false, a user may only apply the same Powder once at a time.

### secondsBetweenPowderUsage
* Default: `5`
* Type: `int`
* This specifies a cooldown (in seconds) between which a user may apply additional Powders.

### pageLength
* Default: `7`
* Type: `int`
* This caps the number of Powders that will be displayed on a single page when using commands that list Powders, such as `/powder list`.

### listOfLoadedPowders
* Default: `true`
* Type: `boolean`
* If true, the a list of Powders loaded from `powderSources` will be printed to console on a restart or reload. If false, a list of Powders will not be printed on restart or reload.

### asyncMode
* Default: `false`
* Type: `boolean`
* If true, Powder's creation task will be preformed on a separate thread. While this has not caused problems in testing, there is also some degree of inherent danger with asynchronous tasks, so you should eanble it at your own risk. If false, all Powder creation tasks will be performed on the main server thread.

### categoriesEnabled
* Default: `true`
* Type: `boolean`
* If true, Powders will be divided into categories in certain lists, with categories accessible via `/powder categories [page]` to list categories, and `/powder category <category> [page]` to enumerate Powders within a category.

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

### maxCreated
* Default: `100`
* Type: `int`
* This refers to the maximum amount of powders that may be created by players with