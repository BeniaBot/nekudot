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

## Word frequencies (`data
ikud.freq`)

- Counts of vocalized word forms, taken from two open texts (only the counts; no text is included):
  - *Miqra according to the Masorah* (MAM), edited by Avi Kadish, via Sefaria. License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
  - Mishnah, *Torat Emet 357* edition, via Sefaria. Public domain.
- The file `nikud.freq` itself is released under the same license, CC BY-SA 4.0. It is a plain text file.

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

## Microsoft Visual C++ runtime

- `msvcp140.dll`, `msvcp140_1.dll`, `vcruntime140.dll`, `vcruntime140_1.dll`
- © Microsoft Corporation. Redistributed under the Microsoft Visual Studio license terms for distributable code.
