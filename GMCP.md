# GMCP (Generic MUD Communication Protocol) Documentation

## Overview

DarkWizardry MUD supports GMCP (Generic MUD Communication Protocol) to provide real-time game data to compatible clients. GMCP allows clients to receive structured JSON data about character status, room information, and other game state changes without parsing text output.

## Enabling GMCP

To enable GMCP support, use the `gmcp` command in-game:
```
gmcp   # Enable or Disable GMCP (This is a toggle which is always on by default and doesn't save its setting on purpose)
config +gmcp # config command to enable or disable GMCP (use -gmcp to turn it off)
```

## GMCP Modules

### Character Data

#### `char.vitals`
Real-time character vital statistics that update automatically when values change.

**Format:**
```json
{
  "hp": 1381,
  "mana": 3001,
  "movement": 2130
}
```

**Fields:**
- `hp` - Current hit points
- `mana` - Current mana points  
- `movement` - Current movement points

#### `char.maxstats`
Maximum character statistics and TNL (to next level) information for all levelable classes.

**Format:**
```json
{
  "maxhp": 1381,
  "maxmana": 3001,
  "maxmove": 2130,
  "maxstr": 13,
  "maxint": 13,
  "maxwis": 13,
  "maxdex": 14,
  "maxcon": 13,
  "tnl": {
    "mag": 1000000000,
    "cle": 1000000000,
    "thi": 1000000000,
    "war": 450000000,
    "psi": 1000000000,
    "sor": 400000000,
    "dru": 400000000,
    "ass": 400000000,
    "pal": 400000000,
    "ill": 400000000,
    "ran": 400000000,
    "nec": 400000000,
    "mon": 62500000,
    "sam": 400000000,
    "nin": 400000000
  }
}
```

**Fields:**
- `maxhp` - Maximum hit points
- `maxmana` - Maximum mana points
- `maxmove` - Maximum movement points
- `maxstr` - Maximum strength
- `maxint` - Maximum intelligence
- `maxwis` - Maximum wisdom
- `maxdex` - Maximum dexterity
- `maxcon` - Maximum constitution
- `tnl` - Object containing experience cost to level for each class you can level in

**TNL Class Abbreviations:**
- `mag` - Mage
- `cle` - Cleric
- `thi` - Thief
- `war` - Warrior
- `psi` - Psionic
- `sor` - Sorcerer
- `dru` - Druid
- `ass` - Assassin
- `pal` - Paladin
- `ill` - Illusionist
- `ran` - Ranger
- `nec` - Necromancer
- `mon` - Monk
- `sam` - Samurai
- `nin` - Ninja

#### `char.base`
Base character attributes.

**Format:**
```json
{
  "strength": 13,
  "intelligence": 13,
  "wisdom": 13,
  "dexterity": 14,
  "constitution": 13
}
```

**Fields:**
- `strength` - Current strength
- `intelligence` - Current intelligence
- `wisdom` - Current wisdom
- `dexterity` - Current dexterity
- `constitution` - Current constitution

#### `char.status`
Character status information including level, experience, combat state, and player state.

**Format:**
```json
{
  "level": 210,
  "tnl": 29600453875,
  "align": 1867,
  "state": 3,
  "enemy": "an owl",
  "enemypct": 93
}
```

**Fields:**
- `level` - Character level
- `tnl` - Current total current experience (I know, the name is misleading, but it's always been like that and that's the standard)
- `align` - Character alignment
- `state` - Player state (see Player States below)
- `enemy` - Name of current enemy (empty string if not fighting)
- `enemypct` - Enemy health percentage (0-100)

**Player States:**
- `1` - At login screen, no player yet
- `2` - Player at MOTD or other login sequence
- `3` - Player fully active and able to receive MUD commands
- `4` - Player AFK
- `5` - Player in note (not implemented)
- `6` - Player in Building/Edit mode (OLC)
- `7` - Player at paged output prompt (not implemented)
- `8` - Player in combat
- `9` - Player sleeping
- `11` - Player resting or sitting
- `12` - Player running

### Room Data

#### `room.info`
Information about the current room, sent when entering a new room or upon request.

**Format:**
```json
{
  "num": 3001,
  "name": "The Temple of Krynn",
  "zone": "The Town of Krynn",
  "building": "no_mobs indoors safe no_summon temple regen",
  "terrain": "inside",
  "details": "This is the most beautiful Temple you've ever seen, gold and silver  everywhere.  A red carpet leads you north towards the Temple altar or south  towards the room of donations.  There is an archway to the west.  A golden  sign above it simly says, \"Incarnations\".  To your east is a small room with  a staircase leading down.  A marble stairway leads up to the streets of  Krynn.  There is a small shimmering plaque on the wall.    ",
  "exits": {
    "n": 3000,
    "e": 3132,
    "s": 3002,
    "w": 3131,
    "u": 3003
  }
}
```

**Fields:**
- `num` - Room vnum
- `name` - Room name
- `zone` - Area name
- `building` - Room flags (safe, no_mob, indoors, etc.)
- `terrain` - Room sector type
- `details` - Room description
- `exits` - Object containing available exits and their destination vnums

### Group Data

#### `group.info`
Information about your group members and enemies.

**Format:**
```json
{
  "members": [
    {
      "name": "Asmodeus",
      "info": {
        "hp": 1381,
        "mhp": 1381,
        "mn": 3001,
        "mmn": 3001,
        "mv": 2130,
        "mmv": 2130,
        "align": 1867,
        "tnl": 29600453875,
        "qt": 0,
        "qs": 0,
        "lvl": 210,
        "here": 1
      }
    }
  ],
  "enemies": [
    {
      "name": "an owl",
      "info": {
        "hp": 450,
        "mhp": 500,
        "here": 1
      }
    }
  ]
}
```

**Member Fields:**
- `name` - Character name
- `hp` - Current hit points
- `mhp` - Maximum hit points
- `mn` - Current mana
- `mmn` - Maximum mana
- `mv` - Current movement
- `mmv` - Maximum movement
- `align` - Alignment
- `tnl` - Total experience
- `qt` - Quest time remaining
- `qs` - Quest state (0=none, 1=active, 2=cooldown)
- `lvl` - Character level
- `here` - 1 if in same room, 0 if not

**Enemy Fields:**
- `name` - Enemy name
- `hp` - Current hit points
- `mhp` - Maximum hit points
- `here` - 1 if in same room, 0 if not

## GMCP Requests

Clients can request specific data by sending GMCP messages.

### Request Character Data
**MUSHclient:** `SendGMCP("request char")`  
**Mudlet:** `sendGMCP("request char")`

Returns all character data:
- `char.vitals`
- `char.maxstats`
- `char.base`
- `char.status`

### Request Room Data
**MUSHclient:** `SendGMCP("request room")`  
**Mudlet:** `sendGMCP("request room")`

Returns:
- `room.info`

## Automatic Updates

GMCP data is sent automatically when:

### Character Updates
- **Vitals** update when HP/mana/movement change
- **Maxstats** update when maximum values change
- **Status** updates when:
  - Level changes
  - Combat state changes
  - AFK status changes
  - Position changes (rest, sleep, stand, meditate)
  - Running state changes
  - OLC mode entered/exited

### Room Updates
- **Room.info** updates when moving to a new room

### Group Updates
- **Group.info** updates when:
  - Group composition changes
  - Group member stats change
  - Combat starts/ends
  - Members move between rooms

## Client Implementation Examples

### MUSHclient

#### Setup
```lua
-- Enable GMCP support
sendgmcp request char

-- Set debug level
-- gmcpdebug 0 - No debug messages
-- gmcpdebug 1 - Basic debug messages  
-- gmcpdebug 2 - Verbose debug messages
Execute("gmcpdebug 1")
```

#### Event Handlers
```lua
function OnGMCP(message, content)
    if message == "char.vitals" then
        -- Parse vitals data
        local vitals = json.decode(content)
        Note("HP: " .. vitals.hp .. "/" .. vitals.maxhp)
        
    elseif message == "char.status" then
        -- Parse status data
        local status = json.decode(content)
        if status.state == 8 then
            Note("In combat with " .. status.enemy)
        elseif status.state == 4 then
            Note("Player is AFK")
        end
        
    elseif message == "room.info" then
        -- Parse room data
        local room = json.decode(content)
        Note("Entered: " .. room.name .. " [" .. room.num .. "]")
        
        -- List exits
        local exits = {}
        for dir, vnum in pairs(room.exits) do
            table.insert(exits, dir)
        end
        Note("Exits: " .. table.concat(exits, ", "))
    end
end
```

### Mudlet

#### Setup
```lua
-- Enable GMCP
send("config +gmcp")
sendGMCP("request char")

-- Set debug level
send("gmcpdebug 1")

-- Register event handlers
registerGMCPModule("char.vitals", "handleVitals")
registerGMCPModule("char.status", "handleStatus")
registerGMCPModule("room.info", "handleRoom")
```

#### Event Handlers
```lua
function handleVitals()
    local vitals = gmcp.char.vitals
    echo("HP: " .. vitals.hp .. "/" .. vitals.maxhp)
end

function handleStatus()
    local status = gmcp.char.status
    if status.state == 8 then
        echo("In combat with " .. status.enemy)
    elseif status.state == 4 then
        echo("Player is AFK")
    end
end

function handleRoom()
    local room = gmcp.room.info
    echo("Entered: " .. room.name .. " [" .. room.num .. "]")
    
    -- Build exits list
    local exits = {}
    for dir, vnum in pairs(room.exits) do
        table.insert(exits, dir)
    end
    echo("Exits: " .. table.concat(exits, ", "))
end
```

## Debug Commands

### GMCP Debug Levels
Use these commands in-game to control debug output:

- `gmcpdebug 0` - No debug messages
- `gmcpdebug 1` - Basic debug messages
- `gmcpdebug 2` - Verbose debug messages

### Testing GMCP
```
config +gmcp                    # Enable GMCP
SendGMCP("request char")   # Request character data (MUSHclient)
SendGMCP("request room")   # Request room data (MUSHclient)
gmcpdebug 1               # Enable debug to see messages
```

## Scripting Automation

Players can use the state information to create intelligent automation:

### State-Based Automation
```lua
-- Don't send commands if player is not in active state
if gmcp.char.status.state ~= 3 then
    return -- Player is AFK, in combat, building, etc.
end

-- Safe to send automated commands
send("look")
```

### Combat Automation
```lua
-- React to combat state changes
if gmcp.char.status.state == 8 then
    -- Entered combat
    send("surge")
elseif gmcp.char.status.state == 3 then
    -- Left combat, back to active
    send("heal")
end
```

### Group Monitoring
```lua
-- Monitor group member health
for _, member in ipairs(gmcp.group.info.members) do
    local hp_percent = (member.info.hp / member.info.mhp) * 100
    if hp_percent < 25 then
        send("cast 'heal' " .. member.name)
    end
end
```

## Security Considerations

- GMCP provides read-only game state information
- No player actions can be performed through GMCP
- Player must still be authenticated and in-game to receive data
- GMCP can be disabled per-player basis

## Troubleshooting

### Common Issues

1. **Not receiving GMCP data**
   - Ensure GMCP is enabled: `config +gmcp`
   - Check client GMCP support is enabled
   - Verify debug output: `gmcpdebug 1`

2. **Room data not updating**
   - Try manual request: `sendgmcp request room`
   - Check if character is in valid room

3. **Missing group data**
   - Ensure you're in a group
   - Group data only sent when group changes

### Debug Output
Enable debug output to see GMCP messages:
```
gmcpdebug 0 # to turn off debug messages
gmcpdebug 1 # to see concise debug output
gmcpdebug 2 # for verbose output
```

This will show all GMCP packets being sent to your client.

## Version History
(This is just a guesstimate... I implemented it mostly all at once, but recently added a couple of things)
- **v1.0** - Initial GMCP implementation with basic char/room data
- **v1.10** - Added group information and enemy tracking
- **v1.25** - Added comprehensive player state detection
- **v1.26** - Added TNL information for all classes
- **v1.27** - Fixed request room functionality and improved error handling