> **Version notice**  
> This page reflects the BetterRuins mod as of `v0.5.0`
> Parts of it have been updated to `v0.5.6`

## Summary

This pages contains information regarding multiple types for large to medium ruins which are 2 separate categories of spawning in betterruins.

## Technical Information

Large Ruins start spawning at least 2500 blocks from spawn and have a distance of at least 2800 blocks between each other.

Information about spawn behavior of largeruins can be found [here](https://github.com/NicIAss/betterruins/blob/main/assets/betterruins/patches/modconfig/largeruins.json).

Schematic files for largeruins can be found [here](https://github.com/NicIAss/betterruins/tree/main/assets/game/worldgen/schematics/overground/main/largeruins).

Medium Ruins start spawning at least 500 blocks from spawn and have no set min distance between each other.

Information about spawn behavior of mediumruins can be found [here](https://github.com/NicIAss/betterruins/blob/main/assets/betterruins/patches/modconfig/surface.json).

Schematic files for mediumruins can be found [here](https://github.com/NicIAss/betterruins/tree/main/assets/game/worldgen/schematics/overground/main/mediumruins)

## Manually Spawning

Video Tutorial can be found here:
https://www.youtube.com/watch?v=T5ijHVoIUbA

With the usage of the vanilla command `/wgen structures list` you will get a list of all the structure groups that are available for manually spawning.

As an example we will use waystones and monoliths.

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




### Large Ruins

<table>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0101-femursnapper-o7.jpg?raw=true" width="100%"><br>
brsurfaceruins-0101-femursnapper-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0102-femursnapper-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0102-femursnapper-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0103-femursnapper-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0103-femursnapper-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0104-freianofvoid-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0104-freianofvoid-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0105-dampus-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0105-dampus-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0106-niclass-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0106-niclass-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0107-niclass-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0107-niclass-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0108-dampus-largeruin-o8.jpg?raw=true" width="100%"><br>brsurfaceruins-0108-dampus-largeruin-o8</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0201-ifoz-o11.jpg?raw=true" width="100%"><br>brsurfaceruins-0201-ifoz-o11</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0202-ifoz-o11.jpg?raw=true" width="100%"><br>brsurfaceruins-0202-ifoz-o11</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0203-ifoz-o11.jpg?raw=true" width="100%"><br>brsurfaceruins-0203-ifoz-o11</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0204-niclass-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0204-niclass-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0205-niclass-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0205-niclass-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0206-samgrey-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0206-samgrey-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0207-samgrey-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0207-samgrey-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0208-samgrey-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0208-samgrey-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0401-samgrey-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0401-samgrey-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0402-vil-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0402-vil-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0403-vil-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0403-vil-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0404-vil-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0404-vil-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0405-vil-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0405-vil-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0406-vil-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0406-vil-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0407-virrno-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0407-virrno-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0408-virrno-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0408-virrno-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0501-freianofvoid-o10.jpg?raw=true" width="100%"><br>brsurfaceruins-0501-freianofvoid-o10</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0601-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0601-sirayne-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0602-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0602-sirayne-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0603-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0603-sirayne-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0604-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0604-sirayne-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0605-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0605-sirayne-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0606-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0606-sirayne-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0607-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0607-sirayne-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0608-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0608-sirayne-o7</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0609-sirayne-o7.jpg?raw=true" width="100%"><br>brsurfaceruins-0609-sirayne-o7</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0610-sirayne-o6.jpg?raw=true" width="100%"><br>brsurfaceruins-0610-sirayne-o6</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0611-sirayne-o6.jpg?raw=true" width="100%"><br>brsurfaceruins-0611-sirayne-o6</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0612-sirayne-o6.jpg?raw=true" width="100%"><br>brsurfaceruins-0612-sirayne-o6</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0613-sirayne-o11.jpg?raw=true" width="100%"><br>brsurfaceruins-0613-sirayne-o11</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0614-sirayne-o6.jpg?raw=true" width="100%"><br>brsurfaceruins-0614-sirayne-o6</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0615-sirayne-o6.jpg?raw=true" width="100%"><br>brsurfaceruins-0615-sirayne-o6</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0617-sirayne-o4.jpg?raw=true" width="100%"><br>brsurfaceruins-0617-sirayne-o4</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0701-femursnapper-largeruin-o4.jpg?raw=true" width="100%"><br>brsurfaceruins-0701-femursnapper-largeruin-o4</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0702-femursnapper-largeruin-o4.jpg?raw=true" width="100%"><br>brsurfaceruins-0702-femursnapper-largeruin-o4</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0801-par-largeruin-o5.jpg?raw=true" width="100%"><br>brsurfaceruins-0801-par-largeruin-o5</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0802-par-largeruin-o5.jpg?raw=true" width="100%"><br>brsurfaceruins-0802-par-largeruin-o5</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-0901-rowlyart-largeruin-o4.jpg?raw=true" width="100%"><br>brsurfaceruins-0901-rowlyart-largeruin-o4</td>
  </tr>
  <tr>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-1001-ace-roadsideinn-largeruin-o6.jpg?raw=true" width="100%"><br>brsurfaceruins-1001-ace-roadsideinn-largeruin-o6</td>
    <td><img src="https://github.com/NicIAss/niclass-images/blob/main/betterruins/largeruins/brsurfaceruins-largeruins-o7-ogdred-bigcastleruin1.jpg?raw=true" width="100%"><br>brsurfaceruins-largeruins-o7-ogdred-bigcastleruin1</td>
  </tr>
</table>

---

## Medium Surface Ruins

---

**Information**

[Add relevant information about medium surface ruins here]

**Spawning Information:**

[Add spawning information about medium surface ruins here]

**Images**

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/7c90bf6e-5cf1-4d51-9118-caea1c374a68" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/2e04ea40-0aa9-4213-b8a7-8dc097ab4099" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/a2e45c39-b166-4ec4-bfd5-4fadee9d09fa" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/3e7f86e3-dd97-4cf5-8980-0455b7a848a7" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/de5291b8-0cd6-4919-808e-cbcc5a43db20" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/de069f58-6748-47e8-9fa5-981b9b21c683" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/ba3d4a34-ca85-43a5-a45c-a4e0eba1cd98" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/25c9e264-0596-4e72-8c74-c7721ffa205c" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/2f5dde79-9444-4f88-a774-3a57c4944986" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/9685d3fc-f992-4f53-b08a-8031412820f3" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/18ce6a4a-d14e-4586-9f69-54ea54f567f2" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/0af947b2-700a-4a54-88c8-c24ee5e4773f" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/13f0abf8-8b06-456e-8546-f91ebd4eb7fe" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/8da0d9f6-e0b5-480d-ad3d-66fa9fa3287c" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/77ef1c8e-53c1-485f-8f50-04426f5dea87" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/612971e0-7688-4d94-8467-7008f7a9d9ac" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/50b6eb77-d1c2-462e-8dc0-71794b3090b3" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/a2773dcb-8cb4-4a09-9a0c-f8337001496d" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/eb9bbd3a-53bc-4128-98a1-c283f49ab914" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/4cc453d9-aac4-49d7-8378-e355ba015f60" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/c6590275-5f58-4a50-8073-5b81d7d5fdeb" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/9b562f55-c8d1-4af4-8e88-442a74c3b33a" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/05497cbc-4007-4ba9-a5ef-dfe866215d98" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/8de282e5-b821-4475-a1e6-693b5db46c47" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/299566a3-b212-41ec-b16e-4626597dbebf" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/ee876b56-674b-4d28-9312-b27584843ea3" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/cd372661-c44e-4708-a4d4-f00df7b10c5d" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/efe6929d-b4b2-4b67-8b4f-90cb938398dc" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/30d1d20e-d7df-454e-8680-d4645d2c6f65" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/d61d0a73-ca80-43c2-a9c6-7b28e8b0b1b6" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/88cd25ed-5284-4248-90b7-7cc23a5acb58" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/c75fe9b4-104a-4dbb-be89-6d7fb2279f35" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/81bacf71-17b5-495e-83dd-f55ee2e1cef7" width="100%"></td>
  </tr>
</table>

---

## Desert Specific Ruins

---

**Information**

[Add relevant information about desert specific ruins here]

**Spawning Information:**

[Add spawning information about desert specific ruins here]

**Images**

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/1553f89c-e5a2-4b73-ae3f-9ea60062017a" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/fcabf09b-ef0a-4027-947f-f46ad41ca579" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/7b4032d4-5f31-4e49-a6c9-05f13131e0fc" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/5ced77d4-d52d-4700-b1e3-bda1569abb3a" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/0a1a8de7-fc80-46e1-bdef-c5133172f732" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/3987936c-06e4-4884-b7d8-1ffa06153e03" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/dc3ca149-f0d7-474c-945f-61794ca8d7a9" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/f4dc90f0-b3d4-498b-9a25-ca15480c9fd1" width="100%"></td>
  </tr>
</table>

---

## Surface Entrance Ruins

---

**Images**

<table>
  <tr>
    <td><img src="https://i.imgur.com/iQcAZy1.jpeg" width="100%"></td>
    <td><img src="https://i.imgur.com/qJP8xJ9.png" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://i.imgur.com/XfB7giw.png" width="100%"></td>
    <td><img src="https://i.imgur.com/TdINckZ.jpeg" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://i.imgur.com/lj4XKLR.png" width="100%"></td>
    <td><img src="https://i.imgur.com/B2CpPB0.png" width="100%"></td>
  </tr>
</table>

---
