# Environments
This page covers everything about Environments! From lighting to full-on custom environments. Even simple aspects such as Environment Removal.

(THIS PAGE GOES HAND AND HAND WITH THE GEOMETRY PAGE)

# Introduction to Beatsaber Environments
Ever want to add a couple of extra lasers to an environment? Do you not like the Timbaland logo? Did you ever want to create a fully custom environment? Having environment knowledge is one of the basic skills that makes you an amazing map creator... Well, you're in luck! This page will provide as much information as your tiny or big brain can handle!

## Environment (Chroma) IDs
One of the main things you must learn when modifying environments is the basic understanding of how objects in Beatsaber can be modified. We do this by their ID. IDs are created by the Chroma mod so you can use the IDs to modify the object the ID represents, properties that you can modify are [here](https://github.com/Aeroluna/Heck/wiki/Environment#environment-enhancement).

### Chroma ID Structure
Chroma IDs may seem complicated for some at first, but rest assured they are incredibly easy to read. Here is an example with an explanation:

```BTSEnvironment.[0]Environment.[9]NarrowGameHUD.[1]LeftPanel.[0]ComboPanel.[0]ComboText```

Look at this ID. Can you tell what object this represents? Perhaps what environment this object is in? 

If you answered the BTS Environment and the "COMBO" text, you are correct! All IDs always consist of the environment ID/name at the beginning and the object name at the end.
But that's not the best way to look at it.

For a deeper understanding, think about the actual object in the scene. ComboText is the child of the ComboPanel, ComboPanel is the child of LeftPanel, LeftPanel is the child of NarrowGameHUD, etc... This is how Chroma creates the IDs, by reading every single object in the environments hierarchy and assigning it a unique ID. A child object has the ID of its parent object along with its own.

To prove this works, if you set ```BTSEnvironment.[0]Environment``` active to false, everything in the environment is a child to this object so everything will be inactive. However, if you do the same for a more specific object like ```BTSEnvironment.[0]Environment.[6]PlayersPlace```, the PlayersPlace including its children will be inactive.

<hr>

# Environment Modification
In this section, you will learn how to modify an object's properties such as its transform data, set its active state, apply noodle tracks, the different types of lookup methods, and more!

For starters, let's explain the structure of the Environment array in the difficulty file (Taken from heck wiki):
```json
  "environment": [
    {
      "id": "^.*\\[\\d*[13579]\\]BigTrackLaneRing\\(Clone\\)$",
      "lookupMethod": "Regex",
      "scale": [0.1, 0.1, 0.1]
    }
  ]
```

The environment array in the difficulty file contains all environment enhancement actions. In the example above, you may see some properties (id, lookupMethod, and scale). All properties are defined in the [Environment section of the heck wiki](https://github.com/Aeroluna/Heck/wiki/Environment#environment-enhancement). 

This example finds the object that ID ```^.*\\[\\d*[13579]\\]BigTrackLaneRing\\(Clone\\)$``` represents using Regex, and sets its scale on all axis by 0.1.

## Lookup Methods
Lookup Methods are methods of finding an ID in a string of every single ID for the environment. [(Chroma logs are a great way to represent this process)](https://github.com/UGEcko/Chroodle/blob/main/ChromaLogs/1.29.1/BTSEnvironment.log).

Below are some definitions and examples for the 5 different lookup methods using this ID: ``GameCore.[7]PairLaserTrackLaneRing(Clone).[5]RotatingLasersPair`` 
- **Regex (Regular/Rational Expression)**: This method utilizes many different symbols like `$`,`*`,`\`, and more to locate patterns in the chroma logs to find what you're looking for. This has some advantages like being more future-proof compared to methods like `Exact`, and finding more than one ID at a time. You may use websites like https://regex101.com to cook up some regular expressions for IDs. | ``7]PairLaserTrackLaneRing\(Clone\).\[5]RotatingLasersPair$``

- **Exact**: This method behaves like the name states. Type in the exact ID to find the object. | ``GameCore.[7]PairLaserTrackLaneRing(Clone).[5]RotatingLasersPair``

- **Contains**: This method finds every ID that contains a specific string of text. For example, using `Environment` will result in everything being found, as every ID contains Environment. | ```[7]PairLaserTrackLaneRing(Clone).[5]RotatingLasersPair``` (Has to be specific since there are many instances of [5]RotatingLasersPair).

- **StartsWith**: This method compares a string of text with every ID by its starting text. A string of text with 10 characters would be compared with the first 10 characters of every single ID. | ```GameCore.[7]PairLaserTrackLaneRing(Clone).[5]```

- **EndsWith**: This method is exactly like StartsWith, however instead of being found by starting with a substring, it's found by the ID ending with a specific substring. | ```[7]PairLaserTrackLaneRing(Clone).[5]RotatingLasersPair```

<hr>

