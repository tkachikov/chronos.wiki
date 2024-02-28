# Manual run

In first link to main page Chronos:

`localhost:8000/chronos`

![image](https://github.com/tkachikov/chronos/assets/58747602/562df57c-be83-448e-a060-29f7bc4cd051)

Dashboard view Chronos command. Move to test command link on `chronos:test` and click on green button for run command (Manual run):

![image](https://github.com/tkachikov/chronos/assets/58747602/0263e12e-753a-4d8b-b099-f4772c682fc4)

if the launch is successful, logs will be displayed:

![image](https://github.com/tkachikov/chronos/assets/58747602/706d6524-5d4a-4fb6-9300-520e3a9b38b7)

# Schedule run

Create parameters for the scheduler to execute from Laravel Scheduler:

![image](https://github.com/tkachikov/chronos/assets/58747602/d3cbee22-a624-4ad6-b9a8-ca164a20dcdd)

# Your commands

Chronos automatically searching command in your project. Try create new command in terminal:

`php artisan make:command MyFirstCommand`

and refresh dashboard:
![image](https://github.com/tkachikov/chronos/assets/58747602/dc7aef6d-ae2e-497a-a4d7-ea4055eee500)

# Logs
Set realize in command body for tests:

```php
public function handle()
{
  $sleep = rand(1, 5);
  $this->info("Sleep: $sleep sec");
  sleep($sleep);
}
```

Now runs hasn't logs. Set ChronosRunnerTrait for it!

```php
class MyFirstCommand extends Command
{
  use ChronosRunnerTrait;

  // ...
}
```
After run, logs will be displayed on the command page.

# Off runs

Runs for manual and from scheduler can be off with use attributes in commands. Chronos has 2 attributes:
1. notRunInManual - for off run from web-interface.
2. notRunInSchedule - for off run from Laravel Scheduler.

For off run manuals set attribute `notRunInManual` in command:

```php
#[notRunInManual]
class MyFirstCommand extends Command
{
  // ...
}
```

For off run from scheduler set attribute `notRunInSchedule` in command:

```php
#[notRunInSchedule]
class MyFirstCommand extends Command
{
  // ...
}
```

You can off both launch options:

```php
#[notRunInManual]
#[notRunInSchedule]
class MyFirstCommand extends Command
{
  // ...
}
```