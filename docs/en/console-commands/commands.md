---
title: "Command Objects"
description: "Create CakePHP commands: build custom CLI tools, handle arguments, implement execute logic, and automate development tasks efficiently."
---

# Command Objects

`class` Cake\\Console\\**Command**

CakePHP comes with a number of built-in commands for speeding up your
development, and automating routine tasks. You can use these same libraries to
create commands for your application and plugins.

## Creating a Command

Let's create our first Command. For this example, we'll create a
simple Hello world command. In your application's **src/Command** directory create
**HelloCommand.php**. Put the following code inside it:

```php
<?php
namespace App\Command;

use Cake\Command\Command;
use Cake\Console\Arguments;
use Cake\Console\ConsoleIo;

class HelloCommand extends Command
{
    public function execute(Arguments $args, ConsoleIo $io): int
    {
        $io->out('Hello world.');

        return static::CODE_SUCCESS;
    }
}
```

Command classes must implement an `execute()` method that does the bulk of
their work. This method is called when a command is invoked. Let's call our
first command. From your application directory, run:

```bash
bin/cake hello
```

You should see the following output:

    Hello world.

::: info Added in version 5.4.0
In CakePHP 5.4 and newer, the `Arguments` and `ConsoleIo` instances are also
available on the command instance as `$this->args` and `$this->io` properties.
This lets you access input, output, and arguments inside your command methods
without passing these objects down from `execute()`.

This will become the default in CakePHP 6.0, where the `execute()` method
signature will no longer include `Arguments $args` and `ConsoleIo $io`.
Updating your commands to use `$this->args` and `$this->io` now is
recommended.
:::

Our `execute()` method isn't very interesting let's read some input from the
command line:

```php
<?php
namespace App\Command;

use Cake\Command\Command;
use Cake\Console\Arguments;
use Cake\Console\ConsoleIo;
use Cake\Console\ConsoleOptionParser;

class HelloCommand extends Command
{
    protected function buildOptionParser(ConsoleOptionParser $parser): ConsoleOptionParser
    {
        $parser->addArgument('name', [
            'help' => 'What is your name',
        ]);

        return $parser;
    }

    public function execute(Arguments $args, ConsoleIo $io): int
    {
        $name = $args->getArgument('name');
        $io->out("Hello {$name}.");

        return static::CODE_SUCCESS;
    }
}
```

After saving this file, you should be able to run the following command:

```bash
bin/cake hello jillian
```

This outputs:

```text
Hello jillian
```

## Changing the Default Command Name

CakePHP will use conventions to generate the name your commands use on the
command line. If you want to overwrite the generated name implement the
`defaultName()` method in your command:

```php
public static function defaultName(): string
{
    return 'oh_hi';
}
```

The above would make our `HelloCommand` accessible by `cake oh_hi` instead
of `cake hello`.

## Defining Arguments and Options

As we saw in the last example, we can use the `buildOptionParser()` hook
method to define arguments. We can also define options. For example, we could
add a `yell` option to our `HelloCommand`:

```php
// ...
protected function buildOptionParser(ConsoleOptionParser $parser): ConsoleOptionParser
{
    $parser
        ->addArgument('name', [
            'help' => 'What is your name',
        ])
        ->addOption('yell', [
            'help' => 'Shout the name',
            'boolean' => true,
        ]);

    return $parser;
}

public function execute(Arguments $args, ConsoleIo $io): int
{
    $name = $args->getArgument('name');
    if ($args->getOption('yell')) {
        $name = mb_strtoupper($name);
    }
    $io->out("Hello {$name}.");

    return static::CODE_SUCCESS;
}
```

See the [Option Parsers](../console-commands/option-parsers) section for more information.

## Creating Output

Commands are provided a `ConsoleIo` instance when executed. This object allows
you to interact with `Cake\Console\ConsoleIo::out()` and
`Cake\Console\ConsoleIo::err()` to emit on `stdout`, and
`stderr`. Files can be created with overwrite confirmation with
`Cake\Console\ConsoleIo::createFile()`. [Command Helpers](../console-commands/input-output#command-helpers)
provide 'macros' for output generation. See the
[Command Input/Output](../console-commands/input-output) section for more information.

## Using Models in Commands

You'll often need access to your application's business logic in console
commands. You can load models in commands, just as you would in a controller
using `$this->fetchTable()` since command use the `LocatorAwareTrait`:

```php
<?php
declare(strict_types=1);

namespace App\Command;

use Cake\Command\Command;
use Cake\Console\Arguments;
use Cake\Console\ConsoleIo;
use Cake\Console\ConsoleOptionParser;

class UserCommand extends Command
{
    // Define the default table. This allows you to use `fetchTable()` without any argument.
    protected ?string $defaultTable = 'Users';

    protected function buildOptionParser(ConsoleOptionParser $parser): ConsoleOptionParser
    {
        $parser
            ->addArgument('name', [
                'help' => 'What is your name',
            ]);

        return $parser;
    }

    public function execute(Arguments $args, ConsoleIo $io): int
    {
        $name = $args->getArgument('name');
        $user = $this->fetchTable()->findByUsername($name)->first();

        $io->out(print_r($user, true));

        return static::CODE_SUCCESS;
    }
}
```

The above command, will fetch a user by username and display the information
stored in the database.

## Exit Codes and Stopping Execution

When your commands hit an unrecoverable error you can use the `abort()` method
to terminate execution:

```php
// ...
public function execute(Arguments $args, ConsoleIo $io): int
{
    $name = $args->getArgument('name');
    if (mb_strlen($name) < 4) {
        // Halt execution, output to stderr, and set exit code to 1
        $io->error('Name must be at least 4 characters long.');
        $this->abort();
    }

    return static::CODE_SUCCESS;
}
```

You can also use `abort()` on the `$io` object to emit a message and code:

```php
public function execute(Arguments $args, ConsoleIo $io): int
{
    $name = $args->getArgument('name');
    if (mb_strlen($name) < 4) {
        // Halt execution, output to stderr, and set exit code to 99
        $io->abort('Name must be at least 4 characters long.', 99);
    }

    return static::CODE_SUCCESS;
}
```

You can pass any desired exit code into `abort()`.

> [!TIP]
> Avoid exit codes 64 - 78, as they have specific meanings described by
> `sysexits.h`. Avoid exit codes above 127, as these are used to indicate
> process exit by signal, such as SIGKILL or SIGSEGV.
>
> You can read more about conventional exit codes in the sysexit manual page
> on most Unix systems (`man sysexits`), or the `System Error Codes` help
> page in Windows.

## Calling other Commands

You may need to call other commands from your command. You can use
`executeCommand` to do that:

```php
// You can pass an array of CLI options and arguments.
$this->executeCommand(OtherCommand::class, ['--verbose', 'deploy']);

// Can pass an instance of the command if it has constructor args
$command = new OtherCommand($otherArgs);
$this->executeCommand($command, ['--verbose', 'deploy']);
```

> [!NOTE]
> When calling `executeCommand()` in a loop, it is recommended to pass in the
> parent command's `ConsoleIo` instance as the optional 3rd argument to
> avoid a potential "open files" limit that could occur in some environments.

## Setting Command Description

You may want to set a command description via:

```php
class UserCommand extends Command
{
    public static function getDescription(): string
    {
        return 'My custom description';
    }
}
```

This will show your description in the Cake CLI:

```bash
bin/cake
```

```text
App:
  - user
  └─── My custom description
```

As well as in the help section of your command:

```bash
cake user --help
```

```text
My custom description

Usage:
cake user [-h] [-q] [-v]
```

## Subcommand Validation

::: info Added in version 5.4.0
Strict validation for unknown subcommands was added in 5.4.0.
:::

When a parent command has registered subcommands (e.g. `i18n extract`,
`i18n init`), CakePHP rejects unknown positional tokens that follow the
parent name. Previously, typos such as `bin/cake i18n nonsense` silently
invoked the parent command and discarded the trailing token; now you get a
clear error listing the available subcommands:

```text
$ bin/cake i18n nonsense
Error: Unknown command `cake i18n nonsense`.
Available subcommands: `i18n extract`, `i18n init`.
Run `cake i18n --help` to see usage.
```

This only kicks in when the parent command has sibling subcommands. Commands
that accept arbitrary positional arguments (e.g. `routes generate`) are
unaffected, and option-like tokens (`--help`, `-v`) following the command
name continue to be forwarded to the parser.

## Grouping Commands

By default, in the help output CakePHP will group commands into core, app, and
plugin groups. You can customize the grouping of commands by implementing
`getGroup()`:

```php
class CleanupCommand extends Command
{
    public static function getGroup(): string
    {
        return 'maintenance';
    }
}
```

::: info Added in version 5.3.0
Custom grouping support was added.
:::

## Replacing Commands

`CommandCollection::replace()` allows you to replace an existing command in the
collection without needing to remove and re-add it. This is particularly useful
when using `autoDiscover` and you want to replace a command with a customized
version:

```php
// In your Application::console() method
public function console(CommandCollection $commands): CommandCollection
{
    $commands = parent::console($commands);
    $commands->replace('some_plugin_command', MyCustomCommand::class);

    return $commands;
}
```

::: info Added in version 5.3.0
`CommandCollection::replace()` was added.
:::

## Customizing the Help Header

By default, `bin/cake help` displays a CakePHP version header at the top of
command listings. When the CakePHP version cannot be determined (e.g. when the
console package is used outside a CakePHP application), the header is omitted
automatically.

You can replace the default header with your own by implementing
`Cake\Core\ConsoleHelpHeaderProviderInterface` on the application class passed
to `CommandRunner`:

```php
<?php
declare(strict_types=1);

namespace App;

use Cake\Core\ConsoleHelpHeaderProviderInterface;
use Cake\Http\BaseApplication;

class Application extends BaseApplication implements ConsoleHelpHeaderProviderInterface
{
    public function getConsoleHelpHeader(): string
    {
        return '<info>MyApp:</info> 1.4.0 (env: prod)';
    }
}
```

When this interface is implemented, `CommandRunner` passes the return value of
`getConsoleHelpHeader()` to `HelpCommand`, replacing the default CakePHP header.
Console markup tags such as `<info>` and `<comment>` are supported in the
returned string.

::: info Added in version 5.4.0
`ConsoleHelpHeaderProviderInterface` was added.
:::

## Tree Output Helper

The `TreeHelper` outputs an array as a tree structure. This is useful for
displaying filesystem directories or any hierarchical data:

```php
public function execute(Arguments $args, ConsoleIo $io): int
{
    $helper = $io->helper('Tree');
    $helper->output([
        'src' => [
            'Controller',
            'Model',
            'View',
        ],
        'tests' => [
            'TestCase',
        ],
    ]);

    return static::CODE_SUCCESS;
}
```

::: info Added in version 5.3.0
The `TreeHelper` was added.
:::

<a id="console-integration-testing"></a>

## Testing Commands

To make testing console applications easier, CakePHP comes with a
`ConsoleIntegrationTestTrait` trait that can be used to test console applications
and assert against their results.

To get started testing your console application, create a test case that uses the
`Cake\Console\TestSuite\ConsoleIntegrationTestTrait` trait. This trait contains a method
`exec()` that is used to execute your command. You can pass the same string
you would use in the CLI to this method.

Let's start with a very simple command, located in
**src/Command/UpdateTableCommand.php**:

```php
namespace App\Command;

use Cake\Command\Command;
use Cake\Console\Arguments;
use Cake\Console\ConsoleIo;
use Cake\Console\ConsoleOptionParser;

class UpdateTableCommand extends Command
{
    protected function buildOptionParser(ConsoleOptionParser $parser): ConsoleOptionParser
    {
        $parser->setDescription('My cool console app');

        return $parser;
    }
}
```

To write an integration test for this command, we would create a test case in
**tests/TestCase/Command/UpdateTableTest.php** that uses the
`Cake\Console\TestSuite\ConsoleIntegrationTestTrait` trait. This command doesn't do much at the
moment, but let's just test that our command's description is displayed in `stdout`:

```php
namespace App\Test\TestCase\Command;

use Cake\Console\TestSuite\ConsoleIntegrationTestTrait;
use Cake\TestSuite\TestCase;

class UpdateTableCommandTest extends TestCase
{
    use ConsoleIntegrationTestTrait;

    public function testDescriptionOutput()
    {
        $this->exec('update_table --help');
        $this->assertOutputContains('My cool console app');
    }
}
```

Our test passes! While this is very trivial example, it shows that creating an
integration test case for console applications can follow command line
conventions. Let's continue by adding more logic to our command:

```php
namespace App\Command;

use Cake\Command\Command;
use Cake\Console\Arguments;
use Cake\Console\ConsoleIo;
use Cake\Console\ConsoleOptionParser;
use Cake\I18n\DateTime;

class UpdateTableCommand extends Command
{
    protected function buildOptionParser(ConsoleOptionParser $parser): ConsoleOptionParser
    {
        $parser
            ->setDescription('My cool console app')
            ->addArgument('table', [
                'help' => 'Table to update',
                'required' => true,
            ]);

        return $parser;
    }

    public function execute(Arguments $args, ConsoleIo $io): int
    {
        $table = $args->getArgument('table');
        $this->fetchTable($table)->updateQuery()
            ->set([
                'modified' => new DateTime(),
            ])
            ->execute();

        return static::CODE_SUCCESS;
    }
}
```

This is a more complete command that has required options and relevant logic.
Modify your test case to the following snippet of code:

```php
namespace Cake\Test\TestCase\Command;

use Cake\Command\Command;
use Cake\I18n\DateTime;
use Cake\Console\TestSuite\ConsoleIntegrationTestTrait;
use Cake\TestSuite\TestCase;

class UpdateTableCommandTest extends TestCase
{
    use ConsoleIntegrationTestTrait;

    protected array $fixtures = [
        // assumes you have a UsersFixture
        'app.Users',
    ];

    public function testDescriptionOutput()
    {
        $this->exec('update_table --help');
        $this->assertOutputContains('My cool console app');
    }

    public function testUpdateModified()
    {
        $now = new DateTime('2017-01-01 00:00:00');
        DateTime::setTestNow($now);

        $this->loadFixtures('Users');

        $this->exec('update_table Users');
        $this->assertExitCode(Command::CODE_SUCCESS);

        $user = $this->getTableLocator()->get('Users')->get(1);
        $this->assertSame($user->modified->timestamp, $now->timestamp);

        DateTime::setTestNow(null);
    }
}
```

As you can see from the `testUpdateModified` method, we are testing that our
command updates the table that we are passing as the first argument. First, we
assert that the command exited with the proper status code, `0`. Then we check
that our command did its work, that is, updated the table we provided and set
the `modified` column to the current time.

Remember, `exec()` will take the same string you type into your CLI, so you
can include options and arguments in your command string.

### Testing Interactive Commands

Consoles are often interactive. Testing interactive commands with the
`Cake\Console\TestSuite\ConsoleIntegrationTestTrait` trait only requires passing the
inputs you expect as the second parameter of `exec()`. They should be
included as an array in the order that you expect them.

Continuing with our example command, let's add an interactive confirmation.
Update the command class to the following:

```php
namespace App\Command;

use Cake\Command\Command;
use Cake\Console\Arguments;
use Cake\Console\ConsoleIo;
use Cake\Console\ConsoleOptionParser;
use Cake\I18n\DateTime;

class UpdateTableCommand extends Command
{
    protected function buildOptionParser(ConsoleOptionParser $parser): ConsoleOptionParser
    {
        $parser
            ->setDescription('My cool console app')
            ->addArgument('table', [
                'help' => 'Table to update',
                'required' => true,
            ]);

        return $parser;
    }

    public function execute(Arguments $args, ConsoleIo $io): int
    {
        $table = $args->getArgument('table');
        if ($io->ask('Are you sure?', 'n', ['y', 'n']) !== 'y') {
            $io->error('You need to be sure.');
            $this->abort();
        }
        $this->fetchTable($table)->updateQuery()
            ->set([
                'modified' => new DateTime(),
            ])
            ->execute();

        return static::CODE_SUCCESS;
    }
}
```

Now that we have an interactive command, we can add a test case that tests
that we receive the proper response, and one that tests that we receive an
incorrect response. Remove the `testUpdateModified` method and, add the following methods to
**tests/TestCase/Command/UpdateTableCommandTest.php**:

```php
public function testUpdateModifiedSure()
{
    $now = new DateTime('2017-01-01 00:00:00');
    DateTime::setTestNow($now);

    $this->loadFixtures('Users');

    $this->exec('update_table Users', ['y']);
    $this->assertExitCode(Command::CODE_SUCCESS);

    $user = $this->getTableLocator()->get('Users')->get(1);
    $this->assertSame($user->modified->timestamp, $now->timestamp);

    DateTime::setTestNow(null);
}

public function testUpdateModifiedUnsure()
{
    $user = $this->getTableLocator()->get('Users')->get(1);
    $original = $user->modified->timestamp;

    $this->exec('my_console best_framework', ['n']);
    $this->assertExitCode(Command::CODE_ERROR);
    $this->assertErrorContains('You need to be sure.');

    $user = $this->getTableLocator()->get('Users')->get(1);
    $this->assertSame($original, $user->timestamp);
}
```

In the first test case, we confirm the question, and records are updated. In the
second test we don't confirm and records are not updated, and we can check that
our error message was written to `stderr`.

### Testing File Creation

Call `mockCreateFile()` before `exec()` to record calls to
`ConsoleIo::createFile()` without writing to disk. For example, if your
`generate` command creates a report, you can check its path and contents:

```php
$this->mockCreateFile();
$this->exec('generate');

$this->assertExitSuccess();
$this->assertSame([
    ['path' => 'report.txt', 'contents' => 'No errors'],
], $this->getCreatedFiles());
```

`getCreatedFiles()` returns the files from the most recent `exec()` call in
the order they were created. The stub always returns `true` from `createFile()`.
It skips the check for existing files, so it never prompts for confirmation
to overwrite a file.

To test how your command handles a failed write, use `mockConsoleIo()` to
supply a custom `ConsoleIo`. Pass the output, error output and input stubs
to the constructor so output assertions and interactive input keep working:

```php
$this->mockConsoleIo(function ($out, $err, $in) {
    $io = $this->getMockBuilder(\Cake\Console\ConsoleIo::class)
        ->setConstructorArgs([$out, $err, $in])
        ->onlyMethods(['createFile'])
        ->getMock();
    $io->method('createFile')->willReturn(false);

    return $io;
});
$this->exec('generate');
$this->assertExitError();
```

`mockConsoleIo()` replaces any earlier `mockCreateFile()` or `mockConsoleIo()`
setup for the rest of the test. To keep recording files, return an instance
of `Cake\Console\TestSuite\StubConsoleIo` from the closure.

::: Added in 5.5.0
:::

### Assertion methods

The `Cake\Console\TestSuite\ConsoleIntegrationTestTrait` trait provides a number of
assertion methods that make help assert against console output:

```php
// assert that the command exited as success
$this->assertExitSuccess();

// assert that the command exited as an error
$this->assertExitError();

// assert that the command exited with the expected code
$this->assertExitCode($expected);

// assert that stdout contains a string
$this->assertOutputContains($expected);

// assert that stderr contains a string
$this->assertErrorContains($expected);

// assert that stdout matches a regular expression
$this->assertOutputRegExp($expected);

// assert that stderr matches a regular expression
$this->assertErrorRegExp($expected);
```

### Debug Helpers

You can use `debugOutput()` to output the exit code, stdout and stderr of the
last run command:

```php
$this->exec('update_table Users');
$this->assertExitCode(Command::CODE_SUCCESS);
$this->debugOutput();
```

::: info Added in version 4.2.0
The `debugOutput()` method was added.
:::

## Lifecycle Callbacks

Like Controllers, Commands offer lifecycle events that allow you to observe
the framework calling your application code. Commands have:

- `Command.beforeExecute` is called before a command's `execute()` method.
  The event is passed the `Arguments` parameter as `args` and the
  `ConsoleIo` parameter as `io`. This event cannot be stopped or have its
  result replaced.
- `Command.afterExecute` is called after a command's `execute()` method is
  complete. The event contains `Arguments` as `args`, `ConsoleIo` as
  `io` and the command result as `result`. This event cannot be stopped or
  have its result replaced.

::: info Added in version 5.3.0
The `beforeExecute()` and `afterExecute()` hook methods were added.
:::

### beforeExecute()

`method` Cake\\Console\\Command::**beforeExecute**(EventInterface $event, Arguments $args, ConsoleIo $io): void

Called before the `execute()` method runs. Useful for initialization and
validation:

```php
use Cake\Event\EventInterface;

class MyCommand extends Command
{
    public function beforeExecute(EventInterface $event, Arguments $args, ConsoleIo $io): void
    {
        parent::beforeExecute($event);

        $io->out('Starting command execution');

        if (!$this->checkPrerequisites()) {
            $io->abort('Prerequisites not met');
        }
    }
}
```

### afterExecute()

`method` Cake\\Console\\Command::**afterExecute**(EventInterface $event, Arguments $args, ConsoleIo $io): void

Called after the `execute()` method completes. Useful for cleanup and
logging:

```php
public function afterExecute(EventInterface $event, Arguments $args, ConsoleIo $io, mixed $result): void
{
    parent::afterExecute($event);

    $this->cleanup();
    $io->out('Command execution completed');
}
```
