**FUNCTION CLUSTER**

|                |**WIRE BENDING MACHINE**|          |
|----------------|--------------------|----------|
|PLACING THE WIRE|PROCESSING|INDICATIONS|
|1.WIRE HANDLING|1.WIRE STRAIGHTNING|1.ON & OFF|
|2. IWRE ALIGHNMENT|2.WIRE BENDING|2.PROCESSING|
|3.WIRE GRIPPING|3.WIRE CUTTING|3.COMPLETION|
|                |             |4. REFILL|

**SUBSYSTEM LIST**
|**SL. NO.**|**SUBSYSTEM**|
|-------|---------|
|1|PLACING THE WIRE|
|2|PROCESSING|
|3|INDICATION|

**INTERACTION DETAILS**
|**SUBSYSTEM 1**|SUBSYSTEM 2|SUBSYSTEM 3|
|---------------|-----------|-----------|
|SPATIAL|                   |           |
|DATA|YES|YES|
MATERIAL|YES|-|

|SUBSYSTEM 2|SUBSYSTEM 1|SUBSYSTEM 3|
|-----------|-----------|-----------|
|SPATIAL|               |           |
|DATA|YES|YES|
|MATERIAL|-|YES|

|SUBSYSTEM 3|SUBSYSTEM 1|SUSBSYSTEM 2|
|-----------|-----------|------------|
|SPATIAL|               |            |
|DATA|YES|YES|
|MATERIAL|-|-|