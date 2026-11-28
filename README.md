# SPHERES Meditate

**A binaural meditation instrument with breath guidance and heart-coherence biofeedback.**

**Open it:** https://workingclassbuddha.github.io/spheres-meditate/ (installable on phone and desktop, and works offline after the first visit).

SPHERES pairs research-grounded binaural and isochronic beats with a guided breath and a WebGL sphere that shows the brainwave band the sound is presenting. It is a wellness and creative tool, not a medical device. It says plainly what the evidence does and does not support.

## What it does

- **Journeys** that glide between brainwave bands: Settle (alpha), Deep Meditation (alpha → theta), Sleep Descent (theta → delta), Focus (beta), Gamma 40 (isochronic), Custom.
- **Deliberate sound design:** low carrier tones where binaural beats are heard best, isochronic pulses for fast rates, a tuned drone, breath-linked pad, noise textures, synthesized singing bowls, and convolution reverb. The binaural beat itself is kept dry.
- **The sphere shows frequency as space, not speed:** one wave ring per Hz, drifting slowly. It never flickers.
- **Eyes-closed guidance:** soft tones for each breath phase, or a spoken intro and cues.
- **Heart sensor (optional):** a fingertip over the phone camera gives heart rate, RMSSD and HRV coherence. The sphere's rings smooth out as coherence rises. Processing happens on the device; video is never stored or sent.
- **Blind test (optional):** about half of binaural sessions become hidden controls with no beat, revealed after you rate your calm, so the Journal can tell you whether the beat itself helps you.
- **Intention and reflection:** set an intention before a session and leave a note afterwards. Both are kept in the Journal with your before/after calm, heart data and streaks, stored locally in your browser.

## Run locally

Open `index.html` in a modern browser. For offline use, installation and the camera on phones, serve it over https (or `localhost`). The live link above already does this.

## Files

- `index.html`: the whole app.
- `sw.js`, `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`: offline support and installation.

## Safety

Keep the volume comfortable. Do not use while driving or operating machinery. If you have epilepsy, a seizure disorder, a pacemaker or a psychiatric condition, check with a clinician first.

Report reproducible browser or audio issues in the [issue tracker](https://github.com/workingclassbuddha/spheres-meditate/issues).
