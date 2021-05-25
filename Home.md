# WalrusTimer API Reference

### timer(callback, duration, repeat[OPTIONAL], arguments...[OPTIONAL]) ⇒ <code>real</code>
Executes the callback function in the given amount of frames.

|Param|Type|Description|
|---|---|---|
|callback|function|The callback function to execute.|
|duration|real|Amount of frames it will take for the timer to execute the callback function.|
|repeat [OPTIONAL]|bool|If the timer will repeat after being completed or will be destroyed. Optional, and false by default.|
|arguments... [OPTIONAL]|anything|Arguments that can be used with the callback function. You can have a maximum of 16. Optional.|

**Returns:** The ID corresponding to the timer.

&nbsp;

### timer_ms(callback, duration, repeat[OPTIONAL], arguments...[OPTIONAL]) ⇒ <code>real</code>
Executes the callback function in the given amount of milliseconds. If you're not making use of delta time you probably might want to use the regular timer function instead.

|Param|Type|Description|
|---|---|---|
|callback|function|The callback function to execute.|
|duration|real|Amount of milliseconds it will take for the timer to execute the callback function.|
|repeat [OPTIONAL]|bool|If the timer will repeat after being completed or will be destroyed. Optional, and false by default.|
|arguments... [OPTIONAL]|anything|Arguments that can be used with the callback function. You can have a maximum of 16. Optional.|

**Returns:** The ID corresponding to the timer.

&nbsp;

### timer_trigger(callback, trigger, repeat[OPTIONAL], arguments...[OPTIONAL]) ⇒ <code>real</code>
Executes the callback function whenever the trigger function returns true.

|Param|Type|Description|
|---|---|---|
|callback|function|The callback function to execute.|
|trigger|function|The trigger function that will execute the callback function if there's a true return.|
|repeat [OPTIONAL]|bool|If the timer will repeat after being completed or will be destroyed. Optional, and false by default.|
|arguments... [OPTIONAL]|anything|Arguments that can be used with the callback function. You can have a maximum of 16. Optional.|

**Returns:** The ID corresponding to the timer.

&nbsp;

### timer_destroy(timer) ⇒ <code>bool</code>
Stops and destroys the given timer. Does not need to be called manually after the timer's time runs out.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer to destroy.|

**Returns:** Whether if the given timer was successfully destroyed or not.

&nbsp;

### timer_destroy_object(id) ⇒ <code>real</code>
Stops and destroys all timers that either belong to the given instance or all instances of the given object type.

|Param|Type|Description|
|---|---|---|
|id|instance_id or object_index|The instance ID or the object index that the timers are assigned to. You can also use the "all" keyword.|

**Returns:** Number of timers that have been successfully destroyed.

&nbsp;

### timer_get(timer) ⇒ <code>real or function</code>
Returns either the duration the given timer, or the trigger function if the timer uses that.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer to get the remaining duration of.|

**Returns:** Either the duration or the trigger function of the given timer. Returns -1 if the timer doesn't exist.

&nbsp;

### timer_get_time(timer) ⇒ <code>real</code>
Returns the initial duration that was set for the given timer in either frames or milliseconds. If you want to get the remaining duration, use timer_get instead. Returns -1 if the timer doesn't exist or if the timer uses triggers.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer to get the initial duration of.|

**Returns:** How much time the given timer had initially, in frames or milliseconds.

&nbsp;

### timer_get_type(timer) ⇒ <code>timer_type</code>
Returns whether if the given timer uses frames, milliseconds, or triggers, as timer_type enum.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer to get the type of.|

**Returns:** Whether if the given timer uses frames, milliseconds, or triggers. Returns -1 if the timer doesn't exist.

&nbsp;

### timer_set_paused(timer, pause[OPTIONAL]) ⇒ <code>bool</code>
Pauses the given timer, preventing it from progressing.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer to pause.|
|pause [OPTIONAL]|bool|If the timer should be paused or resumed. When not used, the timer just gets toggled. Optional.|

**Returns:** Whether if the given timer was successfully paused or not.

&nbsp;

### timer_set_paused_object(id, pause[OPTIONAL]) ⇒ <code>real</code>
Pauses all timers that either belong to the given instance or all instances of the given object type.

|Param|Type|Description|
|---|---|---|
|id|instance_id or object_index|The instance ID or the object index that the timers are assigned to. You can also use the "all" keyword.|
|pause [OPTIONAL]|bool|If the timers should be paused or resumed. When not used, the timers just get toggled. Optional.|

**Returns:** Number of timers that have been successfully paused.

&nbsp;

### timer_get_paused(timer) ⇒ <code>bool</code>
Returns whether if the given timer is paused or not.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer.|

**Returns:** Whether if the given timer is paused or not. Returns -1 if the given timer doesn't exist.

&nbsp;

### timer_set_multiplier(timer, multiplier) ⇒ <code>bool</code>
Changes the speed multiplier of the given timer. If not manually changed, it's 1 by default. Has no effect on timers that use triggers.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer to change the speed multiplier of.|
|multiplier|real|The new speed multiplier for the given timer.|

**Returns:** Whether if the given timer's speed multiplier was successfully changed or not.

&nbsp;

### timer_set_multiplier_object(id, multiplier) ⇒ <code>real</code>
Changes the speed multipliers of all timers that either belong to the given instance or all instances of the given object type. If not manually changed, it's 1 by default. Has no effect on timers that use triggers.

|Param|Type|Description|
|---|---|---|
|id|instance_id or object_index|The instance ID or the object index that the timers are assigned to. You can also use the "all" keyword.|
|multiplier|real|The new speed multiplier for the timers.|

**Returns:** Number of timers that have their multiplier changed successfully.

&nbsp;

### timer_get_multiplier(timer) ⇒ <code>real</code>
Returns the speed multiplier of the given timer. If not manually changed, it's 1 by default. Returns -1 if the given timer doesn't exist.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer to get the speed multiplier of.|

**Returns:** The speed multiplier of the given timer.

&nbsp;

### timer_change(timer, duration, change_repeat_time[OPTIONAL]) ⇒ <code>bool</code>
Changes the current remaining duration or the trigger of the given timer.

|Param|Type|Description|
|---|---|---|
|timer|real|The index of the timer to pause.|
|duration|real or function|The new remaining duration or the trigger function for the given timer.|
|change_repeat_time [OPTIONAL]|real|When true, only the time used for the future repeats of the given timer is changed. Optional.|

**Returns:** Whether if the given timer's remaining time was successfully changed or not.

&nbsp;

### timer_system_update()
Must be called every single frame for the timers to work.

&nbsp;

### timer_system_room_end()
Must be called at the end of every room.

&nbsp;

### timer_system_set_tickrate(tick_rate)
Sets the tick rate of the timer system.

|Param|Type|Description|
|---|---|---|
|tick_rate|real|The global tick rate for the timers.|

&nbsp;

### timer_system_get_tickrate() ⇒ <code>real</code>
Returns the tick rate of the timer system.

**Returns:** The global tick rate for the timers.

&nbsp;

### wait(duration, offset[OPTIONAL]) ⇒ <code>bool</code>
Always returns false for a specified interval, after which will return true for one frame. Repeats endlessly, and ignores the timer tick rate.

|Param|Type|Description|
|---|---|---|
|duration|real|The interval between true returns in frames.|
|offset [OPTIONAL]|real|Adds an additional offset to the timer in frames. Optional.|

**Returns:** True or false depending on the interval.

&nbsp;

### current_frames ⇒ <code>real</code>
This is a special variable that can be used to get the frames that have passed so far during the game.