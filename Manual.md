# Introduction to Setting Stacks

Setting Stacks is a Tasker project which partially emulates the behavior of [Setting Profiles](https://play.google.com/store/apps/details?id=com.probeez.profiles&hl=en), which was first released at about the same time Tasker was in its initial beta (ca. spring 2010).  Setting Profiles continues to be a good application, but a lack of maintenance since late 2012 has made it less than compatible with some newer versions of Android and some devices.

# Tasker vs. Setting Profiles

## Tasker

If you're reading this, you're probably aware of how Tasker works when it comes to settings.  When all of the required contexts for a profile become true, the entry task is run.  When any of the contexts becomes false, the exit task is run if there is one and any settings are restored to what they were before the context became true as long as they were changed in the task called during entry.  This makes it difficult to use tasks as building blocks and still have the settings restored.

There's also [a bit of a kink](http://tasker.dinglisch.net/userguide/en/settings.html) when it comes to having multiple profiles that tweak the same setting:

> When multiple profiles that affect a setting are active simultaneously:
>  
> 1. the setting has the value from the most recently activated profile
> 1. when all profiles are inactive, the setting has the value from before any profile was active

This isn't a bad model for some things, but it has two shortcomings:

The first is that applying a setting based on the most-recently-activated profile doesn't always result in the desired behavior.  For example, if there are two profiles called `At Home` and `Overnight` that adjust the ringer volume, the order in which they're triggered determines the final value.  If the device arrives home first and `At Home` sets the ringer volume to 50% and a few hours later `Overnight` sets it to 10%, the ringer stays relatively quiet overnight.  If the device is away from home when the `Overnight` profile engages, the ringer will be set to 10%, but if it arrives home later than that, it will be set to the at-home-but-not-overnight value of 50%.  When the phone rings, the user will be jolted out of bed by a ring much louder than desired.  The only way around this is to put conditional interlocks around applying the settings, which gets very messy very quickly.

The second is that the only settings Tasker can restore are those it's capable of changing.  Using third-party applications like [Secure Settings](http://securesettings.intangibleobject.com) requires dealing with restoration of settings manually.

## Setting Profiles

Setting Profiles works a bit differently than Tasker and has some overlap with its nomenclature.

The user creates _rules_, which are very similar to Tasker's profiles:  there is a set of conditions to be met and a set of actions to be carried out when that happens.  Most actions are one-shot and fire only when the conditions become true; a few have the option to do different things when the conditions cycle back to false.

One of the available actions is activation of a _profile_, which in Setting Profiles parlance is a group of changes to settings (e.g., ringer volume at 80%, screen brightness at 45% and auto-rotation off).  One profile can be designated the default and has its settings applied first because it is always considered active.

When activated, each profile is given a _priority_ used to resolve conflicts.  If there are three active profiles that all alter the ringer volume, the one with the highest priority wins and its value is used.  In the event of a tie, the setting from the profile triggered most recently is used.  When a profile is deactivated, any settings changed by the profile revert to those in the active profile with the highest priority.  If nothing is active, the defaults are used.

The use of priorities effectively creates a stack of profiles and ensures that settings considered most important are applied regardless of the order the rules were satisfied.  In the scenario described above for Tasker, activating the `Overnight` profile with a higher priority than `At Home` (or the `Defaults`) guarantees that the ringer will remain quiet even if the device arrives home in the middle of the night.

Setting Stacks emulates this behavior.


# Installing Setting Stacks

Three steps:

1. Take a moment to read [the license](https://github.com/blrfllabs/settingstacks/blob/master/LICENSE).
1. Download the [Setting Stacks project file](https://raw.githubusercontent.com/blrfllabs/settingstacks/master/Setting_Stacks.prj.xml) to your device, preferably in Tasker's `projects` folder.  On most devices, this will be down a path like `/storage/sdcard/tasker/projects`.
1. Import the file into Tasker.  Andreas Ødegård has a video tutorial on [Pocketables](http://www.pocketables.com/2013/05/how-to-import-tasksprofilesscenesprojects-into-tasker.html) that explains how to do this.
1. Get started!

# Building Tasks

Settings on the device are changed by executing ordinary Tasker tasks that do the same things you would do in the entry task for a profile.  The task should make whatever adjustments are needed and then return.

A good rule of thumb is to build one task for each condition you want satisfied (e.g,. things to be set at night) or per building block (e.g., a "Low-Profile" setting that you use in meetings and at night).

## What Tasks Should Do

Setting Stacks may run any task each time time a Tasker profile is activated or deactivated, so anything that doesn't have the net effect of changing state should be avoided.  It's perfectly safe to set variables, do calculations, make decisions, change settings and call other tasks.  Anything that interacts with the user (e.g., flashing messages, playing sounds or asking for input) must be avoided.

These are the recommended actions:

* Anything with the cog ("setting") icon
* Anything in the *Variables* action category
* Anything in the *Tasker* action category that affects a setting change:
  * Change Icon Set
  * Set Tasker Icon
  * Set Tasker Pref
  * Set Widget Icon
  * Set Widget Label
* Any plugin that changes settings (e.g., Secure Settings)

## Defaults

The Tasker FAQ [swears up and down](http://tasker.dinglisch.net/userguide/en/faqs/faq-how.html#f) that defaults are unnecessary because whatever settings the device had in place before Tasker started are used as the defaults.  This is true to a point, but there are a couple of reasons why defaults are a good thing:

1. They allow the device to be put into a known, sane state.  This means the obnoxious ring tone that was accidentally set during experimentation will be wiped away with one that is preferred.
1. They can be exported for backup or migration to another device without requiring another cycle of manually adjusting the settings.  Setting Stacks will simply put them into effect when Tasker starts.

Setting Stacks does not enforce the use of defaults.  They are very strongly recommended to produce consistent behavior because Tasker will not restore settings made during arbitrarily-deep calls to `Perform Task`, which Setting Stacks uses extensively.  The rest of this document will refer to the task which sets the defaults as `Defaults`.  You can, of course, use any other name you like.

The task which sets the defaults should set a value for any setting which non-default tasks may modify.  This gives Setting Stacks something to fall back on if none of the other tasks that change a setting have been activated.

## Example Tasks

These tasks will be used as examples in the rest of this document:

```
Task "Defaults" - Loud ringer and notification, lock enabled, auto brightness

1. Set Variable          %volume, 9
2. Default Ringtone      Ringer, Bell
3. Ringer Volume         %volume
4. Default Ringtone      Notification, Pixie Dust
5. Notification Volume   %volume
6. Secure Settings        Pattern Lock Enabled
7. Auto Brightness        On
```

```
Task "At Home" - Less-obtrustive ringer and notification, lock disabled

1. Set Variable          %volume, 6
2. Default Ringtone      Ringer, Flutey Phone
3. Ringer Volume         %volume
4. Default Ringtone      Notification, Look At Me
5. Notification Volume   %volume
6. Secure Settings        Pattern Lock Disabled
```

```
Task "Overnight" - Quiet ringer, silent notifications, dim screen

1. Ringer Volume        2
2. Notification Volume  0
3. Auto Brightness      Off
4. Display Brightness   5
```


# Building Profiles

## Initialization

The first profile you'll want to build is something to get everything going when Tasker's monitor starts:

```
Monitor Start -> Perform Task: SS-Initialize, Defaults
```

This initializes Setting Stacks and indicates that the task `Defaults` sets the defaults.

Once you've done that, you can get Setting Stacks running by opening the anonymous task associated with the profile and running it or restarting the device.

## Adding and Removing Settings 

The next thing to do is start building profiles that apply and remove settings as conditions on the device change.  Any Tasker profile which allows entry and exit tasks are allowed is (i.e., anything not containing an `Event`) is a valid candidate for use with Setting Stacks.

There are two tasks which do all of the work and can be called with `Perform Task` in the profile's entry and exit tasks:

* `SS-Enter` - Apply settings when a profile enters
  * **Parameter 1:**  Name of task which applies settings
  * **Parameter 2:**  Setting priority, a number between `0` (lowest) and `9` (highest).  If not provided, the priority will be `0`.  If greater than `9`, the value will be clamped to `9`.  Settings are applied in lowest-to-highest-priority order, so a setting made at priority `6` will overwrite the same setting set at priority `3`.

* `SS-Exit` - Remove previously-applied settings when a profile exits
  * **Parameter 1:**  Name of task which applied the settings.  This must be the same value that was passed into the corresponding invocation of `SS-Enter`.
  * **Parameter 2:**  Setting priority.  This should be the same value provided when `SS-Enter` was called.


Profiles that handle some of the scenarios described earlier might look like this:
```
Wifi Connected MyHomeSSID,*,* -> Perform Task: SS-Enter, At Home, 3
                               <- Perform Task: SS-Exit, At Home, 3
```
```
Time from 22:30 Till 06:00    -> Perform Task: SS-Enter, Overnight, 9
                               <- Perform Task: SS-Exit, Overnight, 3
```

Note that it is perfectly safe to use multiple pairs of `SS-Enter` and `SS-Exit` within a profile to run multiple tasks:
```
Time from 22:30 Till 06:00    -> Perform Task: SS-Enter, Very Quiet Sounds, 9
                                  Perform Task: SS-Enter, Dim Screen, 9
                               <- Perform Task: SS-Exit, Very Quiet Sounds, 9
                                  Perform Task: SS-Exit, Dim Screen, 9
```

# Other Features

## Timed Application of Settings

Settings can be applied for a period of time by calling `SS-Timed Enter`:

* `SS-Timed Enter` - Apply settings for a period of time at a priority above anything that can be set with `SS-Enter`.
  * **Parameter 1:**  Name of task which applies settings as would be passed to `SS-Enter`.
  * **Parameter 2:**  Duration of time the settings should remain applied in seconds.  If no value is provided, Setting Stacks will display a menu offering several candidate durations.  The `No Time` duration is for debugging and will be replaced with `Forever` in a future version.

Once the elapsed time has expired (within two minutes, which is Tasker's minimum interval for these kinds of checks), the task will be undone.  This can be forced ahead of the expiration time by calling `SS-Timed Exit`:

* `SS-Timed Exit` - Remove previously-applied timed settings ahead of the end of its duration.
  * **Parameter 1:**  Name of task which applied the settings as would be passed to `SS-Exit`.

A toggle mechanism is provided to make enabling or disabling a timed task convenient from a Tasker widget:

* `SS-Timed Toggle` - Perform an `SS-Timed Enter` on a task if it is not already present in the list of active timed tasks or an `SS-Timed Exit` if it is.
  * **Parameter 1:**  Name of task which applies the settings as would be passed to `SS-Timed Enter` or `SS-Timed Exit`.


## Viewing Active Settings

Performing `SS-Show Active` will pop up a dialog box showing a list of the active setting tasks in the order they are applied.  Next to each task name is one of the following:

* **D.**  Indicates that the task sets the defaults.  This will always be shown first if there is a default task.
* **A Number.**  Shows the priority level at which the task was applied.  These items will be sorted in ascending order of priority and then in the order in which they were added to the stack.
* **Until Time.**  Shows tasks which were activated manually and the date and time when they will be deactivated.

The dialog box can be dismissed with the back button on your device.

## Verboseness

If the variable `%SS_Verbose` is set, Setting Stacks will use the `Flash` action to post a message during the following events:

* When a setting is activated manually for a period
* When a manually-activated setting's period expires

## Maximum Priority

The default range of priorities is `0` through `9`.  Changing the `SS_MaxPri` variable will allow for different values.  This variable is set in the `SS-Initialize` task.  Increasing the maximum priority will slightly increase the amount of time it takes for `SS-Exit` to complete.  It is not recommended that this variable be changed to a smaller value without restarting your device.

# Everything Else

## Bugs, Deficiencies and To-Dos

Known bugs, ideas for new features or other outstanding issues are stored as [issues](https://github.com/blrfllabs/settingstacks/issues) for the Setting Stacks project on GitHub.

## License

Copyright 2015 Blrfl Laboratories

Setting Stacks is licensed under the Apache License, Version 2.0 (the "License") and may not be used except in compliance with the License.

You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0.

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

## Support

Setting Stacks is provided without support of any kind.  

The author [dogfoods](http://en.wikipedia.org/wiki/Eating_your_own_dog_food) it daily on his personal devices and does his best to weed out as many bugs as possible, but some may slip through.  If you find one or have comments about Setting Stacks, please drop an email to [labs@blrfl.com](mailto:labs@blrfl.com).

## Naming Conventions

The names of everything related to Setting Stacks begins with one of these prefixes:

* `SS-` - Tasks intended for use by end users.
* `SS_` - Profiles, tasks and variables intended for internal use.  Note that because variable names cannot contain hyphens, all variables use this format, even those the user should modify.  See [Issue 3](https://github.com/blrfllabs/settingstacks/issues/3) for a proposed change.
