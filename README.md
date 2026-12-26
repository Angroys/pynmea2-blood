# pynmea2-blood: a port of the Python library pynmea2 in Blood

pynmea2-blood is an independent port of part of the Python library [pynmea2](https://github.com/Knio/pynmea2) 1.19.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: reading GPS receivers (NMEA 0183). Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/science.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`parse` with checksums for GGA, RMC, GLL, GSA, GSV, VTG, ZDA, HDT, HDG, DBT, DPT and MWV, their fields, `latitude`, `longitude`, `is_valid`, `datetime` of RMC and `render`, and query sentences

**Limits:** The other 46 sentence types and those of manufacturers are refused. No stream reader and no file reader, no `repr` with all fields, and no `datetime` for ZDA. Blood reads the sentence and the position. The other fields are read in Python, as in the original.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/pynmea2-blood.git
cd pynmea2-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("pynmea2")
```

## Tests

5 tests in Blood, and 563 cases with the same result as the original. The port refused 3 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Positions from 300 lines | 3.67 | 1.62 | 2.3 times faster |
| Parse 300 mixed lines | 1.52 | 0.891 | 1.7 times faster |
| Write one sentence | 0.00348 | 0.00145 | 2.4 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can pynmea2-blood replace the Python library pynmea2?

Only for the part it covers: `parse` with checksums for GGA, RMC, GLL, GSA, GSV, VTG, ZDA, HDT, HDG, DBT, DPT and MWV, their fields, `latitude`, `longitude`, `is_valid`, `datetime` of RMC and `render`, and query sentences. The other 46 sentence types and those of manufacturers are refused. No stream reader and no file reader, no `repr` with all fields, and no `datetime` for ZDA. Blood reads the sentence and the position. The other fields are read in Python, as in the original. For input it does not cover it stops with an error. You build it yourself, and importing pynmea2 still loads the original.

### Is pynmea2-blood faster than pynmea2?

In the main task (Positions from 300 lines) this project measured 3.67 ms for the original and 1.62 ms for the Blood version, which is 2.3 times faster. No measured task was slower.

### Does pynmea2-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
