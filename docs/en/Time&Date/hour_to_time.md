<!--
  Copyright (c) 2026 Hans Mühlbauer, Franz Höpfinger and others.

  This program and the accompanying materials are made available under the
  terms of the Eclipse Public License 2.0 which is available at
  https://www.eclipse.org/legal/epl-2.0

  SPDX-License-Identifier: EPL-2.0
-->

## Type	Function: TIME

| | |
| :--- | :--- |
| **Input	IN** | REAL (number of hours with decimals) |
| **Output** | TIME (TIME) |
| | The function HOUR_TO_TIME calculates a time value (TIME) from the input value in hours as REAL. |

![hour_to_time](hour_to_time.gif)

**Example:**

```iecst
HOUR_TO_TIME(1.1) = T#1h6m
```
