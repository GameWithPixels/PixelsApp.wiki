#### Table Of Contents

[Get Started](#get-started)  
[Connect To Your Dice](#connect-to-your-dice)  
[Customize Your Dice](#customize-your-dice)  
&nbsp;&nbsp;&nbsp;&nbsp;[Home Screen](#home-screen)  
&nbsp;&nbsp;&nbsp;&nbsp;[Profiles Screen](#profiles-screen)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Edit A Profile](#edit-a-profile)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Edit A Rule](#edit-a-rule)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Activate A Profile](#activate-a-profile)  
&nbsp;&nbsp;&nbsp;&nbsp;[Animations Screen](#animations-screen)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Previewing On Die](#previewing-on-die)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Animation Types](#animations-types)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Simple Flashes](#simple-flashes)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Colorful Rainbow](#colorful-rainbow)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Gradient](#gradient)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Color Design](#color-design)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Gradient With Greyscale Design](#gradient-with-greyscale-design)  
[Menu](#menu)  
&nbsp;&nbsp;&nbsp;&nbsp;[Designs](#designs)  
&nbsp;&nbsp;&nbsp;&nbsp;[Audio Clips](#audio-clips)  
&nbsp;&nbsp;&nbsp;&nbsp;[Import JSON Animation](#import-json-animation)  
&nbsp;&nbsp;&nbsp;&nbsp;[Export Logs](#export-logs)  
&nbsp;&nbsp;&nbsp;&nbsp;[Restore Default Settings](#restore-default-settings)  
[Thesaurus](#thesaurus)  

***

> [!WARNING]  
> This is the guide for the legacy Pixels App that was developed at the time of the Kickstarter campaign.
> It is not supported any longer but concepts such as Profile, Rule and Animation remain relevant.

# Get Started

The official Pixels app that lets you connect to your Pixels electronic dice.

You may download the app for iPhone on the Apple [App Store](https://apps.apple.com/us/app/pixels-the-electronic-dice/id1532993928) and the .apk file for Android phones from the GitHub's releases [page](https://github.com/GameWithPixels/PixelsApp/releases) (eventually we will publish it on the Play Store).

The app has a toolbar on the bottom that gives you access to the most used features. Some extra functionality is available from the menu button located on the top left corner.

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-highlighted-menu-and-toolbar.png" alt="Home screen" width="300"/>

_Home screen with menu button and toolbar pointed out by orange arrows._

# Connect To Your Dice

Go to the Dice Bag screen (right most icon in the toolbar). Be sure to have Bluetooth turned on and give permission to the app to use it. This can be found in your device settings.

_Note: on Android it will ask permission to access your location, this is a required permission to scan for Bluetooth devices. The Pixels app is not using your location in any way._

Tap the "+" button located on the bottom right of the screen. The app will use Bluetooth to scan and find any dice that are turned on and within range. The available dice not already paired with the app will appear on this screen.

Select one or more dice that you want to connect to and tap on "Pair Selected Dice". You do not need to do this every time your run the app, once a die is added to your dice bag the app will connect to it automatically.

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-scanning-screen.png" alt="Scanning screen" width="300"/>

_Scanning screen showing a list of 3 dice with the first one selected and a button at the bottom to pair the selected dice._

If no die appears, please check the following:

- Bluetooth is turned on in your phone settings
- You have given permission to the app to use Bluetooth on iOS and to access the device's location on Android
- Die is charged and out of the case (rolling it should light it up)
- Die is nearby your phone

# Customize Your Dice

The app comes with several predefined animations. You may start to use them right away or create new ones.

## Home Screen

To activate an existing profile on your dice, go to the Home screen and tap on a profile. Then select the dice for which you want to activate the profile.

The Home screen will also let you activate presets, which are described later in the documentation.

## Profiles Screen

From this screen you can add, edit, and delete profiles.

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-profiles-screen.png" alt="Profiles screen" width="300"/>

_Profiles screen showing a list of 3 different profiles with their name, description and a 3D rendering of a die playing the animation._

Tap on a profile to edit it, or on the "+" button to create a new one.

To reveal more options such as duplicate or delete a profile, tap on the expand button located on the right side of the profile's name.

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-profiles-expandable-menu.png" alt="Expanded profile" width="300"/>

_Expanded profile showing more options, with the expand button pointed out by orange arrows_

### Edit A Profile

A profile defines when and how a dice will light up. It is made of a series of rules. Each rule has a condition (the "When" block) and a series of actions (the "Then" and "And" blocks).

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-profile-editing-screen.png" alt="Profile editing screen" width="300"/>

_Profile editing screen showing an activate button and a list of rules with a condition and one or more actions._

Anytime something relevant happens (new orientation detected, the die is picked up, etc.) the die will scan through its list of rules and check if any apply. If it finds a rule with a matching condition, the die will then trigger the corresponding action (or list of actions). Please note that if multiple rules have their condition met by the same event (example: _roll is equal to 20_), the die will only activate the action(s) for the highest rule in the list.

The flowchart below shows the steps to get to the first rule with a condition that matches _roll is equal to 15_.

![Event Flowchart](https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/die-event-flowchart.drawio.svg)

_Note: the last condition is "roll is less or equal to 20" but as the condition above is "roll is greater than 1" it will never get triggered for anything greater than 1._

Tap on the profile's name or description to edit them.

Tap on the "+" button to create a new rule.

To reveal more options such as move up or down, duplicate or delete a rule, tap on the expand button located on the right side of the rule item.

To save your changes, tap on the check mark at the top right corner of the screen.

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-save-button.png" alt="Save button" width="100"/>

_Save button made of a check mark in a round shape._

To go back to the Profiles screen without saving, tap on the arrow at the top left corner of the screen.

### Edit A Rule

A condition describing when to activate the associated series of actions. For example, the condition can be "die is picked up" or "die roll is less than 3".

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-edit-rule-screen.png" alt="Rule editing screen" width="300"/>

_Edit Rule screen showing a condition and 2 actions._

Each action will either play an animation or an audio clip. Optionally for animations, you may specify on which face it should play.

To save your changes, tap on the check mark at the top right corner of the screen.

To go back to the Profile screen without saving, tap on the arrow at the top left corner of the screen.

### Activate A Profile

To activate a profile on a die, go to the home screen, tap on a profile and select a die.

_Note: after modifying a profile on the app, you will need to re-activate it on your dice to synchronize the changes._

## Animations Screen

_This feature was previously named Pattern, screenshots haven't been updated._

From this screen you can add, edit, and delete animations.

An animation defines how your dice LEDs will light up. There are several types of animations, each type having its own set of parameters. You can have the die light up with any combination of colors.

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-lighting-patterns-screen.png" alt="Animations screen" width="300"/>

_Animations screen showing a 2 columns list of animations with their names and a 3D rendering of a die playing the animation._

Tap on an animation to edit it, or on the "+" button to create a new one.

To reveal more options such as duplicate or delete an animation, tap on the expand button located on the right side of the animation's name.

### Previewing On Die

Try out the animation on your die by tapping the Play button and selecting your die.

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-preview-button.jpg" alt="Preview button" width="100"/>

_Preview button made of a triangle play shape and a faint die outline._

### Animation Types

#### Simple Flashes

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-simple-flashes-options.png" alt="Simple Flashes options" width="300"/>

_Available options:_

- Duration: number of seconds the effect will play
- Face Mask: the numbers that will light up
- Color: color of the flashes
- Override color based on face: the color will depend on the face that is up
- Repeat Count: number of times to make it flash
- Fading Sharpness: low value will make the LEDs transition quickly from off to lit up, high value will make them light up slowly

#### Colorful Rainbow

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-colorful-rainbow-options.png" alt="Colorful Rainbow options" width="300"/>

_Available options:_

- Duration: number of seconds the effect will play
- Face Mask: the numbers that will light up
- Repeat Count: number of rainbow cycles
- Fading Sharpness: low value will make the LEDs transition quickly from off to lit up, high value will make them light up slowly
- Traveling order: makes the rainbow to start with a different color on each LED

#### Gradient

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-simple-gradient-options.png" alt="Gradient options" width="300"/>

_Available options:_

- Duration: number of seconds the effect will play
- Face Mask: the numbers that will light up
- Gradient: list of custom selected colors that will be played one after another

#### Color Design

_This feature was previously named Color LED Pattern, screenshots haven't been updated._

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-color-led-pattern-options.png" alt="Color Design options" width="300"/>

_Available options:_

- Duration: number of seconds the effect will play
- Color Design: visual description of how to light up each individual LED over time (each line of the image shows the color of a LED over time)
- Traveling Order: makes the design to start at a different position on each LED

#### Gradient With Greyscale Design

_This feature was previously named Gradient LED Pattern, screenshots haven't been updated._

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-gradient-led-pattern-options.png" alt="Gradient With Greyscale Design options" width="300"/>

_Available options:_

- Duration: number of seconds the effect will play
- Greyscale Design: visual description of the brightness for each individual LED over time (each line of the image shows the brightness of a LED over time)
- Gradient: list of custom selected colors that will be played one after another
- Override color based on face: the color will depend on the face that is up

# Menu

<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/tuto-hamburger-menu.png" alt="Menu items" width="200"/>

_Menu showing a list of options such as Designs and Audio Clips. The app version is displayed at the bottom._

The menu gives access to a few more options. The app version is also shown at the bottom right corner.

## Designs

From this screen you can add, edit, and delete color designs.

You can import color designs from an image, with each line of the image showing how the corresponding LED will light up over time.

An image should be designed assuming the die has its higher face number up.
In that case the bottom line of the image is for face 1, second line from bottom for face 2, etc.

Here is an example file for D20 color design:    
<img src="https://github.com/GameWithPixels/PixelsApp/raw/main/Screenshots/led-pattern-example.png" alt="Color Design Example" width="300"/>

_Colorful image of design with 20 lines and 400 rows._

Note that for a D10, face 0 should be treated has a 10.

The image needs to be in PNG format, have no more than 20 pixels in height and 2000 pixels in width.

## Audio Clips

From this screen you can add, delete and listen to Audio Clips.

You can import your own files, supported format are Wave, Mp3  and Ogg Vorbis.

_Note: to hear audio be sure that your phone is not on silent mode._

## Import JSON Animation

This lets you import your own animation(s) from a JSON file. This is only for people who are familiar with both the JSON format and the data structure of animations.

## Export Logs

Use this option whenever you encounter a problem that you want to report to the developers. It will ask you to save a zip file with all the recent logs from the app. Please attached this zip file to your bug report.

## Restore Default Settings

Restore the app to its original settings. All modifications to profiles and animations will be lost!

# Thesaurus

* Dice Bag:  
  _All dice paired with the application._

  * Animation:  
    _Description of how the dice LED should light up._

    * Gradient:  
      _Custom list of colors that will be played one after the other._

    * Color and Greyscale Designs:
      _Images used to describe how each LED will light up over time. Each line represents a LED._

* Profile:  
  _A list of rules._

  * Rule:  
    _A condition with a list of actions._
    _The condition describes for which event the actions should be triggered._

  * Action:  
    _An animation or an audio clip to play._

  * Audio clip:  
    _A sound played by the app._

* Preset:  
  _A list of associations between dice and profiles._