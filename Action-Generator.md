Action Generator accepts different kinds of action template. it helps you write less code, and provides more flexibility.

There are two kinds of ActionTemplate:

- `ActionKit\ActionTemplate\FileBasedActionTemplate`
- `ActionKit\ActionTemplate\CodeGenActionTemplate`

`FileBasedActionTemplate` is based on Twig Template engine, you can specify a twig template and template arguments to generate a action class. There is a built-in template in ActionKit, which is named as `@ActionKit/RecordAction.html.twig`, and that's used for generating record related actions.

`CodeGenActionTemplate` is based on `CodeGen` and `ClassTemplate` package, it uses PHP to describe AST, and use the AST to generate PHP code. `CodeGenActionTemplate` is more flexible than `FileBasedActionTemplate`, because you can describe the class with properties, traits, methods... programatically.


To generate action from FileBasedActionTemplate:

```php
use ActionKit\ActionTemplate\FileBasedActionTemplate;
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