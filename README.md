XAUUSD tick prices (bid/ask), MT5 tick export (RoboForex), zips split into parts.

1. Nov 3 2025 - Dec 11 2026 (142,179,212 ticks):
   cat XAUUSD_202511030100_202612112354.zip.part-* > XAUUSD_202511030100_202612112354.zip

2. Sep 1 - Dec 11 2026:
   cat XAUUSD_202609011800_202612112354.zip.part-* > XAUUSD_202609011800_202612112354.zip

Verify with: shasum -a 256 -c SHA256SUMS
