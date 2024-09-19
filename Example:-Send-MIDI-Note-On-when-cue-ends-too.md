Sometimes people need to interface with systems that respond to Note On events, which as are sent when cues begin, but not to the Note Off events that are sent when the cues end. This shows how you can write a small amount of custom code to send Note On for both situations.

The first step is to set your cue’s [**Started On Beat** message](https://blt-guide.deepsymmetry.org/beat-link-trigger/7.4.1/Expressions_ShowCue.html#cue-started-on-beat-expression) to `Custom`. You can still use the cue dropdown menus to configure the [Note](https://blt-guide.deepsymmetry.org/beat-link-trigger/7.4.1/Shows_Cues.html#started-on-beat-note-spinner) and [Channel](https://blt-guide.deepsymmetry.org/beat-link-trigger/7.4.1/Shows_Cues.html#started-on-beat-channel-spinner) that you want to use, because our code is going to be written to use the values you choose there.

As soon as you pick `Custom` for the message, BLT will open an expression editor for the [Started On-Beat Expression](https://blt-guide.deepsymmetry.org/beat-link-trigger/7.4.1/Expressions_ShowCue.html#cue-started-on-beat-expression) (unless you have already tried putting something into the expression; in that case, you can open the editor by choosing it in the cue’s context or gear menu). Here is the code you want to use in the expression:

```clojure
(when midi-output
  (midi/midi-note-on midi-output started-on-beat-note 127
                     (dec started-on-beat-channel)))
```

That is basically the same as the second example described in the [Activation Expression section](https://blt-guide.deepsymmetry.org/beat-link-trigger/7.4.1/Expressions_Trigger.html#activation-expression) of the User Guide, except modified to work with the values that are available to Cue expressions.

You will then want to also paste the same code into the cue’s [Ended expression](https://blt-guide.deepsymmetry.org/beat-link-trigger/7.4.1/Expressions_ShowCue.html#cue-ended-expression) (context or gear menu > Edit Ended Expression).

That way, the exact same MIDI note message will be sent when the cue ends as when it starts.

If you need a bunch of cues like that, you can add it to your [cue library](https://blt-guide.deepsymmetry.org/beat-link-trigger/7.4.1/Shows_CueLibrary.html), and then create new ones based on that template, picking different notes in the dropdown menus as needed, and avoid having to type and paste the code each time.