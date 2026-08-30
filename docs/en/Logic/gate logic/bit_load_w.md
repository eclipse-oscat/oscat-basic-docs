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
| **Input	IN** | WORD (input) |
| **VAL** | BOOL (value of bits to be loaded) |
| **POS** | INT (position of the bits to be loaded) |
| **Output** | WORD (output) |
| | BIT_LOAD_W copies the bit at input VAL to the bit in position N in WORD IN. The least significant bit B0 is described by the position 0. |

![bit_load_w](bit_load_w.gif)
