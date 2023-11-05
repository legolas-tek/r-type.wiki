The lobby is the stage where people can join the game, before it starts. The lobby uses TCP. The protocol informs the players of when other players joins.

### Format

The packet contains a packet identifier first, followed by the packet information, if applicable. The packet identifier is sent in binary, using a 8-bits unsigned integer.

In the following protocol, a "packet" will not be a single TCP packet. They may be grouped in a single TCP packet, or split.

### Packets

#### Join Request (Client -> Server)
**Packet Identifier**: 0x01  
**Associated Data**: Player Name

A new client wants to join the game. The associated data is the player name, as a Pascal String with an 8-bits length.

#### Joined Successfully (Server -> Client)
**Packet Identifier**: 0x01  
**Associated Data**: Player Number, Player Hash

The join request was accepted. The associated data is an 8-bit integer with your player number, followed by a secret 64-bit player hash uniquely identifying you.

The Player Hash must be kept and used for the Game Protocol. The Player Number may be used by the game.

Packets with identifier 0x02 will be sent to the client for each player already connected, including yourself.

#### New player (Server -> Client)
**Packet Identifier**: 0x02  
**Associated Data**: Player Number, Player Name

A player has been added to the list of players.  
The associated data is a player number as an 8-bit integer, followed by the player name a Pascal String with an 8-bits length.

#### Spectate Request (Client -> Server)
**Packet Identifier**: 0x03  
**Associated Data**: None

A new client wants to spectate the game. The client will just receive all events in the game without being able to interact.

#### Joined as Spectator Successfully (Server -> Client)
**Packet Identifier**: 0x03  
**Associated Data**: Player Hash

The spectate request was accepted. The associated data is a secret 64-bit player hash uniquely identifying you.

The Player Hash must be kept and used for the Game Protocol. There is no Player Number as the client is not a player.

Packets with identifier 0x02 will be sent to the client for each player connected.

#### Start Request (Client -> Server)
**Packet Identifier**: 0x08  
**Associated Data**: None

A player wants to start the game.

#### Game starts (Server -> Client)
**Packet Identifier**: 0x08  
**Associated Data**: None

The game is starting now. Communications will switch to the Game protocol.

#### Error (Server -> Client)
**Packet Identifier**: 0xFE  
**Associated Data**: Error message

The last request was refused. Usually because the maximum amount of players has been reached for a join.

The associated data is a user-facing error message in English, as a Pascal String with an 8-bits length.

### Example Communication

-> 0x01 0x03 'U' 'w' 'U' # User 'UwU' wants to Join 
<- 0x01 0x02 0x34 0x48 0x94 0x2f 0x5e 0x02 0xea 0x69 # Join OK, player ID is 2  
<- 0x02 0x01 0x05 'Pizza' # First player is Pizza  
<- 0x02 0x02 0x03 'UwU' # Second player is UwU  
... later  
<- 0x02 0x03 0x02 'No' # Third player is No  
-> 0x08 # Start  
<- 0x08 # Start OK
