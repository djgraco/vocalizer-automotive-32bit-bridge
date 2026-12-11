# Vocalizer Automotive 5.5

Vocalizer Automotive provides Nuance Vocalizer voices in NVDA.

## Selecting the synthesizer and voice

1. Open NVDA's Select Synthesizer dialog with **NVDA+Control+S**.
2. Select **Nuance Vocalizer 5.5** and choose **OK**.
3. Open the **Voice** category in NVDA Settings to choose a voice and variant
   and adjust speech rate, pitch and volume.

The synthesizer has the same name in both 32-bit and 64-bit NVDA.
This variant is experimental and may have problems with speech interruption
and queueing.

## License

You need your own valid Vocalizer Automotive license to use the voices.

To enter a license, open **Vocalizer Automotive** in the NVDA menu and choose
**Enter License**. Select your license file and restart NVDA after importing it.

If a license is already present, the menu may offer **Remove License**
instead of **Enter License**. This removes the license from this copy of NVDA.

## Automatic language switching

You can assign a voice to each language:

1. Open **Vocalizer Automotive > Automatic Language Switching Settings**
   in the NVDA menu.
2. Select a language in **Locale Name**.
3. Select the voice to use for that language in **Voice Name**.
4. Repeat for other languages and choose **OK**.

Only languages and voices installed in this copy of NVDA are available.
Enable automatic language switching in NVDA's **Voice** settings. Voice
switching depends on language information supplied by the document or application.

## Audio ducking and SonicPitch

On 64-bit NVDA 2026.2 and later, you can lower other applications' audio
while NVDA speaks. Use **NVDA+Shift+D** to cycle through audio ducking modes.

This variant supports SonicPitch for adjusting speech pitch on 64-bit NVDA.
On 32-bit NVDA, SonicPitch does not process this synthesizer's speech.

## Troubleshooting

### Synthesizer Error

NVDA may display the following message:

- **Could not load the vocalizerAutomotive synthesizer.**
- **Could not load the vocalizerAutomotive32 synthesizer.**

The error dialog uses the driver's internal name. In the synthesizer list,
continue to select **Nuance Vocalizer 5.5**.

This error can occur if no voice is installed, or if your license has not
been imported or is invalid. Check:

1. That at least one Vocalizer Automotive voice add-on is installed and
   enabled. The driver itself does not include voices.
2. That you have imported your own valid license. If needed, use
   **Vocalizer Automotive > Enter License** in the NVDA menu and select your file.

After adding the voice or license, restart NVDA and select
**Nuance Vocalizer 5.5** again. If the error persists, include the exact message
and relevant NVDA log entries when reporting it.

### The synthesizer loads but does not speak

If NVDA accepts the synthesizer selection without an error dialog but speech
is silent, check NVDA's volume, the volume and mute controls in the Windows
volume mixer, and the output device selected in NVDA Settings. Also check
that your headphones or speakers are connected to the correct output.

### The voice does not change with the language

Check the voice assignment for that language and NVDA's automatic language
switching setting. Make sure the document supplies language information
and that you have the appropriate voice installed.

### Reporting a problem

Report problems with this version in the
[project's issue tracker](https://github.com/djgraco/vocalizer-automotive-32bit-bridge/issues).
Include the add-on and NVDA versions, the voice and the steps to reproduce the problem.
