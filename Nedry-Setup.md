# Nedry Setup

Toolchest → System → **Nedry Setup**. Or drag an image onto the desktop.

## Your face

Choose a photo. It gets cropped to a square, scaled to 512 pixels, and replaces the cartoon in the animation. The head still shakes, the finger still wags. The bottom 42% of the photo is the jaw: it moves down with the volume of the voice, so pick a photo where your mouth is roughly in the lower third.

**Remove** puts the cartoon back.

## Your voice

**Record my voice (3 s)**. The browser asks for the microphone once. Say the line: "Ah ah ah, you didn't say the magic word", or the French one, or anything.

The recording is played back through a ring modulator (a 42 Hz sine multiplied into the signal), a bit of saturation, a high-pass and a low-pass filter, and slowed to 90%. That's the recipe for the 1993 robot voice. The **Robot** slider changes the modulator frequency: lower is growlier, higher is more metallic.

The jaw follows the real amplitude of the playback.

Without a recording, the browser's speech synthesis says the line with the lowest pitch it has. Chrome on a Mac picks the old novelty voices if it finds them.

## Language

FR or EN. It changes the phrase in the window, the phrase scrolling in the console, the taunt when you type `please`, and the synthesized voice. The default follows your browser.

## Where it's stored

`localStorage` in your browser, under keys starting with `jp.`. Nothing is uploaded anywhere: the page has a Content Security Policy that forbids it. Clear the browser's site data to erase everything.

## Testing

**Test the lockout** starts the animation right away without waiting for 18:51. **Release** stops it. Useful for checking your photo and voice before the real thing.
