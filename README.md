# Playwright Python 1.48.0 arm64 wheel metadata check

This read-only example uses Python 3.12 and the standard library. Keep the wheel outside version control.

1. Use the existing [PyPI 1.48.0 file](https://pypi.org/project/playwright/1.48.0/#files) named `playwright-1.48.0-py3-none-manylinux_2_17_aarch64.manylinux2014_aarch64.whl` (37,919,223 bytes).
2. Run the following snippet with Python 3.12 from the directory containing that file. It checks the SHA-256 before reading the ZIP metadata and the first 20 bytes of the bundled Node executable. It does not install, import or run Playwright or extract any files.

```python
from email.parser import BytesHeaderParser
from hashlib import sha256
from io import BytesIO
from pathlib import Path
from zipfile import ZipFile

path = Path("playwright-1.48.0-py3-none-manylinux_2_17_aarch64.manylinux2014_aarch64.whl")
data = path.read_bytes()
if len(data) != 37919223 or sha256(data).hexdigest() != (
    "8ff8303409ebed76bed4c3d655340320b768817d900ba208b394fdd7d7939a5c"
):
    raise SystemExit("Different artifact")

_, py, abi, platforms = path.stem.rsplit("-", 3)
expected = sorted(f"{py}-{abi}-{p}" for p in platforms.split("."))
with ZipFile(BytesIO(data)) as wheel:
    raw = wheel.read("playwright-1.48.0.dist-info/WHEEL")
    with wheel.open("playwright/driver/node") as node:
        header = node.read(20)
actual = sorted(BytesHeaderParser().parsebytes(raw).get_all("Tag", []))
print("Filename:", expected)
print("WHEEL:", actual)
print("Equal:", expected == actual)
print("ELF64 little-endian:", header[:6] == b"\x7fELF\x02\x01")
print("e_machine:", int.from_bytes(header[18:20], "little"))
```

## Comparison

The [expanded compatibility tags](https://packaging.python.org/en/latest/specifications/binary-distribution-format/#the-dist-info-directory) for this [compressed platform field](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/) should appear as separate entries in the final WHEEL file.

```text
Tag: py3-none-manylinux_2_17_aarch64
Tag: py3-none-manylinux2014_aarch64
```

The filename expands to two tags, but `playwright-1.48.0.dist-info/WHEEL` declares just `Tag: py3-none-any`. The other headers are `Wheel-Version: 1.0`, `Generator: bdist_wheel (0.42.0)` and `Root-Is-Purelib: true`. The bundled `playwright/driver/node` has an ELF64 little-endian AArch64 header (`e_machine = 183`).

For this file, the comparison should print `Equal: False`. The ELF header identifies the bundled executable's architecture. It does not verify shared-library compatibility or execution.
