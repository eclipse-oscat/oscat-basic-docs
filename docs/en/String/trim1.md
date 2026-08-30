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
| **Output** | STRING (STR without double spaces) |
| | The function TRIM1 replaces multiple spaces with one space. Spaces at the beginning and the end of STR will be deleted completely. |

![trim1](trim1.gif)

**Example:**

```iecst
TRIM1(' find  BX12 ') = 'find BX12'
```
