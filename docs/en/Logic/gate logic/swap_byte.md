<!--
  Copyright (c) 2026 Hans Mühlbauer, Franz Höpfinger and others.

  This program and the accompanying materials are made available under the
  terms of the Eclipse Public License 2.0 which is available at
  https://www.eclipse.org/legal/epl-2.0

  SPDX-License-Identifier: EPL-2.0
-->

## Type	Function: WORD

| | |
| :--- | :--- |
| **Input	IN** | WORD (input data) |
| **Output** | WORD (result) |
| | SWAP_BYTE exchanges the  High  and  Low  Bytes in a WORD. |

![swap_byte](swap_byte.gif)

**Example:**

```iecst
SWAP_BYTE(16#33df) = 16#df33.
```
