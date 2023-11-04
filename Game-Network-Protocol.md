The game is the stage where multiple users are playing, on a same game server. The protocol uses UDP. The protocol is designed in a way where packets can be lost while the game remains playable.

## Packet types

- State update
- Acknowledgment (ACK)

## Definitions

- Player Hash: A player hash is an unique random identifier given to a player. It is unique among all players on a server, and is used to securely identify the player. It is assigned to the player in the [Lobby Protocol](https://github.com/legolas-tek/r-type/wiki/Lobby-Network-Protocol)
- Packet Identifier: An identfier for a packet type: 0x01 for a state update, 0x02 for an ACK
- Tick Number: A number, which increases at each tick. It may increase by more than one between each packet, but it will always increase.
- Component Identifier: A number, which specifies which component is being updated. Each component will be assigned a number by the game, starting at 0 and incremented by one for each component registered in the `IGame::registerAllComponents` function.

## Packets

Each packet refers to a single UDP packet.

Each packet starts with a Packet Identifier: 0x01 for a state update, 0x02 for an ACK.

### State update

| Player Hash (64 bits) | Packet Identifier: 0x01 | Current Tick Number (4-byte little endian unsigned integer) | Previous Tick Number (4-byte little endian unsigned integer) | Component data... |
| - | - | - | - | - |

Each state update is based on a previous state, and describes all differences from the last state. For the first state update, the "Previous Tick Number" will be zero, and all components will be sent.

The **component data** is a concatenation of component states, in the following format:

| Entity Number (4-byte little endian unsigned integer) | Component Identifier (1-byte unsigned integer) | Update Type (1 byte) | Component value |
| - | - | - | - |

The **update type** is :
- 0x00 if the component was removed, in which case there is no component value
- 0x01 if the component was created or updated

The component value depends on the type of component. Each component is a structure, and the component value is the serialization of that structure.

Example For a Position Component:

| Entity Number: 0x00000001 | Component Identifier: 0x01 | X (Float): 0.0 | Y (Float): 120.0 |
| - | - | - | - |

Note that the exact identifier of the component depends on the game. The game will register all the components it needs, including custom components, and they will each get their own ID.

### ACK

| Player Hash (64 bits) | Packet Identifier: 0x02 | Tick Number (4-byte little endian unsigned integer) |
| - | - | - |

The tick number is the tick number of the state update that was successfully received.