> **Version notice**  
> This page reflects the BetterRuins mod as of `v0.5.5`

![waystone-quentin-legendarychisel-o3](https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-legendarychisel-o3.jpg?raw=true)

## Summary

This pages contains information regarding Waystones and monoliths which are 2 separate categories of spawning in betterruins.
Waystones are smaller graves or statues which can be found around the world. They are small in size and always have some good loot in them. They can be hard to spot depending on their size. There is a similar category called [Graves](https://github.com/NicIAss/betterruins/wiki/graves) which has even smaller 1 block wide graves to find all around your world.

## Technical Information

Waystones start spawning at least 600 blocks from spawn and have a distance of at least 5000 blocks between each other.

Information about spawn behavior of waystones can be found [here](https://github.com/NicIAss/betterruins/blob/main/assets/betterruins/patches/others/structurespatches/special.json).

Schematic files for waystones can be found [here](https://github.com/NicIAss/betterruins/tree/main/assets/game/worldgen/schematics/overground/special/waystones).

Monoliths start spawning at least 2500 blocks from spawn and have a distance of at least 40000 blocks between each other.
They will also just spawn in Warm temperatures and less forested regions so mostly deserts or similar.

Information about spawn behavior of monolith can be found [here](https://github.com/NicIAss/betterruins/blob/main/assets/betterruins/patches/others/structurespatches/monolith.json).


Schematic files for monoliths can be found [here](https://github.com/NicIAss/betterruins/tree/main/assets/game/worldgen/schematics/overground/special/monoliths)

## Manually Spawning

Video Tutorial can be found here:
https://www.youtube.com/watch?v=T5ijHVoIUbA

With the usage of the vanilla command `/wgen structures list` you will get a list of all the structure groups that are available for manually spawning.
For both waystones and monoliths this is what you are looking for.

```
144: Name: virrno-monolith - Code: game:virrno-monolith - Group: virrno-monolith
     YOff: -4 - MinGroupDist: 40000
145: Name: quentin-waystones - Code: game:quentin-waystones - Group: specialwaystones
     YOff: 0 - MinGroupDist: 5000
146: Name: quentin-waystones - Code: game:quentin-waystones - Group: specialwaystones
     YOff: -3 - MinGroupDist: 5000
147: Name: quentin-waystones - Code: game:quentin-waystones - Group: specialwaystones
     YOff: -1 - MinGroupDist: 5000
148: Name: quentin-waystones - Code: game:quentin-waystones - Group: specialwaystones
     YOff: -8 - MinGroupDist: 5000
149: Name: quentin-waystones - Code: game:quentin-waystones - Group: specialwaystones
     YOff: -2 - MinGroupDist: 5000
150: Name: bellcross-waystones - Code: game:bellcross-waystones - Group: specialwaystones
     YOff: -3 - MinGroupDist: 5000
151: Name: bellcross-waystones - Code: game:bellcross-waystones - Group: specialwaystones
     YOff: -1 - MinGroupDist: 5000
152: Name: ogdred-waystones - Code: game:ogdred-waystones - Group: specialwaystones
     YOff: -1 - MinGroupDist: 5000
153: Name: niclass-waystones - Code: game:niclass-waystones - Group: specialwaystones
     YOff: -2 - MinGroupDist: 5000
```
> **Note:** _The numbers here starting with 144 will be individually for every world depending on what other structure mods exist and what version of the mod or vanilla you use. So you will have to print out your structures list to make this work and can not just use it from this wiki page._

These are all the relevant groups for these structures but now they have individual structures behind them so with for example: `/wgen structures list 144` you will get this output:


```
0: File: monolithfull.json
1: File: monolithmiddleerosion.json
2: File: monolithsmallerosion.json
3: File: monolithveryerosion.json
```

Which then allows you to define your structure and spawn it with the following command: `/wgen structures spawn 144 0`
> **Note:** _Depending on the structure this can spawn above ground level where you then have to `/wgen regen 1` _(Warning this regenerates with a chunk radius of 1 around your player)_ adjust your selected block to change the structures height._

Video Tutorial can be found here:
https://www.youtube.com/watch?v=T5ijHVoIUbA

### Waystones

<table>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-1.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-1 by Quentin
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-2.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-2 by Quentin
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-3.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-3 by Quentin
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-4.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-4 by Quentin
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-5.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-5 by Quentin
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-6.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-6 by Quentin
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-7.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-7 by Quentin
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-8.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-8 by Quentin
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-legendarychisel-o3.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-legendarychisel-o3 by Quentin
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-locusttrap-o1.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-locusttrap-o1 by Quentin
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-tropical-o8.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-tropical-o8 by Quentin
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-quentin-whitemarble1-o2.jpg?raw=true" width="100%">
      <br>
      waystone-quentin-whitemarble1-o2 by Quentin
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-bellcross-o1-4.jpg?raw=true" width="100%">
      <br>
      waystone-bellcross-o1-4 by Bellcross
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-bellcross-o3-1.jpg?raw=true" width="100%">
      <br>
      waystone-bellcross-o3-1 by Bellcross
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-bellcross-o3-2.jpg?raw=true" width="100%">
      <br>
      waystone-bellcross-o3-2 by Bellcross
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/waystone-bellcross-o3-3.jpg?raw=true" width="100%">
      <br>
      waystone-bellcross-o3-3 by Bellcross
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/3.jpg?raw=true" width="100%">
      <br>
      3 by Ogdred
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/waystones/riphypi.jpg?raw=true" width="100%">
      <br>
      riphypi by NiclAss
    </td>
  </tr>

</table>

---

### Monoliths

<table>
<table>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/monoliths/monolithfull.jpg?raw=true" width="100%">
      <br>
      monolithfull by Virrno
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/monoliths/monolithmiddleerosion.jpg?raw=true" width="100%">
      <br>
      monolithmiddleerosion by Virrno
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/monoliths/monolithsmallerosion.jpg?raw=true" width="100%">
      <br>
      monolithsmallerosion by Virrno
    </td>
    <td>
      <img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/monoliths/monolithveryerosion.jpg?raw=true" width="100%">
      <br>
      monolithveryerosion by Virrno
    </td>
  </tr>
</table>


---
