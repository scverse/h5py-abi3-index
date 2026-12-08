# h5py abi3 index

Unofficial stopgap until h5py 3.17 ships `cp315` wheels on PyPI.

A push to `main` builds h5py 3.16.0 with [h5py#2589](https://github.com/h5py/h5py/pull/2589) applied
as `cp312-abi3` wheels for Linux x86_64, macOS arm64 and Windows x86_64 (works on Python ≥3.12, not free-threaded),
and publishes it as a [PEP 503](https://peps.python.org/pep-0503/) index on GitHub Pages:

```sh
uv pip install --index=https://scverse.org/h5py-abi3-index/simple/ h5py
```

Setup: Settings → Pages → Source: “GitHub Actions”.
