# Vendored copy of `tradingview-screener` 3.2.1

The upstream package was removed from PyPI and its GitHub repository
(`shner-elmo/TradingView-Screener`) returns 404. This was noticed on
2026-12-02, when `pip install -r requirements.txt` started failing in the daily
robot.

This directory is a verbatim copy of the 3.2.1 wheel's package files and its
`LICENSE` (MIT). Every file was checked against the SHA-256 hashes in the
installed distribution's `RECORD` before copying. Nothing has been modified.

The code only calls `https://scanner.tradingview.com/{market}/scan` through
`requests`. In this project it is used for the dynamic stock universe, the
sector map and the analyst price-target consensus.

Do not edit these files. If a fix is ever needed, record it here.
