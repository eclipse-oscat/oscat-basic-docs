<!--
  Copyright (c) 2026 Hans Mühlbauer, Franz Höpfinger and others.

  This program and the accompanying materials are made available under the
  terms of the Eclipse Public License 2.0 which is available at
  https://www.eclipse.org/legal/epl-2.0

  SPDX-License-Identifier: EPL-2.0
-->

## Type	Funktion : WORD

| | |
| :--- | :--- |
| **Input	IN** | WORD (Eingangsdaten) |
| **Output** | WORD (Ergebnis) |
| | SWAP_BYTE tauscht das High und Low Byte in einem WORD. |

![swap_byte](swap_byte.gif)

**Beispiel:**

```iecst
SWAP_BYTE(16#33df) = 16#df33.
```
