# astral-blood: a port of the Python library astral in Blood

astral-blood is an independent port of part of the Python library [astral](https://github.com/sffjunkie/astral) 3.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: sunrise, sunset, twilight and the position of the sun. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/dates.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Observer` and, from `astral.sun`, `sun`, `dawn`, `sunrise`, `noon`, `midnight`, `sunset`, `dusk`, `daylight`, `night`, `twilight`, `golden_hour`, `blue_hour`, `time_at_elevation`, `zenith`, `azimuth` and `elevation`

**Limits:** No moon, no city list, no `LocationInfo` and no `rahukaalam`. An `Observer` cannot be changed. Times are equal within 10 microseconds and angles within a relative 1e-10.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/astral-blood.git
cd astral-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("astral")
```

## Tests

3 tests in Blood, and 4183 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Sun times of 60 days | 3.68 | 1.43 | 2.6 times faster |
| Elevation at 144 times | 0.87 | 0.513 | 1.7 times faster |
| One sunrise | 0.0122 | 0.00505 | 2.4 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can astral-blood replace the Python library astral?

Only for the part it covers: `Observer` and, from `astral.sun`, `sun`, `dawn`, `sunrise`, `noon`, `midnight`, `sunset`, `dusk`, `daylight`, `night`, `twilight`, `golden_hour`, `blue_hour`, `time_at_elevation`, `zenith`, `azimuth` and `elevation`. No moon, no city list, no `LocationInfo` and no `rahukaalam`. An `Observer` cannot be changed. Times are equal within 10 microseconds and angles within a relative 1e-10. For input it does not cover it stops with an error. You build it yourself, and importing astral still loads the original.

### Is astral-blood faster than astral?

In the main task (Sun times of 60 days) this project measured 3.68 ms for the original and 1.43 ms for the Blood version, which is 2.6 times faster. No measured task was slower.

### Does astral-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under Apache-2.0, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
