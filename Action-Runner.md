ActionRunner helps you integrate ActionKit with your own application, it triggers the action class generation and action class loading and runs action object automatically.

Here is a synopsis of using ActionRunner (extracted from Phifty\Service\ActionService https://github.com/c9s/Phifty/blob/master/src/Phifty/Service/ActionService.php)

```php
use ActionKit\ActionRunner;
use ActionKit\ServiceContainer;
use ActionKit\ActionTemplate\TwigActionTemplate;
use ActionKit\ActionTemplate\CodeGenActionTemplate;
use ActionKit\ActionTemplate\RecordActionTemplate;
use ActionKit\ActionTemplate\UpdateOrderingRecordActionTemplate;

$container = new ServiceContainer;
$generator = $container['generator'];
$generator->registerTemplate('TwigActionTemplate', new TwigActionTemplate);
$generator->registerTemplate('CodeGenActionTemplate', new CodeGenActionTemplate);
$generator->registerTemplate('RecordActionTemplate', new RecordActionTemplate);
$generator->registerTemplate('UpdateOrderingRecordActionTemplate', new UpdateOrderingRecordActionTemplate);
$action = new ActionRunner($container);
$action->registerAutoloader();

$stdout = fopen("php://stdout", "w");
$result = $runner->handleWith($stdout, $_REQUEST);
```
