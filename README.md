# Python-SoXR

[![GitHub](https://img.shields.io/badge/GitHub-python--soxr-181717?logo=github)](https://github.com/dofuuz/python-soxr) [![PyPI](https://img.shields.io/pypi/v/soxr.svg?logo=pypi)](https://pypi.org/project/soxr/) [![conda-forge](https://img.shields.io/conda/vn/conda-forge/soxr-python?logo=conda-forge)](https://anaconda.org/conda-forge/soxr-python) [![Packaging status](https://repology.org/badge/tiny-repos/python:soxr.svg)](https://repology.org/project/python:soxr/versions) [![Read the Docs](https://img.shields.io/readthedocs/python-soxr?logo=read-the-docs)](https://python-soxr.readthedocs.io)

High quality, one-dimensional sample-rate conversion library for Python.

- Homepage: https://github.com/dofuuz/python-soxr
- Documentation: https://python-soxr.readthedocs.io
- Release Notes: https://github.com/dofuuz/python-soxr/releases
- PyPI: https://pypi.org/project/soxr/

Keywords: Resampler, Audio resampling, Samplerate conversion, DSP(Digital Signal Processing)

Python-SoXR is a Python wrapper of [libsoxr](https://sourceforge.net/projects/soxr/).


## Installation

```sh
pip install soxr
```

If installation fails, upgrade pip with `python -m pip install --upgrade pip` and try again.


### in Conda environment

```sh
conda install -c conda-forge soxr-python
```

Note: Conda packge name is `soxr-python`, not python-soxr.


## Basic usage

```python
import soxr

y = soxr.resample(
    x,          # input array – mono(1D) or multi-channel(2D of [frame, channel])
    48000,      # input samplerate
    16000       # target samplerate
)
```
If input is not `numpy.ndarray`, it will be converted to `numpy.ndarray(dtype='float32')`.  
dtype should be one of float32, float64, int16, int32.

Output is `numpy.ndarray` with same dimension and data type of input.


## Streaming usage

Use one `ResampleStream` per signal. This example feeds a one-second tone in
blocks and flushes the remaining samples when the input ends.

```python
import numpy as np
import soxr

in_rate, out_rate = 44100, 16000
t = np.arange(in_rate) / in_rate
x = np.sin(2 * np.pi * 440 * t).astype(np.float32)
rs = soxr.ResampleStream(in_rate, out_rate, num_channels=1, dtype=x.dtype)

chunks = []
for start in range(0, len(x), 1024):
    chunks.append(rs.resample_chunk(x[start:start + 1024]))

# An empty slice keeps the input dtype and channel layout.
chunks.append(rs.resample_chunk(x[:0], last=True))
y = np.concatenate(chunks)
assert len(y) == 16000
```

A call may return fewer frames than expected, even zero, while the filter
buffers input. For live audio, process each output as it arrives instead of
collecting the chunks. Use `last=True` only once, at the end of the stream.
If you know which input block is the last, pass `last=True` on that block
instead of sending an empty one.

📝 [More code examples](https://dofuuz.github.io/dsp/2024/05/26/sample-rate-conversion-in-python.html)


## Benchmark

Sweep, impulse, speed compairsion with other resamplers for Python.

https://colab.research.google.com/drive/1_xYUs00VWYOAXShB85W1MFWaUjGHfO4K?usp=sharing


### Speed comparison summary

Downsampling 10 sec of 48000 Hz to 44100 Hz.  
Ran on Google Colab.

Library                  | Time on CPU (ms)
------------------------ | ----------------
soxr (HQ)                | 10.8
torchaudio               | 13.8
soxr (VHQ)               | 14.5
scipy.signal.resample    | 21.3
lilfilter                | 24.7
julius                   | 31
resampy (kaiser_fast)    | 108
samplerate (sinc_medium) | 223
resampy (kaiser_best)    | 310
samplerate (sinc_best)   | 794


## Technical detail

For technical details behind resampler, see libsoxr docs.
- https://sourceforge.net/p/soxr/wiki/Home/
- http://sox.sourceforge.net/SoX/Resampling ([archive](https://web.archive.org/web/20230626144127/https://sox.sourceforge.net/SoX/Resampling))
- https://sourceforge.net/p/soxr/code/ci/master/tree/README
- https://sourceforge.net/p/soxr/code/ci/master/tree/src/soxr.h

The Python-SoXR package comes with a [patched version](https://github.com/dofuuz/soxr) of libsoxr. [See patch notes here](https://dofuuz.github.io/dsp/2026/05/22/libsoxr-patch-notes.html).  
The patch does not apply to dynamic-linked builds (e.g. conda-forge builds).  
To check the version of libsoxr, use `soxr.__libsoxr_version__`.


## Credit and License

Python-SoXR is LGPL-2.1-or-later licensed, following libsoxr's license.

### OSS libraries used

#### libsoxr (LGPL-2.1-or-later)
The SoX Resampler library  
https://sourceforge.net/projects/soxr/

Python-SoXR is a Python wrapper of libsoxr.

#### PFFFT ([BSD-like](cmake/LICENSE-PFFFT.txt))
PFFFT: a pretty fast FFT.  
https://bitbucket.org/jpommier/pffft/  

libsoxr dependency.

#### nanobind (BSD-3-Clause)
nanobind: tiny and efficient C++/Python bindings  
https://github.com/wjakob/nanobind
