---
nemoboard: 1
---

# Value stream map

How work flows from the supplier to the customer. Each step shows how long it's worked on (above), where it happens and who does it (below). The triangles are work waiting between steps, and the timeline along the bottom adds both up: the lead time, and how much of it is spent working. Red clouds mark problems to fix.

## Cards

### Supplier {#supplier}
@ shape=factory at=-300,40 size=180x120 color=slate

### Production control {#control}
@ shape=process at=760,-200 size=190x84 color=slate

### Customer {#customer}
@ shape=factory at=1790,40 size=180x120 color=green

### Receive order {#receive}
@ shape=process at=0,0 size=190x186 step time="10 min" where="Order inbox" who=Sales

### I {#wait-plan}
@ shape=inventory at=230,10 size=110x100 time="2 d"

### {#push-plan}
@ shape=push at=230,124 size=110x44

### Plan production {#plan}
@ shape=process at=380,0 size=190x186 step time="1 h" where=ERP who=Planner

### I {#wait-make}
@ shape=inventory at=610,10 size=110x100 time="3 d"

### {#push-make}
@ shape=push at=610,124 size=110x44

### Make {#make}
@ shape=process at=760,0 size=190x186 color=blue step time="4 h" where="Line 2" who=Operators

### I {#wait-inspect}
@ shape=inventory at=990,10 size=110x100 time="1 d"

### {#push-inspect}
@ shape=push at=990,124 size=110x44

### Inspect {#inspect}
@ shape=process at=1140,0 size=190x186 step time="30 min" where="QC bench" who="Quality team"

### I {#wait-ship}
@ shape=inventory at=1370,10 size=110x100 time="4 d"

### {#push-ship}
@ shape=push at=1370,124 size=110x44

### Ship {#ship}
@ shape=process at=1520,0 size=190x186 step time="1 h" where=Warehouse who=Logistics

### Timeline {#timeline}
@ shape=timeline at=0,260 size=1920x120

### Orders wait in a queue {#queue}
@ shape=burst at=580,-160 size=170x110 color=red

### Rework loop {#rework}
@ shape=burst at=1150,-160 size=170x110 color=red

### Using this template {#how}
@ shape=note at=-300,440 size=380x250

#### Make it yours

- Write each step's real time, place and people in its Time, Where and Who parts.
- Give each triangle the time work waits there, in the inspector (*Waiting*).
- The timeline fills itself in from the steps and triangles above it: keep it under them.
- Put a red cloud beside each step where work waits or goes wrong.

## Connections

- supplier -> receive : materials
- ship -> customer : delivery
- customer --> control : orders
- control --> supplier : forecast
- control --> plan : schedule
- queue --> wait-make
- rework --> inspect
