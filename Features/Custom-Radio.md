# How to create a personalized/custom radio ?

<!-- > [!IMPORTANT]  
> There are two folder where you can put your RadioChannel and RadioNetwork : 
> - `BepInEx/plugins/ExtendedRadio/CustomRadios`, this folder is for personal radio and if you use Thunderstorm Mod Manager (TMM) you can't use it, because TMM delete everything when it updates the mod.
> - `BepInEx/plugins/ExtendedRadio_mods/CustomRadios` these folders might not exist, but if you create them, it will work. This folder can be used by everyone. -->

> [!NOTE]  
> During the process of creating a custom radio, I recomend you to have this section of the wiki next to you : [Files hierarchy](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#files-hierarchy).  
<!-- And if you need example of custom radio, just download radio mod from Thunderstore, like the ones made by [CityRat](https://thunderstore.io/c/cities-skylines-ii/p/CityRat/) -->

First you need to [find the folder `ExtendedRadio` in the ModsData folder](https://cs2.paradoxwikis.com/Naming_Folder_And_Files#Storing_generic_data), In this folder, if the folder `CustomRadio` doesn't exist, create it.

<!--https://github.com/AlphaGaming7780/ExtendedRadio/wiki/locate#how-to-find-the-folder-ExtendedRadio-in-the-ModsData-folder -->

Once you found or create the `CustomRadios` folder you can start creating your radio.
<!-- To create a custom radio there is two ways :
> [!NOTE]  
> If you only want to create a radio with music easly, I recommend that you use this method, [before 0.3.0 method](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-before-030), but this method is not recommended for big radio with a lot of files and mods. -->

<!-- |     | [Before 0.3.0](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-before-030) | [After 0.3.0](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-after-030) |
| - | :----------: | :---------: |
| Custom Radio Network | ✅ | ✅ |
| Custom Radio Channel | ✅ | ✅ |
| Custome [Program](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#program) | ❌ | ✅ |
| Custom [Segment](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-segment)  | ❌ | ✅ |
| Custom Audio Data | ✅ | ✅ | -->

<!-- | Custom Network Name | ✅ | ✅ |
| Custom Network Description | ✅ | ✅ |
| Custom Network Icon | ✅ | ✅ | -->

# Create a custom radio

Here's a summary of how to create a custom radio:
1. First you need to [create a network](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-network)
2. Then in your network folder you [create a radio channel](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-channel)
3. In your Radio Channel folder you [create a Program](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-program)
4. In your Program folder you [create a Segment](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-segment)
5. And in your Segment folder, you [add your audio files](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#audioasset-add-audio-files).

## Create a Radio Network

Here are all the steps to create a custom radio network :
1. In your CustomRadios folder, you can create a new folder. Its name will be the network name if there isn’t a JSON file; otherwise, the name specified in the JSON file will be used.
2) (OPTIONAL) Create a file named `RadioNetwork.json`, be sur the extension of the file is .json, not .txt or whatever.  
    2.1. Inside this `RadioNetwork.json` copy/past this :
    ```json
    {
        "name":"Replace This With The Name Of Your Network",
        "description": "A small description of your network IE a tag line or moto",
        "descriptionId": "A small description of your network IE a tag line or moto",
        "icon": "coui://extendedradio/resources/DefaultIcon.svg",
        "allowAds": true
    }
    ```
    2.2. Now edit the JSON to adapte it for your Network, Read this : [Radio Network Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#radio-network)  
    2.3. save your change and quit.
6) Copy/move or [create](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-a-radio-channel) all the radio channel you want to be in this network, inside this Network folder.
7) it's done


## Create a Radio Channel

To create a Radio Channel follow this steps:
1) in your Network folder, create a folder, and go inside.
2) create a new file named `RadioChannel.json`.
3) Open the file you just create and copy/past this code and edit as needed ([more information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#radio-channel)) :
    ```json
    {
        "name": "The Name Of Your Radio Channel",
        "description": "The Description Of Your Radio Channel",
        "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    }
    ```
6) save and quit.

Now you need to create your progrm, you can create as many program as you want, to create a program read : [Create The Program](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-program).

### Create The Program
To create a program follow this steps:
1) Go inside your radio channel folder.
2) create a new folder, and go in.
3) (OPTIONAL) If you want more customization option, create a new file named `Program.json`.  
    3.1. Open the file you just create and copy/past this code and edit as needed ([more information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#program)) :
    ```json
    {
        "name": "My Custom Program",
        "description": "My Custom Program",
        "icon": "coui://extendedradio/resources/DefaultIcon.svg",
        "startTime": "00:00",
        "endTime": "00:00",
        "loopProgram": true,
        "pairIntroOutro": false
    }
    ```
    3.2. Save and quit.  
4) done

If you want to create more programs just repeat the process.

to create a segment read : [Create The Segment](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#create-the-segment).

### Create The Segment

> [!IMPORTANT]  
> you can create one segment for each type, for more information read [Segment Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#segment).

To create a segment follow this steps:
1) Go inside your program folder.
2) create a folder, name it with the segment [type](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#the-properties-3) and go inside.
3) (OPTIONAL) If you want more customization option, create a new file named `Segment.json`.  
    3.1. Open the file you just create and copy/past this code :
    ```json
    {
        "type": "Playlist",
        "tags": [],
        "clipsCap": 2
    }
    ```
    3.2. Now edit the JSON to adapte it for your segment, Read the [segment Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#segment)  
    3.3. save and quit.
4. Done.

If you want to create more segment repeat the process.

To add audio files read : [Add Audio Files](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Custom-Radio#add-audio-files)


### Add Audio Files

To add audio file, you can follow these steps:
1) Go inside your segment folder.
2) create a folder. You can create a folder for each of your audio file or add all your audio file into one folder.
3) In this folder place the audio file you want.
4) (OPTIONAL) If you want more customization option, for each audio file, create a .JSON with the name of the audioclip you want to customize.  
    4.1. Open the file you just create and copy/past this :
    ```json
    {
        "Title": null,
        "Album": null,
        "Artist": null,
        "Type": null,
        "Brand": null,
        "RadioStation": null,
        "RadioChannel": null,
        "PSAType": null,
        "AlertType": null,
        "NewsType": null,
        "WeatherType": null,
        "loopStart": -1,
        "loopEnd": -1,
        "alternativeStart": -1,
        "fadeoutTime": 1
    }
    ```
    4.2. Now edit the JSON to adapte it for your AudioAsset, Read the [AudioAsset Wiki](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/Radio-Elements#audioasset).  
    4.3. save and quit.
5. Done.

# Files hierarchy
<!-- 
<details>
<summary>Before 0.3.0</summary>

```
CustomRadios
└───My Custom Network
    │   icon.svg (OPTIONAL)
    │   RadioNetwork.json (OPTIONAL)
    │
    └───My Cool Radio
        │   icon.svg (OPTIONAL)
        │   RadioChannel.json (OPTIONAL)
        │
        └───audiofiles
                audio1.ogg
                audio1.json (OPTIONAL)
                audio2.ogg
                audio2.json (OPTIONAL)
```

```
CustomRadios
└───My Cool Network
    │   icon.svg (OPTIONAL)
    │   RadioNetwork.json (OPTIONAL)
    │
    └───My Cool Radio Channel
        │   icon.svg (OPTIONAL)
        │   RadioChannel.json (OPTIONAL)
        │
        ├───audio1
        │       audio1.json (OPTIONAL)
        │       audio1.ogg
        │
        └───audio2
                audio2.ogg
                audio2.json (OPTIONAL)
```

</details>

<details>
<summary>After 0.3.0</summary> -->

```
CustomRadios
└───My Custom Network
    │   icon.svg (OPTIONAL)
    │   RadioNetwork.json (OPTIONAL)
    │
    └───My Cool Radio
        │   icon.svg (OPTIONAL)
        │   RadioChannel.json
        │
        └───program1
            │   Program.json (OPTIONAL)
            │
            └───Playlist
                │   Segment.json (OPTIONAL)
                │
                └───audiofiles
                        audio1.ogg
                        audio1.json (OPTIONAL)
                        audio2.ogg
                        audio2.json (OPTIONAL)
```

```
CustomRadios
└───My Cool Network
    │   icon.svg (OPTIONAL)
    │   RadioNetwork.json (OPTIONAL)
    │
    └───My Cool Radio Channel
        │   icon.svg (OPTIONAL)
        │   RadioChannel.json
        │
        └───program1
            │   Program.json (OPTIONAL)
            │
            └───Playlist
                │   Segment.json (OPTIONAL)
                │
                ├───audio1
                │       audio1.json (OPTIONAL)
                │       audio1.ogg
                │
                └───audio2
                        audio2.ogg
                        audio2.json (OPTIONAL)
```

<!-- </details> -->

<!-- > [!NOTE]  
> This image is maybe outdated.

<img src="Images/FS for NRPP.jpg" width="1024">

_Made by CityRat_ -->


