In addition to what is already existing, I also want to implement a full-screen party popper confetti animation with sound effects when a name is clicked during that 6 seconds name-flying-across-the-screen operation.

Please generate standard HTML, CSS, and JavaScript code that fulfills the following requirements:

Confetti Library: Integrate the lightweight canvas-confetti library via CDN ([https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js](https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js)).

Animation Effect: Trigger a realistic multi-angle particle burst originating from the lower half of the viewport upon clicking the button.

Audio Effect: Include sound effects triggered simultaneously with the confetti burst. Provide two options in the code:

Option A: Synthesizing a pop sound programmatically using the browser's native Web Audio API (so no external media files are required).

Option B: Playing an .mp3 audio clip using the standard HTML5 Audio object (including resetting currentTime = 0 so rapid clicks replay immediately).

Styling & Layout: Provide basic CSS styling to center the trigger button on the screen with hover/click feedback.

Keep the code organized in a single standalone index.html file with clear inline comments explaining how the sound and confetti functions work.