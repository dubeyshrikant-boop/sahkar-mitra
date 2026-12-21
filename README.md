# प्रतिभा — आवाज पॅक (इंटरनेटशिवाय आवाज ओळख) · Boffin Meta LLP

ही शाखा फक्त प्रतिभाच्या आवाज पॅकचे भाग ठेवते. प्रोग्राममधील «⬇ उतरवा व बसवा» बटण हे भाग उतरवते,
प्रत्येक भाग प्रोग्राममध्येच असलेल्या sha256 शी जुळवते आणि मगच बसवते. हाताने काही करायचे नाही.

- पॅक आवृत्ती 1 · 7 भाग (`voice.zip.001` … `.007`) · एकूण 581,792,333 bytes · `manifest.json`
- आत: whisper-cli.exe + DLL (whisper.cpp v1.8.7, MIT), मॉडेल ggml-large-v3-turbo-q5_0 (OpenAI Whisper, MIT),
  GCC runtime DLL (GPL v3 + GCC Runtime Library Exception), libwinpthread (MIT-style). परवाने पॅकमध्येच आहेत.

This branch only holds the parts of Pratibha's offline voice pack. The program downloads them and installs them only
when every part matches the sha256 built into the program.
