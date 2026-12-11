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

### The synthesizer is missing or does not speak

Check that your Vocalizer Automotive voice add-ons are installed and enabled
and that your license is valid. Restart NVDA after changing voices or the
license. Look for **Nuance Vocalizer 5.5** in the synthesizer list.

If speech is still silent, check the volume and NVDA's selected output device.

### The voice does not change with the language

Check the voice assignment for that language and NVDA's automatic language
switching setting. Make sure the document supplies language information
and that you have the appropriate voice installed.

### Reporting a problem

Report problems with this version in the
[project's issue tracker](https://github.com/djgraco/vocalizer-automotive-32bit-bridge/issues).
Include the add-on and NVDA versions, the voice and the steps to reproduce the problem.
