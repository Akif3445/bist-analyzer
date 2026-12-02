# Vendored wheel: `tradingview-screener` 3.2.1

The upstream package was removed from PyPI, and its GitHub repository
(`shner-elmo/TradingView-Screener`) returns 404. This was noticed on
2026-12-02, when both the daily robot's and Streamlit Cloud's
`pip install -r requirements.txt` failed.

It has to stay **installable**, not merely importable: `borsapy==0.10.2`
declares `tradingview-screener>=3.0.0` as a dependency. A plain source copy in
the repo did not fix the install; the resolver still looked for the package.

`tradingview_screener-3.2.1-py3-none-any.whl` was rebuilt from the local
3.2.1 installation:
- every package file, `METADATA`, `WHEEL` and the MIT `LICENSE` were checked
  against the SHA-256 hashes in the installed `RECORD`;
- files that installation adds (`INSTALLER`, `__pycache__`) were left out;
- a new `RECORD` was written;
- zip timestamps are fixed, so the same input always gives the same bytes.

`requirements.txt` installs it from this repo's raw URL, pinned by its
sha256. If the file changes, the install refuses it.

The code only calls `https://scanner.tradingview.com/{market}/scan` through
`requests`. In this project it is used for the dynamic stock universe, the
sector map and the analyst price-target consensus.

Do not edit the wheel. If it is ever rebuilt, update the sha256 in
`requirements.txt` in the same commit.
