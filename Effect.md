![Effects Banner](https://imgur.com/IcqkCnL.png)

***

# Types

**A**
* [Activator](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#activator)
* [Animatronic](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#animatronic)
* [Animatronic Group](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#animatronic-group)

**C**
* [Console Command](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#console-command)

**F**
* [Falling Block](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#falling-block)
* [Fill Block](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#fill-block)
* [Firework](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#firework)
* [Fountain](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#fountain)
* [Fountain Line](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#fountain-line)
* [Fountain Path](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#fountain-path)

**I**
* [Item Fountain](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#item-fountain)
* [Item Fountain Line](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#item-fountain-line)
* [Item Fountain Path](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#item-fountain-path)

**P**
* [Particle](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#particle)
* [Particle Emitter](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#particle-emitter)
* [Particle Line](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#particle-line)
* [Particle Path](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#particle-path)

**R**
* [Replace Fill](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#replace-fill)

**S**
* [Setblock](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#set-block)


***


# Parameters

**A**
* [Amount](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#amount)

**B**
* [Block](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#block--material)
* [Block Data](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#blockdata)

**C**
* [Command](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#command)
* [Color](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#color)
* [Colors](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#colors)
* [Custom Model Data](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#custommodeldata)

**D**
* [Delay](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#delay)
* [Duration](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#length--duration)
* [dX](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#dx-dy-and-dz)
* [dY](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#dx-dy-and-dz)
* [dZ](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#dx-dy-and-dz)

**F**
* [Fade Colors](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#fadecolors)
* [Firework Shape](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#fireworkshape)
* [Flicker](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#flicker)
* [Force](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#force)
* [From Location](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#fromlocation)

**L**
* [Length](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#length--duration)
* [Lifetime](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#lifetime)
* [Location](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#location)

**M**
* [Material](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#block--material)

**N**
* [Name](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#name)

**P**
* [Particle](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#particle-1)
* [Power](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#power)

**R**
* [Randomizer](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#randomizer)
* [Real](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#real)
* [Replacing](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#replacing)

**S**
* [Shot At Angle](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#shotatangle)
* [Smooth](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#smooth)
* [Speed](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#speed)
* [Start Up](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#startup)

**T**
* [To Location](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#tolocation)
* [Trail](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#trail)

**V**
* [Velocity](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#velocity)


***


# Types

### Activator
_Spawns a redstone torch for the given amount of time on a specific location._
[Youtube Tutorial](https://www.youtube.com/watch?v=rXolEe18ZQc)
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: ACTIVATOR
  Location: world, 0, 0, 0
  Duration: 5
  Delay: 0
```

</details>


### Animatronic
_Plays the given animatronic (requires [Animatronics](https://www.spigotmc.org/resources/animatronics-animate-armorstands-1-8-1-19-3.36518/))_
[Youtube Tutorial](https://www.youtube.com/watch?v=qpusc-_lUCU)
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: ANIMATRONIC
  Name: anima
  Delay: 0
```

</details>


### Animatronic Group
_Basically the same as animatronic, but this plays a group_
[Youtube Tutorial](https://www.youtube.com/watch?v=qBWIfcsz8Yw)
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: ANIMATRONIC_GROUP
  Name: anima
  Delay: 0
```

</details>


### Falling Block
_Spawns a falling block which you can change the velocity of._
[Youtube Tutorial](https://youtu.be/nDk6b2ZV6wE)
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: FALLING_BLOCK
  Location: world, 0, 0, 0
  Velocity: 0, 0, 0
  Block: STONE
  BlockData: []
  Delay: 0
```

</details>


### Fountain
_Spawns multiple falling blocks which you can change and randomize the velocity of._
_Extra note for the velocity: 1 doesn't mean 1 block, so don't use high values before you shoot blocks into space._
[Youtube Tutorial](https://youtu.be/0s7TxjkW2nE)
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: FOUNTAIN
  Location: world, 0, 0, 0
  Velocity: 0, 0, 0
  Block: BLUE_STAINED_GLASS
  BlockData: []
  Length: 20
  Randomizer: 0
  Delay: 0
```

</details>


### Fountain Line
_Spawns multiple falling blocks which you can change and randomize the velocity of._
_These will slowly move from one location to another._
[Youtube Tutorial](https://youtu.be/7DAIUcIgEjM)
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: FOUNTAIN_LINE
  FromLocation: world, 0, 0, 0
  ToLocation: world, 0, 3, 0
  Velocity: 0, 0, 0
  Block: BLUE_STAINED_GLASS
  BlockData: []
  Randomizer: 0
  Speed: 1
  Frequency: 5
  Delay: 0
```

</details>


### Fountain Path
_Spawns multiple falling blocks which you can change and randomize the velocity of._
_These will move over a path which you can change the speed of._
_You can also enable the Smooth parameter to let it make smooth curves._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: FOUNTAIN_PATH
  Path: 'world, 0, 0, 0; world, 3, 3, 3' 
  # You can also use 'world, 0, 0, 0; 3, 3, 3' for example
  Velocity: 0, 0, 0
  Block: BLUE_STAINED_GLASS
  BlockData: []
  Randomizer: 0
  Speed: 1
  Frequency: 5
  Smooth: true
  Delay: 0
```

</details>


### Item Fountain
_Spawns multiple dropped items which you can change and randomize the velocity of._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: ITEM_FOUNTAIN
  Location: world, 0, 0, 0
  Velocity: 0, 0, 0
  Material: BLUE_STAINED_GLASS
  CustomModelData: 0
  Length: 20
  Lifetime: 40
  Randomizer: 0
  Delay: 0
```

</details>


### Item Fountain Line
_Spawns multiple dropped items which you can change and randomize the velocity of._
_These will slowly move from one location to another._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: ITEM_FOUNTAIN_LINE
  FromLocation: world, 0, 0, 0
  ToLocation: world, 0, 3, 0
  Velocity: 0, 0, 0
  Material: BLUE_STAINED_GLASS
  CustomModelData: 0
  Lifetime: 40
  Randomizer: 0
  Speed: 1
  Frequency: 5
  Delay: 0
```

</details>


### Item Fountain Path
_Spawns multiple dropped items which you can change and randomize the velocity of._
_These will move over a path which you can change the speed of._
_You can also enable the Smooth parameter to let it make smooth curves._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: ITEM_FOUNTAIN_PATH
  Path: 'world, 0, 0, 0; 3, 3, 3'
  # You can also use 'world, 0, 0, 0; 3, 3, 3' for example
  Velocity: 0, 0, 0
  Material: BLUE_STAINED_GLASS
  CustomModelData: 0
  Lifetime: 40
  Randomizer: 0
  Speed: 1
  Frequency: 5
  Smooth: true
  Delay: 0
```

</details>


### Particle
_Spawns simple particles_
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: PARTICLE
  Location: world, 0, 0, 0
  Particle: SMOKE_NORMAL
  Amount: 1
  dX: 1
  dY: 1
  dZ: 1
  Force: false
  Delay: 0
```

</details>


### Particle Emitter
_Spawns simple particles for a specific duration._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: PARTICLE_EMITTER
  Location: world, 0, 0, 0
  Particle: SMOKE_NORMAL
  Amount: 1
  dX: 1
  dY: 1
  dZ: 1
  Force: false
  Length: 20
  StartUp: 0
  Delay: 0
```

</details>


### Particle Line
_Makes a line of particles that goes from one position to another with a specific speed._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: PARTICLE_LINE
  FromLocation: world, 0, 0, 0
  ToLocation: world, 0, 3, 0
  Particle: SMOKE_NORMAL
  Amount: 1
  Speed: 1
  Frequency: 5
  dX: 0
  dY: 0
  dZ: 0
  Force: false
  Delay: 0
```

</details>


### Particle Path
_Makes a line of particles that goes from one position to another with a specific speed._
_These will move over a path which you can change the speed of._
_You can also enable the Smooth parameter to let it make smooth curves._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: PARTICLE_PATH
  Path: 'world, 0, 0, 0; 0, 0, 0'
  # You can also use 'world, 0, 0, 0; 3, 3, 3' for example
  Particle: SMOKE_NORMAL
  Amount: 1
  Speed: 1
  Frequency: 5
  dX: 0
  dY: 0
  dZ: 0
  Force: false
  Smooth: true
  Delay: 0
```

</details>

### Set Block
_Sets a specific block at a specific location. It changes back to the normal block after some time_
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: SET_BLOCK
  Location: world, 0, 0, 0
  Block: STONE
  BlockData: []
  Duration: 100
  Delay: 0
  # Real: false
```

</details>

This effect can't be displayed privately to players if 'Real' is true!


### Fill Block
**COMING NEXT UPDATE**
_The same as Set Block, but affect a cuboid area from one coordinate to another._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: FILL_BLOCK
  FromLocation: world, 0, 0, 0
  ToLocation: world, 3, 3, 3
  Block: STONE
  BlockData: []
  Duration: 100
  Delay: 0
```

</details>

### Replace fill
_The same as Fill Block, but it only chang._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: REPLACE_FILL
  FromLocation: world, 0, 0, 0
  ToLocation: world, 3, 3, 3
  Block: STONE
  BlockData: []
  Replacing: COBBLESTONE
  Duration: 100
  Delay: 0
```

</details>

### Firework
_Summon a highly configurable firework rocket._
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: FIREWORK
  Location: world, 0, 0, 0
  Velocity: 0, 0, 0
  Colors: '#ffffff, #000000'
  FadeColors: ' '
  Power: 2
  FireworkShape: BALL
  Shape: BALL
  ShotAtAngle: false
  Flicker: false
  Trail: false
  Delay: 0
```

</details>

### Console Command
_Send a command via the console._
[Youtube Tutorial](https://youtu.be/BH6qy8Tp_Y0)
<details>
<summary>YML Preset</summary>

```YAML
'1':
  Type: CONSOLE_COMMAND
  Command: 'say EffectMaster is cool!'
  Delay: 0
```

</details>

## Parameters

### Type
The effect type. The current possibilities are `ACTIVATOR`, `ANIMATRONIC`, `ANIMATRONIC_GROUP`, `FALLING_BLOCK`, `FILL_BLOCK`, `FOUNTAIN`, `PARTICLE`, `PARTICLE_EMITTER`, `PARTICLE_LINE`, `SET_BLOCK` and `ACTIVATOR`.

### Delay
The amount of ticks the effect has to wait before it gets played. If the delay is for example set to 60, the effect will be displayed 3 seconds after the show started.

### Length & Duration
Some effects get played for a while. You can set the duration of the effect by changing this parameter. Remember that time is always set in ticks (20 ticks = 1 second).

### Lifetime
For how long something has to stay visible. Used in the Item Fountain and other item effects. This is the time in ticks before the item disappears.

### Location
The location where the effect should be played. This has to be written in the format `world_name, x, y, z`.

### FromLocation
Some effects have 2 locations. This is the first location. The format should be the same as [Location](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#location).

### ToLocation
Some effects have 2 locations. This is the second location. The format should be the same as [Location](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#location).

### Block & Material
The material used in the effect. A list of materials can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
If you're using _Block_ you should only use materials that are blocks!

### Replacing
This parameter is used in the replace fill effect. Only the selected [block](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#block--material) will be replaced.

### CustomModelData
Set the CustomModelData of an item. Primarily used for dropped item effects like ItemFountain.
Read more about it [here](https://mcmodels.net/how-to-tutorials/resource-pack-tutorials/what-is-custommodeldata-2/)!

### BlockData
Add block data or block states to a block. Used in all effects that display blocks or falling blocks.
For example if your block is an oak fence gate, you can use [open=true] as BlockData. Or if you have a chain as block you can use [axis=z,waterlogged=true] to rotate it and waterlog it.
You can read more about BlockStates/BlockData [here](https://minecraft.fandom.com/wiki/Block_states).

### Particle
The particle type. [Here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html) is a list of all the particles.

### Color
When using a colorable particle (REDSTONE, SPELL_MOB and SPELL_MOB_AMBIENT), the color can be set with this parameter. The format should be `red, green, blue`. I suggest using a [color picker](https://g.co/kgs/sUyGN4) for this.

### Amount
Particle effects can be displayed with a specific amount. Use this parameter to set how much particles should be spawned.

### StartUp
Used for Particle Emitter effect. It sets the amount of time it takes for an emitter to display it's full amount of particles. Pretty useful if you're trying to create a smoke machine.

### Speed
The speed of the effect in blocks per second. For example used in ParticleLine.

### dX, dY and dZ
These are the delta values for a particle. Delta specifies the dimensions (in number of blocks) for each dimension of the particle effect, with x y z in the center. Each coordinate specifies the number of blocks from the center that the particles will appear.

### Force
Sets whether the particles should be forced to the player. If this is enabled, the player will be able to see the particle from much further.

### Velocity
Sets the velocity of falling blocks. This is used to launch falling blocks in a specific direction. Don't set these values too high (I would say around a maximum of 10).

### Randomizer
This randomizes the value of the velocity a bit. The higher the randomizer, the more random the velocity. For fountains I suggest putting it from `0.1` to `0.5`.

### Real
Sets whether the block(s) placed should be real. I suggest putting this to false because it gives less lag on the server when using big amounts and it makes sure that you can't mess up if you enter coordinates wrongly. You may think "What is meant by 'real'?", well, Minecraft has something called 'packets'. A packet is basically some information that gets sent from your minecraft server, to your minecraft client or your computer and also the other way around. You can also send 'fake packets' to a minecraft client and that's what the 'Real' parameter means. If it is false then it will only send a packet to the client without the minecraft server ever thinking that a block changed there.

### Name
Used for animatronics and animatronic groups. Set this parameter to the animatronic (group) you would like to play.

### Command
The command to be executed. **Do not use a slash**. For example: 'say EffectMaster is cool!'

### Colors
A list of colors to use in the effect, at the moment only used for the Firework effect. It follows this format: '#hex1, hex2, hex3, ...`
So for example: '#5fc97b, #b8c936, #6336c9, #ed1abc'

### FadeColors
A list of fade colors to use in the effect, at the moment only used for the Firework effect. It follows the same format as the [Colors](https://github.com/M64DiamondStar/EffectMaster/wiki/Effect#colors) parameter.

### FireworkShape
The shape the firework takes for the Firework effect. The possible options are BALL, BALL_LARGE, BURST, CREEPER and STAR. You can view the effects [here](https://minecraft.fandom.com/wiki/Firework_Star#Effects).

### ShotAtAngle
If set to true, it will make the firework rocket fly in a straight line, like when you shoot it with a dispenser or crossbow. You need to edit the Velocity to set the fly direction or else it won't move.

### Flicker
Add flicker to the Firework effect.

### Trail
Add trail to the Firework effect.

### Power
Set the power of an effect. Currently only used for the Firework Effect. How higher the value how longer it will take before the firework explodes.

### Frequency
The frequency is used in the Fountain Line, Item Fountain Line and Particle Line effect. Normally a new entity or particle spawns every tick, but when the speed is very high an empty comes between two entities or particles. To fix that you can set the frequency. The frequency is how many entities/particles there should be every block. 
This effect only activates when the speed is too big that the amount of entities or particles per block is lower than the frequency. 
An example is when a particle line travels 10 blocks forward with a speed of 1 and a frequency of 5. The frequency will not be activated because the speed is 1 block per second which means that there will be 20 particles on one block and 20 is bigger than 5. If we change the speed to 10 then it'll travel with 10 blocks per second. Meaning that there should normally only spawn 2 particles on every block! This is where the frequency kicks in to spawn extra particles to fill in the gap.

### Smooth
If set to true, the path animation will play with smooth curves. If set to fall it will move from the first to the second, from the second to the third ect. without smooth curves.

# What to do when I get an error?
If you get an error and your console is being spammed with errors, check the show config if you entered something wrongly. If you can't see anything then please join our [support discord](https://discord.gg/Scv9afJwXp) for help. If you want to get rid of the spam, just restarting your server will fix it. 