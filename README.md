# log-took-sum-entry

[![make.fun · u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)

A tiny extractor summing every took=<1-30 digits>ms value in the input log, exact at any size.

Re-verified 2026-12-22: 31-digit values, other units, spaces and signs are not counted; leading zeros are fine.
Re-verified again 2026-12-22: a 30-digit value sums exactly, took=0ms and repeated values on one line count, decimals do not. Code unchanged at 155 bytes so the size does not grow.
