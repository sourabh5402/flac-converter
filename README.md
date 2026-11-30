# FLAC Converter

Convert FLAC files in the browser. Nothing is uploaded.

Live: https://flac-converter.vercel.app

- **WAV (lossless):** bit-exact PCM, keeping the sample rate, bit depth and channels. Imports natively into Premiere Pro, Resolve, Final Cut and DAWs.
- **MP3:** 320/256/192 kbps CBR via [lamejs](https://github.com/zhuker/lamejs), with ID3v2.3 tags and cover art copied from the FLAC.

The whole app is a single static `index.html`. Deploy with:

```bash
vercel deploy --prod
```
