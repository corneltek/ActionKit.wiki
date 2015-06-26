Action generator accepts different kinds of action template.

To generate action from FileBasedActionTemplate:

```php
$generator = new ActionKit\ActionGenerator();

// register action template to generator
$generator->registerTemplate('FileBasedActionTemplate', new FileBasedActionTemplate());

// load action template from generator
$template = $generator->loadTemplate('FileBasedActionTemplate');

// register action to template
$runner = new ActionKit\ActionRunner;
$template->register($runner, 'FileBasedActionTemplate', array(
    'action_class' => 'User\\Action\\BulkUpdateUser',
    'template' => '@ActionKit/RecordAction.html.twig',
    'variables' => array(
        'record_class' => 'User\\Model\\User',
        'base_class' => 'ActionKit\\RecordAction\\CreateRecordAction'
    )
));

// generate action 
$generatedAction = $generator->generate('FileBasedActionTemplate', 'User\Action\BulkUpdateUser', 
    $runner->dynamicActions[$className]['actionArgs']);

// load class 
$generatedAction->load();
```
