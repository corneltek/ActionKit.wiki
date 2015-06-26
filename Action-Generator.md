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

To generate action from RecordActionTemplate:

```php
$generator = new ActionKit\ActionGenerator();

// register action template to generator
$generator->registerTemplate('RecordActionTemplate', new ActionKit\ActionTemplate\RecordActionTemplate());

// load action template from generator
$template = $generator->loadTemplate('RecordActionTemplate');

// register action to template
$runner = new ActionKit\ActionRunner;
$template->register($runner, 'RecordActionTemplate', array(
    'namespace' => 'test',
    'model' => 'testModel',
    'types' => array(
        [ 'name' => 'Create'],
        [ 'name' => 'Update'],
        [ 'name' => 'Delete'],
        [ 'name' => 'BulkDelete']
    )
));

// generate action 
$generatedAction = $generator->generate('RecordActionTemplate',
    'test\Action\UpdatetestModel',
    $runner->dynamicActions[$className]['actionArgs']);

// load class 
$generatedAction->load();
```