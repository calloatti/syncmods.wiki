```
===============================================================================
               TIMBERBORN AUTOMATION SYSTEM: ARCHITECTURE & GLOSSARY
===============================================================================

OVERVIEW
-------------------------------------------------------------------------------
Timberborn's automation system is structured as a directed graph. 
Instead of polling the world every frame, the game uses an event-driven 
architecture where signals are passed along "Connections" between "Nodes". 
To optimize performance, the game groups connected nodes into isolated networks 
called "Partitions". When a signal changes, the game only evaluates 
the specific Partition affected, rather than the entire settlement.

CORE TERMS & DEFINITIONS
-------------------------------------------------------------------------------

1. Automator (Class: `Automator`)
   The fundamental "Node" of the automation graph. Every single building 
   that interacts with the automation system (whether it sends signals, 
   receives them, or both) has an `Automator` component attached to it.

2. AutomatorConnection (Class: `AutomatorConnection`)
   The "Edge" or "Link" between two buildings. It represents a directed 
   signal path, holding a direct reference to a source (`Transmitter`) and a 
   destination (`Receiver`).

3. Partition / AutomatorPartition (Class: `AutomatorPartition`)
   The "Network" or "Circuit". A completely isolated group of connected 
   Automator buildings. If a sensor is connected to a relay, and that 
   relay is connected to a floodgate, all three exist in the same Partition. 
   The game manages updates at the Partition level for performance.

4. Transmitter (Interface: `ITransmitter` / `ICombinationalTransmitter` / etc.)
   The "Emitter" or "Source". Buildings that generate or forward signals 
   implement this interface. Examples include Water Sensors, Timers, 
   Weather Stations, Relays, and Memory blocks.

5. Terminal / Automatable (Interface: `ITerminal` / Class: `Automatable`)
   The "Receiver" or "Destination". Buildings that listen for signals to 
   perform physical actions in the world implement `ITerminal` and usually 
   utilize the `Automatable` component. Examples include Floodgates, 
   Detonators, and Pausable buildings. 

6. AutomatorRegistry (Class: `AutomatorRegistry`)
   The global singleton manager. It keeps a master list of all active 
   `Automator` components and all `Transmitters` currently built in the 
   settlement. This is what your mod queries to find all existing 
   automation connections on the map.

===============================================================================
```