## Roadmap ##

### Plugin parts ###

- [Request / Response](https://github.com/jeremy-wdf/wonderwp/wiki/Request---Response)
- [Route](https://github.com/jeremy-wdf/wonderwp/wiki/Route)
- Controller

- [Model / Entity](https://github.com/jeremy-wdf/wonderwp/wiki/Model)
- Factory / service
- [Forms](https://github.com/jeremy-wdf/wonderwp/wiki/Forms)
- [ORM](https://github.com/jeremy-wdf/wonderwp/wiki/ORM)
- Views
- Tests

- Assets
- Api
- [List Class](https://github.com/jeremy-wdf/wonderwp/wiki/List-Class)
- [Translations](https://github.com/jeremy-wdf/wonderwp/wiki/Translations)
- Messenger

### Generic parts ###
- Images
- Mails
- Tasks / Console / WP-CLI
- [PSR? Autoload](https://github.com/jeremy-wdf/wonderwp/wiki/AutoLoading)
- [Dependency injection](https://github.com/jeremy-wdf/wonderwp/wiki/Dependency-Injection)
- Log
- Cache


### Plugin architecture
- admin
    - AdminController.php //Backend Controller
- includes
    - Activator.php //Activation routine (table creation)
    - Deactivator.php //Deactivation routine (if any)
    - Entity.php //Entity definition
    - ListTable.php //List Table
    - Manager.php //Main entry point
    - Form.php //Form definition
- languages
    - myplugin.pot
- public
    - PublicController.php //FrontEnd Controller
- index.php
- myplugin.php