The MiR can go in a status different everytime something happens or a mission is running.

```mermaid
---
title: MiR Status Diagram
---
stateDiagram-v2
	Standby --> Manual
	Standby --> Mapping
	Standby --> Executing
	Manual --> Standby
	Manual --> Executing
	Mapping --> Standby
	Mapping --> Error
	Error --> Standby
	Executing --> Error
	Executing --> Standby
	Executing --> Waiting
	Waiting --> Executing
	Waiting --> Error
```

*From Error to Standby requires a user interaction.*
