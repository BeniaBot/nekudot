<div dir="rtl">

# רכיבים של אחרים

נקודDot כוללת רכיבים של אחרים. כל אחד מהם בא עם הרישיון שלו, ו[הרישיון של נקודDot](LICENSE.md) לא מגביל אותם.

</div>

# Third-party components

NekuDot includes the components below. Each comes under its own license, and the [NekuDot license](LICENSE.md) does not limit them.

## Nikud model: dictabert-large-char-menaked

- By DICTA: The Israel Center for Text Analysis.
- Source: <https://huggingface.co/dicta-il/dictabert-large-char-menaked>
- License: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- Changes: converted to ONNX format and quantized.

## Word frequencies (`data\nikud.freq`)

- Counts of vocalized word forms, taken from two open texts (only the counts; no text is included):
  - *Miqra according to the Masorah* (MAM), edited by Avi Kadish, via Sefaria. License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
  - Mishnah, *Torat Emet 357* edition, via Sefaria. Public domain.
- The file `nikud.freq` itself is released under the same license, CC BY-SA 4.0. It is a plain text file.

## Cantillation marks for verses (`data\nikud.teamim`)

- The text of the Hebrew Bible with nikud and cantillation marks, from *Miqra according to the Masorah* (MAM), edited by Avi Kadish, via Sefaria.
  License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Changes: only the verse text is kept, word by word, for verses whose words match the program's verse search; ketiv and qere are kept as ketiv; notes are removed.
- The file `nikud.teamim` is released under the same license, CC BY-SA 4.0. It is a plain text file.

## Aramaic context words (for לָא / לֹא)

- A score for each word: how often it appears near Aramaic לָא versus Hebrew לֹא (only per-word scores; no text is included).
  Computed from the vocalized Babylonian Talmud, *William Davidson Edition*, via Sefaria. License: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

## ONNX Runtime

- Source: <https://github.com/microsoft/onnxruntime>
- License: MIT (full text below).

```
MIT License

Copyright (c) Microsoft Corporation

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Rubik (interface font)

- Copyright 2015 The Rubik Project Authors (<https://github.com/googlefonts/rubik>)
- License: [SIL Open Font License 1.1](https://openfontlicense.org). The full text is installed with the program as `OFL-Rubik.txt`.

## Fluent UI System Icons (symbols on Windows 7 and 8)

- Copyright (c) 2020 Microsoft Corporation (<https://github.com/microsoft/fluentui-system-icons>)
- `NekuDotIcons.ttf` holds 22 of these icons, used only where Windows has no symbol font of its own.
- License: MIT. The full text is installed with the program as `MIT-FluentSystemIcons.txt`.

## Taamey D and Taamey Frank CLM (fonts for nikud and cantillation marks)

Installed into the Windows fonts folder, so that Word and the program show nikud and cantillation marks in place.
They are not removed when the program is uninstalled, because documents may use them.

- **Taamey D** 1.2: Copyright (c) 2021, Ben Denckla, with Reserved Font Name 'Taamey D'. Its glyphs are derived from Taamey Frank CLM Medium.
  Source: <https://bdenckla.github.io/MAM-basics/taamey-d/downloads/>
- **Taamey Frank CLM** 0.110: Copyright (C) 2010 Yoram Gnat, the Culmus project.
  Source (FontForge SFD files): <https://culmus.sourceforge.io/taamim/>
- License: GNU General Public License version 2, with the font exception (a document that embeds the font is not covered by the GPL because of it).
  The full texts are installed with the program as `GPL-2.0.txt`, `LICENSE-TaameyD.txt` and `LICENSE-TaameyFrankCLM.txt`.
  The fonts are distributed unmodified, and their corresponding source is available at the addresses above.

## Microsoft Visual C++ runtime

- `msvcp140.dll`, `msvcp140_1.dll`, `vcruntime140.dll`, `vcruntime140_1.dll`
- © Microsoft Corporation. Redistributed under the Microsoft Visual Studio license terms for distributable code.
