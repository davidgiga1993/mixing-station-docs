# Actions

Actions are used to assign parameters to custom UI elements or midi controllers.

They defined how and what parameter should be controlled.

To edit an action you need to either edit a custom UI element, or a midi control.
It is recommended to read those pages first.

## General Operation

Each UI element / midi control has one or more slots where actions can be added to.

The follow screenshot shows all slots available:

![action slots](img/actions/action-slots.png)

Each slot gets used for a different purpose. In this example the button has different slots ("Click", "Long Click", "
Color", ...).

As the name implies, the actions in those slots are executed on "Click", "Long Click" or provide a color
to the button.

The small green `On` indicator shows you if an action is enabled or disabled. Disabled actions are ignored. This is important when building multi-function buttons/knobs.

## Action settings

When editing an action, you'll see the following:
![action settings](img/actions/action-settings.png)

The top row contains all general action settings, while the bottom shows the settings
for the currently selected `Action Type`.

This usually means the bottom section defines the exact parameter that will be controlled.

> It's important to note that only actions and parameters compatible to the current UI/Midi control will be shown!
> This means you can't for example assign "Mute" to a Midi Fader, or the "Fader" parameter to a button.

### State

The `Active` button can be used to enable/disable an action. This is useful if you want to have a single button/knob to control
different things. Disabling an action means it won't do anything anymore. It's usually used in conjunction with
the `Midi actions` (see below).

### Tag

Each action can have a tag associated to them. This is used to build multi-function knobs/buttons.
For example if a knob should control pan and when pressing a button it should change to gain.
See [Midi Example](midi.md#example-multi-function-knob) for a concrete example how to use this functionality.

### Label Override

An action provides various text elements that can be displayed in the UI. One of them is the `[label]` element which provides
a short description of the action. Sometimes you want to modify that text to show something else instead. In that case you can
enter text here that should be used as `[label]`.

### Color

Each action emits a color, by default this color is depending on the parameter controlled by the action.

For example channel related actions will emit the color of the channel.

You can this behavior and select a fixed color instead by pressing this entry.

The color emitted by an action can be consumed multiple ways:

- Midi devices supporting color
- UI elements in custom layouts

### Invert

When enabled, the values of the action will be inverted. This might be useful if you want an `on` instead of `mute`
button.

### Value mode

This is only available for actions which refer to on/off values. It defines how an action should change the value

| Mode       | Description                                                                                                                      |
|------------|----------------------------------------------------------------------------------------------------------------------------------|
| On+Off     | Default, the action set the assigned value to on and off                                                                         |
| On only    | The action only sets the value to on if the action receives an `on` event. For example if a button is pressed that is disabled   |
| Off only   | The action only sets the value to off if the action receives an `off` event. For example if an button is pressed that is enabled |
| Always on  | The action only sets the value to on                                                                                             |
| Always off | The action only sets the value to off                                                                                            |
| Readonly   | The action doesn't set any value                                                                                                 |

## Action type

![action types](img/actions/action-types.png)

Depending on the mixer model, more or less action types are available.

The following describes the most common action types:

### App actions

The "App actions" category contains actions that change anything that is app-internal such as:

- Current date/time
- Change selected channel/peq band/layer/sends on fader
- Change mute-enable/fine fader mode
- Trigger macros
- Gain assist
- Open view/layout

> If you're using "Open view" or "Open Layout" and have other actions assigned after those, they won't be executed.
> If you want for example change a layer and open a view with one button press place the "open view" action last.

### Channel actions

Channel actions change parameters related to a channel (for example a mute button or a fader value).

- Bus master channel: Parameter of the current bus master channel
- Current channel: Parameter of the currently selected channel
- Current layer: Parameter of a channel in the currently selected layer
- Fixed channel: Parameter of a fixed channel
- Fixed layer: Parameter of a channel in a fixed layer

The `Follow SoF` setting changes how the value should behave in regard to the currently selected sends on fader mix:
When activated, the `Fader`, `Pan`, and `On` values will be affected by sends on fader. When disabled, these values will
always affect the main mix only.

For Fixed/current layer actions: If `Ignore layer size` is enabled the layer bounds are ignored. For example: Your layer has 4 channels, but you're using "Current Layer -> Offset 5" as value
the action would take the channels from the next layer automatically.

### Console actions

Console actions provide access to mixer parameters other than channels.
Depending on the mixer model, more or less parameters might be available:

- Audio player (on desks where supported)
- Automix
- Clear solo
- FX parameters
- Mutegroups
- Monitor settings
- Console preferences
- Show control (load scenes, next scene, ...)
- Talkback
- Signal generator
- SoftKeys (on desks where supported)

### Modifiers

Modifier actions allow you to change how a value gets updated. You can also use buttons to change numerical values.

- Combine: Combines multiple actions into one, used to change the behavior when a button should light up when using multiple actions at the same time.
- Flash: Make a button flash
- Set value: Set a value either relative or absolute. Does have fade times as well.
- Toggle value: Toggles through a value for example PEQ band type or channel color

Modifier actions can only be assigned to buttons.

#### Set value

The `Set value` action allows you to set an assigned value to a fixed, relative or increment/decrement value.

In addition, a fade time can be set to smoothly transition between the two value points.

In `Relative` and `Inc/Decrement` mode you can also use percentages as input values, for example to increment by `25%`.

Some examples can be found in the [use-cases](use-cases/set-value.md) section.

### MS Presets / Scenes

These actions allow you to recall app-internal presets with a single button:

- MS Scenes
- MS FX Preset
- MS Channel Preset
- MS Routing Preset

### Midi actions

The "Midi" action category contains all actions that are used in combination with a Midi controller.

They allow you to: 

- Change the functionality of knobs/faders by pressing a button
- Send/Receive arbitrary midi values
- Scroll through channels

Since these actions are a bit more complex to understand, they will be explained in the following in more detail:

#### Send/Receive

This action allows you to trigger midi commands of already defined midi controls.
This can be either simple note/cc events triggered via a button, or fader and knobs sending absolute midi values.

To use this action you first need to create a midi device in mixing station and create a midi control.

Example:
Assuming you want to create a button that sends out a Midi "Note On 5" event when you press it.

1. Create midi device
2. Create midi control with the midi event set to `Note on` and Note to `5`
3. Add a button to your custom layout, assign the `Midi->Send/Receive` action to it
4. Select the previously created midi control for this action

#### Action Enable by Tag

This action allows you to change what another midi control (button/fader/knob) is doing.

It enables all actions on your midi device that have the given tag associated, and deactivates all others.
If a midi control doesn't have any action that use the given tag, nothing will be changed.

For example:

- Button: Action Enable by Tag: "Gain"
- Knob 1: Two actions:
  - Current channel -> Pan, Tag set to "Pan" 
  - Current channel -> Gain, Tag set to "Gain"

When pressing the button, Knob 1 will enable the action tagged "Gain" and disable the action "Pan".

A more detailed example can be found in [the midi section](midi.md#example-multi-function-knob).

#### Action Enable

> This action is deprecated and should not be used anymore

This actions changes the `Active` state of another action assigned to a midi control.

Same as "Action Enable by Tag" but only enables a specific action.


#### Action Layer

> This action is deprecated and should not be used anymore

Same as the `Action Enable by Tag` action, but instead of enabling by tag it
enables all actions that are in the same row (action layer).

The `Control name (prefix)` field defines what midi controls should be changed. All controls having
the same prefix in their name will be changed.

Using the same example from above:
Assuming our midi knobs are all called `Knob-1`, `Knob-2`, ... in mixing station, we can now enter
`Knob-` as prefix in the text field, and select `Action 1` to swap the active action of all knobs to the 2. action.

![batch action swap example](img/actions/batch-action-swap-example.png)

You can also use the `Toggle through all` option which will toggle through the active actions of the matching midi
controls
instead of enabling a fixed position.


#### Dummy

> This action is deprecated and should not be used anymore

This action does nothing. It can be used to fill up an action layer in conjunction with the `Action Layer` action.

#### Action ref

This action references to another action of another midi control.

This can be for example used on midi devices with LCDs to show the value of the knobs.

#### Scroll layer

This action moves all channels in the current layer to the left/right. Can only be used by a midi control.

Example:
Your current layer has 12 channels but your midi device only has 8 faders.
You can use this action to scroll inside the current layer to access all 12 channels.

## Label tags

It is possible to use dynamic text as a label for UI items.
To do so, use one of the following label tags:

| Tag            | Action               | Description                                 |
|----------------|----------------------|---------------------------------------------|
| `[label]`      | Any                  | Shows a short description of the action     |
| `[value]`      | Any                  | Shows the current value of the action       |
| `[bpm]`        | FX                   | BPM for 1/4 notes                           |
| `[sofname]`    | Sends on fader       | Name of the current bus master              |
| `[shortLabel]` | Channel actions      | Short version of label                      |
| `[chname]`     | Channel actions      | Current name of the channel                 |
| `[chnum]`      | Channel actions      | Channel type + name (e.g. `Mix 01`)         |
| `[chnumShort]` | Channel actions      | Channel index (e.g. `1`)                    |
| `[sendName]`   | Channel send actions | Name of the channel send used by the action |
| `[fx]`         | FX actions           | Name of the FX type                         |
| `[varname]`    | FX actions           | Name of FX parameter                        |
