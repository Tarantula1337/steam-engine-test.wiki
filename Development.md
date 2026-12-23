Every push runs the workflow *Validate*: hassfest, the HACS validation (the checks of the Marketplace catalog; once the repository is public), the tests in `tests/`, the tests of the dashboard card (`tests/js`, Node without npm packages: `node --test tests/js/*.test.mjs`), and checks of the PC side (every `.ps1`/`.psd1` parses, `windows/` is ASCII only, the `.cmd` files have CRLF line endings). To run the Python tests yourself (Python 3.14):

```
pip install -r requirements_test.txt
pytest
```

`requirements_test.txt` pins the Home Assistant version the tests run against; CI also runs them against the oldest supported one (`requirements_test_min.txt`, the version in `hacs.json`).

[[Home]]
