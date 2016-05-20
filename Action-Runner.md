ActionRunner helps you integrate ActionKit with your own application, it
can trigger action class generation and action class loading and runs action
object automatically.

ActionRunner checks the input from web forms (GET or POST) and see if there is
a corresponding action to run.

Here is a synopsis of using ActionRunner (extracted from
Phifty\Service\ActionService https://github.com/c9s/Phifty/blob/master/src/Phifty/Service/ActionService.php)

```php
use ActionKit\ActionRunner;
use ActionKit\ServiceContainer;
use ActionKit\ActionTemplate\TwigActionTemplate;
use ActionKit\ActionTemplate\CodeGenActionTemplate;
use ActionKit\ActionTemplate\RecordActionTemplate;
use ActionKit\ActionTemplate\UpdateOrderingRecordActionTemplate;

$container = new ServiceContainer;
$generator = $container['generator'];

// Register Twig-based action template
$generator->registerTemplate('TwigActionTemplate', new TwigActionTemplate);

// Register Codegen-based action template
$generator->registerTemplate('CodeGenActionTemplate', new CodeGenActionTemplate);

// Register RecordAction template for LazyRecord
$generator->registerTemplate('RecordActionTemplate', new RecordActionTemplate);

// Action template for updating record ordering field
$generator->registerTemplate('UpdateOrderingRecordActionTemplate', new UpdateOrderingRecordActionTemplate);

$runner = new ActionRunner($container);
$runner->registerAutoloader();

$output = fopen("php://output", "w");
$result = $runner->handleWith($output, $_REQUEST, $_FILES);
```
