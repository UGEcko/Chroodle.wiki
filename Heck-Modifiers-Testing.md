# Heck Modifiers
This page was sampled from the [Heck Wiki](https://github.com/Aeroluna/Heck/wiki/Modifiers). This page adds more information for deeper understanding.


Modifiers allow you to do basic arithmetic on points. How these modifiers interact can be defined using operations and are done componentwise. These include:
- `opNone`
- `opAdd`
- `opSub`
- `opMul`
- `opDiv`

The true value of modifiers are useful when using base properties which allow referencing some provided values which updates dynamically. This allows for things like following the HMD or setting an object's color to the player's note color. All base properties start with the 'base' prefix.

ex:
```json
{
  "b": -1,
  "t": "AnimateTrack",
  "d": {
    "track": "tutorialnote0",
    "color": ["baseNote0Color", [ 0.4, 0.4, 0.4, 1, "opMul"]] // take the color of left hand notes, and multiply the the rgb values by 0.4
  }
},
{
  "b": 48,
  "t": "AnimateTrack",
  "d": {
    "track": "tutorialnote1",
    "color": ["baseNote1Color"] // just use the right hand note color
  }
}
```

Player Transform
- `baseHeadPosition` : Vector3 <br>
  Returns the players HMD position (World Space)

- `baseHeadLocalPosition` : Vector3 <br>
  Returns the players HMD position in (Local Space)

- `baseHeadRotation` : Vector3 <br>
  Returns the players HMD world rotation (pivots from HMD)

- `baseHeadLocalRotation` : Vector3 <br>
  Returns the players HMD local rotation

- `baseHeadLocalScale` : Vector3 <br>
  Returns the players HMD local scale

- `baseLeftHandPosition` : Vector3 <br>
  Returns the Left Saber position

- `baseLeftHandLocalPosition` : Vector3 <br>
  Returns the Left Saber local position

- `baseLeftHandRotation` : Vector3 <br>
  Returns the Left Saber rotation

- `baseLeftHandLocalRotation` : Vector3 <br>
  Returns the Left Saber local rotation

- `baseLeftHandLocalScale` : Vector3 <br>
  Returns the Left Saber scale

- `baseRightHandPosition` : Vector3 <br>
  Returns the Right Saber position

- `baseRightHandLocalPosition` : Vector3 <br>
  Returns the Right Saber local position

- `baseRightHandRotation` : Vector3 <br>
  Returns the Right Saber rotation

- `baseRightHandLocalRotation` : Vector3 <br>
  Returns the Right Saber local rotation

- `baseRightHandLocalScale` : Vector3 <br>
  Returns the Right Saber scale


Color
- `baseNote0Color` : Vector3

  Returns the Left Note RGB Color
- `baseNote1Color` : Vector3

  Returns the Right Note RGB Color
- `baseObstaclesColor` : Vector3

  Returns the Walls RGB Color
- `baseSaberAColor` : Vector3

  Returns the Left Saber RGB Color
- `baseSaberBColor` : Vector3

  Returns the Right Saber RGB Color
- `baseEnvironmentColor0` : Vector3

  Returns the Left Laser RGB Color
- `baseEnvironmentColor1` : Vector3

  Returns the Right Laser RGB Color
- `baseEnvironmentColor0Boost` : Vector3

  Returns the Left Laser Boost RGB Color
- `baseEnvironmentColor1Boost` : Vector3

  Returns the Right Laser Boost RGB Color
- `baseEnvironmentColorWBoost` : Vector3

  Returns the White Laser Boost RGB Color

Scoring
- `baseCombo` : Int

  Returns the players combo
- `baseMultipliedScore` : Int 

  Returns the players score. As the score can be unlimited, this isnt normalized to 0-1. Ex: A score of 1,000,000 will return 1,000,000. Doesnt factor misses
- `baseImmediateMaxPossibleMultipliedScore` : Int

  Returns the players max possible score which factors misses
- `baseModifiedScore` : Int

  Same as baseMultipliedScore, but factors misses
- `baseImmediateMaxPossibleModifiedScore` : Int

  Returns the players max possible score which doesnt factor misses
- `baseRelativeScore` : Float (0-1 | 4 point precision)

  Returns the players score percentage (ex: 95% returns 0.95xx)
- `baseMultiplier` : Int (1,2,4,8)

  Returns the players multiplier 
- `baseEnergy` : Float (0-1)

  Returns the players energy 
- `baseSongTime` : Float (4 point precision)

  Returns the current time in the map (in seconds)
- `baseSongLength` : Float (4 point precision)

  Returns the song length (in seconds)


## Swizzling
Swizzling is a technique commonly seen in graphics programming. It allows users to arrange components of a vector to create a new vector. We can use this in the same exact way with base properties!
<br>
Example:

Where `"baseHeadLocalPosition"` = `[0, 1, 2]`

`"baseHeadLocalPosition.zyx"` = `[2, 1, 0]`

As you can see, `baseHeadLocalPosition.zyx` references the `zyx` components of `baseHeadLocalPosition`, mirroring the X and Z values

You can also do this with color:

Where `"baseSaberAColor"` = `[0.1, 0.2, 0.3, 0.4]`

`"baseSaberAColor.bagr"` = `[0.3, 0.4, 0.2 ,0.1]`

In this example, `"baseSaberAColor.bagr"` references `"baseSaberAColor"` and rearranges `"baseSaberAColor"` components. (".rgba" -> ".bagr")


Even modifiers that are only floats can be used with swizzling, as Heck stores these variables as float arrays! However, because they are only 1-length arrays; y and z are NOT valid... It must be x.


## Smoothing
Heck also provides smoothing to base properties. This is helpful for many cases if you are tracking any player property such as the head or sabers. Smoothing out their transform can make effects look alot cleaner. 

You can implement this very easily into any property, just simply add `.s` to the end of the property string, and specify a number from 10 to 1 (10 being low smooth, 1 being very high smooth).

Ex: `"baseLeftSaberPosition.s5"` Medium Smoothing.
# Examples:

```json
{
    "b": 0,
    "d": 500,
    "track": "trackExample",
    "animation": {
        "position": ["baseSongTime.xxx"]
    }
}
// Where "baseSongTime" = 10.3012
// position: [10.3012, 10.3012, 10.3012]
```


```json
{
    "b": 0,
    "d": 500,
    "track": "trackExample",
    "animation": {
        "position": ["baseLeftSaberPosition.s2", [1,2,0, "opMul"]] // SMOOTHED
    }
}
// Where "baseLeftSaberLocalPosition" = [2,1.5,0.05] 
// position: [2,3,0] | Uses mult operation to double Y axis and make Z axis always 0.
```

```json
{
    "b": 0,
    "d": 500,
    "track": "trackExample",
    "animation": {
        "color": ["baseSaberAColor",1]
    }
}
// Where "baseSaberAColor" = [1,0,0]
// color: [1,0,0,1]
```