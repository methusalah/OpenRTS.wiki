Attention: This page is now marked as depreceated. In future we will get a editor to handle all the things for you ;-)

This page describes the data structure used by OpenRTS.

* [Generality](#generality)
* [Unit](#unit)
* [Weapon](#weapon)
* [Turret](#turret)
* [Projectile](#projectile)
* [Mover](#mover)
* [Effect](#effect)
 - [DamageEffect](#damageeffect)
 - [LauncherEffect](#launcherEffect)
 - [PersistentEffect](#persistentEffect)
 - [SpawnEffect](#spawneffect)
 - [BuffEffect](#buffeffect)
* [Actor](#actor)
 - [ModelActor](#modelactor)
 - [AnimationActor](#animationactor)
 - [ParticleActor](#particleactor)
 - [SoundActor](#soundactor)
* [MapStyle](#mapstyle)
* [CliffShape](#cliffshape)
* [NaturalFace](#naturalface)
* [ManmadeFace](#manmadeface)
* [Trinket](#trinket)

# Generality
 - Dataset is engine-independent.
 - Stored in XML catalogs.
 - Editable at runtime.

It is stored in _assets/data_ directory. Whatever the files' names, the directories, and the place you store a XML definition, the engine will read everything at every change, and rebuild the library with all definitions.

That means you can store all units in a file and all weapons in another, or mix a unit with its weapons, turrets, projectiles... in a single file. All in any directory tree.

Each file must have a <catalog> markup, containing all definitions like this : 

    <catalog>
        <[definition type] id="[definition id]">
            <[field1] value="..."/>
            <[field2].../>
            ...
        </[definition type]>
    </catalog>

For each definition type there must be only one ID. For example, you may have a unit with ID="tank", and an actor with ID="tank", but if you have two units with ID="tank", then the engine will only keep the last read.

In the nomenclature : 
- "Link" is a parameter containing the ID of another definition.
- "List" is a parameter that may be used many times (see examples below).

Note that XML interpreter is case sensitive.

# Unit
    <Unit id="tank">
        <UIName value="simple combat armored vehicle"/>
        <Race value="human"/>
        <Radius value="0.8"/>
        <Speed value="4"/>
        <Mass value="1"/>
        <MaxHealth value="120"/>
        <MoverLink value="myMover"/>
        <WeaponList WeaponLink="Canon" TurretLink="TankTurret"/>
        <WeaponList WeaponLink="Machinegun" TurretLink="MountedMachingun"/>
        <WeaponList WeaponLink="FrontLaser"/>
        <ActorLink value="Tank"/>
    </Unit>

A Unit is the base component of an army, controllable by a player or an AI.

Required values :
* MoverLink : Indicates the [mover](#mover) to use.
* ActorLink : Indicates the [model actor](#modelactor) to use.
* MaxHealth : Maximum amount of health the unit have.
* Radius : Collision size of the unit.
* Mass : To add acceleration/deceleration, and inertia in turns.
* Speed : Meters by second.

Optional values :
* WeaponList : Can be added multiple time, each contains a [weapon ID](#weapon) and an optional [turret ID](#turret).
* UIName : Show up in the graphic user interface.
* Race : The tech-tree containing that unit.

# Weapon
    <Weapon id="TankCanon">
        <UIName value="ubber powerful canon"/>
        <EffectLink value="StdDamage"/>
        <Range value="5"/>
        <ScanRange value="7"/>
        <Period value="1.2"/>
        <ActorLink value="TankCanonMainActor"/>
        <SourceBone value="BMuzzle01"/>
        <DirectionBone value="BMuzzleVec01"/>
    </Weapon>

A weapon is a mechanism held by an unit, that launch an effect automatically. A weapon may shot at enemies, throw projectiles, heal allies...

Required values :
* EffectLink : The [effect](#effect) to launch at firing.
* ActorLink : An [Actor](#actor) to launch at firing, ie. an animation or a particle.
* Range : How far the weapon can shoot.
* ScanRange : How far the unit start moving to get in range.
* Period : Delay between two attack.

Optional values :
* SourceBone : The projectile source.
* DirectionBone : The projectile initial direction.
* UIName : Is shown in the graphic user interface.

Note : if a projectile is launched and there is no source or direction bone, the projectile will be fired from the center and the direction of the unit.

# Turret
    <Turret id="Turret">
        <Speed value="200"/>
        <IdleSpeed value="20"/>
        <OnIdle value="ResetOnMove"/>
        <BoneName value="BTurret01"/>
    </Turret>

Turret is a mobile part of an unit (rotating around Z). It is used by a weapon to aim without rotating the unit itself. Turrets are useful to allow shooting while moving, or to make slow unit able to aim fast enemies.

Required values :
* Speed : Rotation speed when the weapon ask for an orientation, in radians per second.
* IdleSpeed : Rotation speed on reseting or spinning.
* OnIdle is the behavior of the turret when weapon doesn't ask anything : 
 - "Reset" : Turret returns to the default position.
 - "ResetOnMove" : Reset only if unit moves.
 - "Spin" : Turret spins. Set a negative IdleSpeed to spin counter clockwise.
 - "Hold" : Turret never get back to the default position.
* BoneName : Name of the bone who will be used to rotate the turret model.

# Projectile
    <Projectile id="Projectile">
        <Speed value="4"/>
        <Mass value="1"/>
        <Precision value="Center"/>
        <MoverLink value="Projectile"/>
        <ActorLink value="StdMissile"/>
    </Projectile>

Projectiles are flying (or falling) objects that are launched at a target like a point on the ground, or a Unit to seek. They launch an effect at arrival.

Required values :
* MoverLink : Indicates the [mover](#mover) to use.
* ActorLink : Indicates the [model actor](#modelactor) to use.
* Mass : To add acceleration/deceleration, and inertia in turns.
* Speed : In meters by second.
* Precision, define where the projectile should land, allows randomness on the arrival point : 
 - "Center" : Seek for the exact center of the target.
 - "InRadius" : Seek for a point inside the target bounding circle.
 - other value : Seek for a point inside a circle around the target of the specified radius.

# Mover
    <Mover id="GroundProne">
        <PathfindingMode value="Walk"/>
        <Heightmap value="Ground"/>
        <StandingMode value="Prone"/>
    </Mover>

Movers are used to move things like units or projectile on the battlefield.

Required values :
* PathFindingMode, indicates how the mover get through the map : 
 - "Walk" : Find a way through all terrain obstacles.
 - "Fly" : Go strait to the destination.
 - "Fall" : Can jump off cliffs. (not yet implemented)
 - "Jump" : Can jump on and off cliffs. (not yet implemented)
 - "Stride" : Cliffs are not obstacles. (not yet implemented)
* Heightmap, indicates mover's altitude : 
 - "Ground" : Stay on the ground.
 - "Sky" : Stay in the sky.
 - "Air" : Can fly at any altitude (projectiles).
* StandingMode, specifies if the mover up vector must follow the terrain slope : 
 - "Stand" : Stay always vertical (typically a person).
 - "Prone" : Tilt to follow the terrain (typically a vehicle).

# Effect

Effects create interactions between battlefield's components. An effect have a single behavior according to it's type (see below), and may launch one or more children effects to form a chain (or a tree).

Initially, an effect is launched with : 
 - a source, for exemple a unit, a building, or a player,
 - a target, a unit, a building, a point on the map,

and gives it to all it's children.

There are many types of effects : 
## DamageEffect
    <Effect id="PunchDamage">
      <Type value="Damage"/>
      <Amount value="9"/>
    </Effect>
Required values :
* Type : "Damage" to indicate it is a DamageEffect.
* Amount : The amount of life to subtract to the target health.

## LauncherEffect
    <Effect id="StdLauncher">
      <Type value="Launcher"/>
      <EffectLinkList value="StdDamage"/>
      <EffectLinkList.../>
      <ProjectileLink value="StdProjectile"/>
    </Effect>
Required values :
* Type : "Launcher" to indicate it is a LauncherEffect.
* EffectLinkList : The effect to trigger at projectile arrival.
* ProjectileLink : ID of the [projectile](#projectile)

Note : the projectile does NOT launch its own effect. It only sends a message to the launcher effect when it arrives (or gives up).

## PersistentEffect
    <Effect id="DoubleShot">
      <Type value="Persistent"/>
      <PeriodCount value="2"/>
      <DurationList value="0"/>
      <DurationList value="0.5"/>
      <DurationList.../>
      <RangeList value="0"/>
      <RangeList value="0.1"/>
      <RangeList.../>
      <EffectLinkList value="ShotEffect"/>
      <EffectLinkList value="ShotEffect"/>
      <EffectLinkList.../>
    </Effect>
Required values :
* Type : "Persistent" to indicate it is a PersistentEffect.
* PeriodCount : the total number of children effects to launch.
* DurationList : the time to wait before next period. You can specify as many as you need.
* RangeList : a random delay (from 0 to value) to add to the corresponding period. You can specify as many as you need.
* EffectLinkList : the effect to launch at the corresponding period. You can specify as many as you need.

Note : the period count is priority. If you specifiy more durations than the count, some won't be triggered. If you specify a larger count, durations will be cycled.

Note : you may specify different numbers of durations, ranges, and effects. The tables will by cycled independently of each other. This may lead to unexpected result, but can be usefull to add variety or stochasticity.
 
## SpawnEffect
Not yet implemented. Will allow to create a new unit.
## BuffEffect
Not yet implemented. Will allow to change any caracteristic of the source or target.

# Actor
Actors are used to represent anything on the battlefield. It may be a model to draw, a sound to play, a particle effect to emit, an animation to trigger... Everything that need to be drawn or played need an actor.

There are many types of actors : 
## ModelActor
    <Actor id="Aircraft">
        <Type value="Model"/>
        <ModelPath value="dir/aircraft.mesh.xml"/>
        <Scale value="1"/>
    </Actor>
Required values :
* Type : "Model" to indicate it is a ModelActor.
* ModelPath : Where to find the model's file.

Optional values :
* Scale : 0.5 is half the size, 2 is double size. Default is 1.
* ScaleX/ScaleY/ScaleZ : To set different scales on each axis.

## AnimationActor
    <Actor id="Run">
        <Type value="Animation"/>
        <AnimName value="run"/>
        <Speed value="2"/>
        <Cycle value="Cycle"/>
    </Actor>
Required values :
* Type : "Animation" to indicate it is an AnimationActor.
* AnimName : Name of the animation to launch.
* Speed : To accelerate or slow the animation.
* Cycle, indicates what to do at the end of the animation : 
 - "Once" : Do nothing.
 - "Loop" : Play again.
 - "Cycle" : Play backward.

## ParticleActor
    <Actor id="Machinegun">
        <Type value="Particle"/>
        <SpritePath value="particles/flame.png"/>
        <NbCol value="2"/>
        <NbRow value="2"/>
        <Velocity value="5"/>
        <Fanning value="0.1"/>
        <Duration value="100"/>
        <MaxCount value="30"/>
        <PerSecond value="100"/>
        <StartSize value="0.2"/>
        <EndSize value="0.1"/>
        <StartColor R="255" G="255" B="0" A="180"/>
        <EndColor R="255" G="0" B="0" A="255"/>
        <MinLife value="0.2"/>
        <MaxLife value="0.6"/>
    </Actor>

Required values :
* Type : "Particle" to indicate it is a ParticleActor.
* SpritePath : Where to found the particle sprite file.
* MaxCount : The maximum number of particle living at the same time for this emitter.
* PerSecond : Particles to spawn by seconds.
* MinLife : Min duration of a particle. Life is randomly choosen between min and maxfor each particle.
* MaxLife : Max duration. 
* StartSize : Particles' size at spawn.
* EndSize : Size at end of life.
* StartColor : Particles' color at spawn. including alpha.
* EndColor : Color at end of life.

Optional Values :
* RotationSpeed : Particles may spin around. Set a negative value to rotate in the other direction. "0" by default.
* EmissionBone : The name of the bone on the parent model, where the emitter emits. Default : the center of the parent model .
* DirectionBone : The name of the bone that indicate the direction. Default : a vector in front of the parent model.
* NbCol : For multiple sprites, the number of columns inside the image.
* NbRow : For multiple sprites, the number of rows inside the image.
* RandomSprite : The particle picks a sprite randomly inside the image and keep it.
* Velocity  : The initial speed of the particle in meter by second. "0" by default.
* Fanning : An angle in degrees to vary the velocity direction. 20 will make a cone, 180 half a sphere, 360 all around.
* Duration : The life time of the particle emitter in millisecond. "0" means it emits only one particle. By default, the particle emitter will live until the actor stops playing.
* Gravity : If true, the particles fall. False by default. There is currently no way to set the particle's mass.
* Facing :
 - Default : The particles' sprite face the camera.
 - "Velocity" : The particles face the velocity vector direction.
 - "Horizontal" : The particles face the sky.
* Add : Set to false to allow particles' transparency.
* StartVariation : Distance to specify a sphere around the emitter. The particle will be spawned at any point inside that sphere.

Note : If using an animated sprite, the image will be read from left to right and top to bottom.

# MapStyle
# CliffShape
# NaturalFace
# ManmadeFace
# Trinket