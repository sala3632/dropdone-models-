# Third-party notices

This repository redistributes the following files used by the Drop & Done app for on-device AI source separation.

| File | Project | License | Copyright / credits |
|---|---|---|---|
| spleeter4_16k_fp16.onnx | Spleeter (https://github.com/deezer/spleeter), pretrained model "4stems-finetune" (4 stems, 16 kHz), release v1.4.0 | MIT | Copyright (c) Deezer SA · converted from the original TensorFlow checkpoint to ONNX by the Drop & Done developer (weights stored as float16; network structure unchanged) |
| ort-wasm-simd-threaded.wasm | ONNX Runtime Web 1.20.1 (https://github.com/microsoft/onnxruntime) | MIT | Copyright (c) Microsoft Corporation |

Spleeter's authors state that the "source code and pre-trained models are available on github and distributed under a MIT license" (Hennequin et al., "Spleeter: a fast and efficient music source separation tool with pre-trained models", JOSS 5(50), 2154, 2020). The models were trained on Deezer's internal datasets.

---

## Spleeter

MIT License

Copyright (c) Deezer SA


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

---

## ONNX Runtime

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
