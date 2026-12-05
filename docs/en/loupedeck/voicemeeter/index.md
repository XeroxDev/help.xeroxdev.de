---
title: VoiceMeeter
---

# VoiceMeeter

## 1. Badges

{{badges(repo='Loupedeck-plugin-VoiceMeeter', loupedeck='VoiceMeeter')}}

## 2. What is this Plugin?

With this plugin, you can easily control nearly everything about [VoiceMeeter][]. This turns your Loupedeck into a mixer controller for VoiceMeeter.

## 3. Supported operating systems
- [x] Windows
- [ ] MacOS
- [ ] Linux

## 4. Support / Feedback

{{feedback_section('Loupedeck-plugin-VoiceMeeter')}}

## 5. Available Actions

??? tip "Busses"
    - EQ
    - Gain
    - Mono
    - Mute
    - Sel

??? tip "Strips"
    - A1-A5
    - B1-B3
    - Comp
    - Delay
    - Fx 1 and 2
    - Gain
    - Gate
    - Mono
    - Mute
    - Pan x and y
    - PostDelay
    - PostFx 1 and 2
    - PostReverb
    - Reverb
    - Solo
??? tip annotate "Special"
    - Eject
    - Reset
    - Restart
    - Show
    - Shutdown
    - Load
    - Raw Adjustment (1) 
    - Raw Command (2) 
1. This action allows you to send a raw adjustment to VoiceMeeter. This can be useful if you want to adjust a parameter that isn't supported by the plugin yet. These are the current available settings: ![Raw Adjustment](/assets/images/guides/Loupedeck/VoiceMeeter/raw_adjustment.png)
2. This action allows you to send a raw (toggle) commands to VoiceMeeter. This can be useful if you want to execute a command that isn't supported by the plugin yet. See [Raw Command](#raw-command) for the syntax and when the button counts as on. These are the current available settings: ![Raw Adjustment](/assets/images/guides/Loupedeck/VoiceMeeter/raw_command.png)

## 6. How to use it?

1. Install [VoiceMeeter][]
2. Install the Plugin from [Releases][ld-voicemeeter-release] or from the official Loupedeck Store.
3. Add your desired actions to your Loupedeck Profile.
4. Enjoy controlling VoiceMeeter with your Loupedeck!

### Raw Command

The **API** field takes either a single parameter or a small VoiceMeeter script:

- `Strip[0].Mute` toggles that parameter between 0 and 1.
- `Strip[0].A1 = 1; Strip[0].A2 = 0` runs the script. Separate commands with `;`, `,` or line breaks. Commas inside
  quoted text (`Strip[0].Label = "Mic, Desk"`) don't split.
- `%toggle%` sets a parameter to the opposite of its current value, e.g. `Strip[0].Mute = %toggle%; Strip[0].Solo = 0`.

A script button is **on** while VoiceMeeter matches the script:

- Every assignment whose parameter can be read back must currently hold the assigned value.
- `%toggle%` counts as "is 1".
- Assignments that can't be read back (e.g. `Command.Preset[0].Recall = 1`) or that assign text are ignored.
- If nothing is left to check, the button has no state and works as a plain trigger.

### Known limitations

??? warning "Smaller images on named actions"
    Actions you create from a template with a **Display Name** (Raw Command, Levels, ...) get a layout from Loupedeck
    with the image above the name, so the image is drawn smaller than on the built-in actions. The plugin can't change
    that layout. Leaving the name empty makes the image fill the button, but then the action has no name in the list.

??? warning "Custom icons stop live updates"
    Saving an action in Loupedeck's icon editor replaces the live image (state, meter, ...) with a static picture.

??? warning "VoiceMeeter client slots"
    VoiceMeeter accepts a limited number of remote clients (the "R" indicators). Apps that crash or get killed keep
    their slot until VoiceMeeter restarts. If VoiceMeeter drops the plugin's session, the plugin notices and logs in
    again on its own.

## 7. Links

{{links_section('Loupedeck-plugin-VoiceMeeter', 'VoiceMeeterPlugin.lplug4', 'VoiceMeeter')}}

## 8. How to contribute?

Just fork the repository and create PR's.

!!! info
    We're using [release-please][] to optimal release the plugin.
    release-please is following the [Conventional Commits][] specification.
