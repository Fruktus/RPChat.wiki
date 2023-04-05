This page describes all the currently available effects, their configuration, presets and showcases examples.

## Text Effects
These effects act up on individual characters, without the context of the message as a whole. They can modify individual letters, their appearance and behavior.

### Template
```
name: template
keyword: t_t
options:
- option1: <value: type>
description: template of the effect help
example: {{ t_t: { option1: 0 } }}
```

## Message Effects
These effects act up on the message as a whole, they make it possible to control how the characters are shown (for example one by one), add dramatic pauses between words, run text-based SFX or in other way interact with the way the characters behave as a group.

## Client Effects
These effects act up on the whole RPChat app.
They make it possible to change its appearance by adding pictures, changing layout, setting global music or in other way interact with the app on global level.