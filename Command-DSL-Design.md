#####Command Definition Syntax
<pre>
{
  "command": "task1:profile1->commandA,task2->task3:profile3",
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
