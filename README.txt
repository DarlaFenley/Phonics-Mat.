
Phonics Mat - Full Phonics package (teacher voice)
--------------------------------------------------

This package contains an updated Phonics Mat app with additional tiles (digraphs, r-controlled, vowel teams, long vowels).
The /sounds/ folder currently contains placeholder short tones.
Replace them with natural recordings (recommended) — instructions below.

Recommended approach (ElevenLabs example)
----------------------------------------
ElevenLabs produces natural, calm voices. You will need an API key from ElevenLabs.
This example uses curl to upload text and save an MP3 per phoneme. You should generate one short file per phoneme.
Example (replace ELEVEN_API_KEY and VOICE_ID):

curl -X POST "https://api.elevenlabs.io/v1/text-to-speech/VOICE_ID" \
  -H "accept: audio/mpeg" \
  -H "content-type: application/json" \
  -H "xi-api-key: ELEVEN_API_KEY" \
  -d '{"text":"a","voice_settings":{"stability":0.3,"similarity_boost":0.8}}' --output a.mp3

Use the following filenames (place in /sounds/):
a.wav or a.mp3
e.wav, i.wav, o.wav, u.wav
long_a.wav (for 'ā' as in "make"), long_e.wav, long_i.wav, long_o.wav, long_u.wav
b.wav, c.wav, d.wav, ... z.wav
ch.wav, sh.wav, th.wav, ng.wav
ar.wav, er.wav, ir.wav, or.wav, ur.wav
ai.wav, ay.wav, ee.wav, ea.wav, oa.wav, oo.wav, igh.wav, oi.wav, oy.wav, ow.wav, ou.wav

Notes:
- Prefer WAV or high-quality MP3 (22050 Hz mono or better).
- Name files exactly as above. If both .mp3 and .wav exist, the app prefers the .wav in this package.
- After replacing files, upload them to your GitHub Pages repo (overwrite placeholders) and commit.
- Visit your Pages URL and test on iPad. Add to Home Screen to install.

If you'd like, I can generate the files for you using a TTS service if you provide access (or I can provide a script you run locally with your API key).

