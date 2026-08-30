<!--
  Copyright (c) 2026 Hans Mühlbauer, Franz Höpfinger and others.

  This program and the accompanying materials are made available under the
  terms of the Eclipse Public License 2.0 which is available at
  https://www.eclipse.org/legal/epl-2.0

  SPDX-License-Identifier: EPL-2.0
-->

## Type	Function: STRING

| | |
| :--- | :--- |
| **Input	STR** | STRING (String input) |
| **Output** | STRING (input string read backwards) |
| | MIRROR reads the string STR  reverse and passes the characters in reverse order. |

![mirror](mirror.gif)

**Example:**

```iecst
MIRROR ('This is a test') = 'tset a si siht'
```
