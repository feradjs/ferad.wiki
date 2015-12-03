#####Command Definition Syntax
<pre>
{
  + Some task module imports?
  "command": "task1:profile1->commandA:profile1,task2->task3:profile3",
  "commandA": "taskA->taskB"
}
</pre>

#####Options Definition Syntax
<pre>
{
  ":default": {...},
  "task1": {...},
  ":profile1": {...},
  ":profile2": {...},
  ":profile3": ":profile1:profile2"
}
</pre>

#####Features
* Decoupled command pipeline and options definitions
* Option buckets can be applied and reused freely
* Ad-hoc command assembly, for example <code>ferad commandA->commandB:options</code>
* Regular config inheritance
* Parallel commands definition with comma
* Configurators are replaced by configs with predefined chained tasks and task options
* Super-tasks or higher-order tasks for discovering?
* Task imports in configs?
