<!--
  Copyright (c) 2026 Hans Mühlbauer, Franz Höpfinger and others.

  This program and the accompanying materials are made available under the
  terms of the Eclipse Public License 2.0 which is available at
  https://www.eclipse.org/legal/epl-2.0

  SPDX-License-Identifier: EPL-2.0
-->

## REVERSE

| | |
| :--- | :--- |
| **Type	Function** | BYTE |
| **Input	IN** | BYTE (BYTE input) |
| **Output** | BYTE (Byte Output) |
| | REVERSE reverses the order of the bits in a byte. Bit7 of IN becomes bit 0, bit 6 to bit 1, etc. |

![reverse](reverse.gif)

**Example:**

```iecst
REVERSE(10011110) = 01111001
```
