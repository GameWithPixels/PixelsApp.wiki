# General

The official app that lets you connect to your Pixels electronic dice.

Download app for iOS [here](https://apps.apple.com/us/app/pixels-the-electronic-dice/id1532993928).
Android app coming soon.

The app has a toolbar on the bottom that gives you access to the most used features.
Some more rarely used features are accessible from the hamburger menu on the top left corner.

# Connecting to your dice

Go to the Dice Bag screen (right most icon in the toolbar).

Tap the "+" button. After a short delay, the app should list the dice that are tuned on and within Bluetooth range.

Select one or more dice that you want to connect to.
You don't need to do this every time your run the app,
once a die is added to your dice bag the app will automatically try to reconnect to it.

If no die appears, please do the following checks:
* Die is charged and out of the case (rolling it should light it up)
* Die is nearby your phone
* Bluetooth is turned on in your phone settings
* You have given permission to the app to use Bluetooth

# Customizing your dice

The app comes with a number of predefined lighting patterns.
You may start to use them right away or create new ones.

## Home screen

To try an existing profile on your dice, go to the Home screen
and tap on a profile. Then select the dice for which you want to activate the profile.

## Profiles screen

From this screen you can add, edit and delete profiles.

Tap on a profile to edit it, or on the "+" button to create a new one.

A profile defines when and how a dice will light up. It is made of a list of rules.
Each rule has a condition (the "If" block) and a series of actions (the "Then" blocks).

A condition describes when to apply the associated series of actions.
For example the condition can be "The die is picked up" or "The die roll is less than 3".

Each action will either trigger a lighting pattern or an audio clip.
Optionally for lighting patterns, you may specific on which face the lighting pattern should play
and how many times it will do so.

## Patterns screen

From this screen you can add, edit and delete patterns.

A lighting pattern defines how your dice LEDs will light up.
There are different types of patterns, each type having its own set of parameters.

Tap on a pattern to edit it, or on the "+" button to create a new one.

### Preview

Try out the pattern on your die by tapping the Play button and selecting your die.

Note: this removes the active profile on the die.

### Simple Flashes

TBD

### Colorful Rainbow

TBD

### RGB Pattern

TBD

### Gradient Pattern

TBD

### Simple Gradient

TBD

## Presets

From this screen you can add, edit and delete presets.
Presets allow you to quickly activate profiles on your dice.

This is particularly useful for changing the profiles of multiple dice at once.

Tap on a preset to edit it, or on the "+" button to create a new one.

A preset is made up of a list of individual "die - profile" pairings.

Note: the home screen also list presets, tapping one will activate it.

# Menu

## LED Patterns

From this screen you can add, edit and delete LED patterns.

You can import LES patterns from an image, with each line of the image
showing how the corresponding LED will light up over time.

The image needs to be in PNG format, have no more than 20 pixels in height and 2000 pixels in width.

## Audio Clips

From this screen you can add and delete Audio Clips.

You can import your own sends as Audio Clips. Support format are Wave and Mp3.

## Default Rules

??

## JSON Patterns

TBD

# Thesaurus

* Dice Bag
* Pattern
  * Simple Gradient
  * LED/RGB Pattern
  * Gradient Pattern
* Profile
  * Rule
  * Action
  * Audio clip
* Preset
