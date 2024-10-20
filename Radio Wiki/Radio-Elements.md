
# CustomRadios

## Radio Network
The Radio Network can be see has a countainer for radio, In game, it is the two icon at the top left corner of the radio player.

### The JSON Format
```json
{
    "name": "The name of your Network",
    "nameId": null,
    "description": "A custom Network",
    "descriptionId": null,
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    "allowAds": true
}
```
### The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name | String | NULL | The name of the Network. Show if you don't use translation, alos the ID of the network. |
| nameId | String | NULL |  The ID for the translation string, if you don't use translation don't change this value. |
| description | String | NULL | The description of the network, Show if you don't use translation. |
| descriptionId | String | NULL | The ID for the translation string, if you don't use translation don't change this value. |
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |
| allowAds | Bool | NULL |  |


## Radio Channel
The Radio Channel is the base of your radio.
You can find the radio channel at the left of the Radio Player under the Radio Network.

### The JSON Format
```json
{
    "name": "My cool radio",
    "description": "My cool radio",
    "icon": "coui://extendedradio/resources/DefaultIcon.svg",
    "network": "Public Citizen Radio" ,
}
```
### The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name|     String | NULL | The name of the program |
| description | String | NULL | The description of the program |
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |
| Network (Optional) | String | NULL | The name of the network this radio channel is in. The mod handle that, only use this proprety for test or debug. |

## Program

### The JSON Format
```json
{
    "name": "My Custom Program",
    "description": "My Custom Program",
    "icon": "coui://UIResources/Media/Radio/TheVibe.svg",
    "startTime": "00:00",
    "endTime": "00:00",
    "loopProgram": true,
    "pairIntroOutro": false
}
```

### The properties

| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| name|     String | NULL | The name of the program |
| description | String | NULL | The description of the program |
| icon | String | NULL | The path to the icon, [More Information](https://github.com/AlphaGaming7780/ExtendedRadio/wiki/icon) |
| startTime | String | NULL | The time when this program start, 24H format, HH:MM |
| endTime | String | NULL | The time when this program stop, 24H format, HH:MM |
| loopProgram | Bool | NULL |  |
| pairIntroOutro | Bool | NULL |  |


## Segment

The segment is an essential compoent of the radio, he store all the Audio Asset and say what these AudioAsset is for.

### The JSON Format
```json
{
    "type": "Playlist",
    "tags": [],
    "clipsCap": 2
}
```
### The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| type | String | NULL | The possible type are : `Playlist`, `Talkshow`, `PSA`, `Weather`, `News`, `Commercial` and `Emergency`.|
| tags | String[] | NULL | Tags are used to filter the audio files when the game tries to load this segment. The game will take all the audio files that have the matching tags from the game database, ExtendedRadio already set up the tags for this to work, but you can add more tag if needed. DO NOT TOUCH IF YOU DON'T KNOW HOW IT WORKS. |
| clipsCap | String | NULL | The clipscap it's the amount of AudioAsset to loads when the game want plays this segment. When the game wants to load, this segment is going to randomly take the clipsCap amount of AudioAsset from all. BE SURE THIS NUMBER IS LOWER OR EQUAL TO YOUR AMOUNT OF AUDIO FILE. |

## AudioAsset

The AudioAsset is an essential compoent of the radio, he let you override the date of your audio file.

### The JSON Format
```json
{
    "Title": null,
    "Album": null,
    "Artist": null,
    "Type": null, //<- Do not touch, if you want more info DM me on Discord.
    "Brand": Pilotee,
    "PSAType": null,
    "AlertType": null,
    "NewsType": null,
    "WeatherType": null,
    "tags": []
}
```
### The properties
> [!NOTE]  
> Every property here is optional.

| Key | Value Type | Used by {SegmentType} | Default Value | Description |
| -   | -          | -                     | -             | -           |
| Title | `String` | `Playlist` | NULL | The Title of this song. |
| Album | `String` | `Playlist` | NULL | The Album of this song. |
| Artist | `String` | `Playlist` | NULL | The name of the Artist of this song. |
| Type | `String`| ALL | NULL | ExtendedRadio manage this field for you already. Put `Music` if you want to see the title and artist of the song in the UI, put anything else to hide the title and the artist in the UI. |
| Brand | `String`| `Commercial` | `Pilotee` | Possible values : `Pilotee`, `PinkAndSparkly`, `Placesstages`, `Plasticold`, `PNGMedia`, `PPMchem`, `PrimevalPetrol`, `Pteropus`, `RawrunBikes`, `RoadGarbage`, `RustBucket`, `SaveMoney`, `SawEd`, `ScandicBaron`, `Shinies`, `ShopLate`, `ShortMarket`, `SilentSaulsRealEstate`, `SingTapeRecords`, `SirCutAlot`, `SixtySum`, `SleePeas`, `Smeltingmore`, `SmeltNBlast`, `SnafuInsurance`, `SneakyRidge`, `SoftEnds`, `SomethingAndAll`, `Spasm`, `SpdS`, `Speltware`, `SpendelzRides`, `SpinningSpool`, `SpinOffBakeries`, `SquarePackages`, `StadelmannAndBardolf`, `StChirpsMortuary`, `SteelSaurus`, `StefansStump`, `StrongarmMixing`, `SugarSpike`, `SunAsana`, `Szoftver`, `TattooStudio`, `TeakStoolCo`, `TechOMat`, `TekkVinyl`, `Texstailors`, `THELawAndAccounting`, `ThickDigital`, `Thoseshows`, `TinyToys`, `TreasureTroveComics`, `Trikoosana`, `VelvetDuds`, `Waffords`, `Wingbacks`, `Wolmsburys`, `WovenWool`, `Wrebomm`, `Wroommel`, `Yaxu`, `FreshPots`, `Fries`, `FullOfFoods`, `FullSkillGrinding`, `GoNutsDoughnuts`, `GrandMargay`, `GreedAndGrief`, `GreenoughBiofuel`, `GrindARock`, `GrunKuh`, `HalfAGrain`, `HandAHammer`, `HardcopyBookstore`, `IBeamSteel`, `IMutci`, `IndieLizard`, `InfinityInks`, `InterIoreDesigns`, `Kaagistan`, `Kapea`, `Kapine`, `KinoView`, `KivivskiyJewelry`, `LaurisLentils`, `LeafyGreens`, `LehtoElectronics`, `LFClothing`, `Limzabar`, `LittleBoxes`, `LodgesTravels`, `LoPo`, `LuiboDigital`, `Maito`, `MariinaM`, `MasonJar`, `Matheos`, `MattockAndWinch`, `MeatyBits`, `Merinus`, `MorellosCookieDough`, `Motens`, `MouthwaterPress`, `NeckbeardMikesComics`, `NomSobaNoodle`, `NonsenseVintage`, `NorthNotesPaper`, `Obuwniczy`, `OceanportPharmaceuticals`, `OHFurniture`, `OilAndGearGarage`, `Oiliwood`, `OldAndVinyl`, `Onshore`, `Ordinateur`, `OutlineRealEstate`, `OutskirtsTannery`, `PatbackMedical`, `PeacentPlanks`, `PelicanBiofuel`, `PellemyChemicals`, `PernuApparel`, `PetrolPonyGarage`, `Pharmacy`, `PhrasestackBooks`, `Pihi`, `Pilestack`, `ADDAD`, `269`, `Aivatsu`, `AlkenesCracking`, `AllmostMeat`, `AnnusInteriorDesign`, `AshtrainRecords`, `BanhammerBank`, `Barbarshop`, `BarkMillTannery`, `BellAndCog`, `BendyLetters`, `Bentzel`, `BevPop`, `BigFeetInc`, `BootAndBug`, `BragAndRoost`, `BuccalMucosa`, `Bumberfuel`, `BurlyAndBrawny`, `BurnedBean`, `CardioPatio`, `Carpoco`, `CatInACabin`, `Cebeliverse`, `ChachiThreads`, `CheapAndRandom`, `Chemicalore`, `ChemtrailChemicals`, `Chipperstein`, `ChirperToys`, `ChirpyTeck`, `CitiesCarCustoms`, `ColossalOre`, `CommonGroceries`, `ConsilioBombacio`, `ConsumerApparel`, `CottonOrder`, `CrapfishGranules`, `CrazyColibri`, `CRIMoore`, `Cryersters`, `DamienBite`, `DamskusDiner`, `DennyAlsLaw`, `DennyDenims`, `DiningFine`, `DLCHut`, `Dobbelbock`, `DromeCinema`, `Drydemans`, `DryLaundry`, `Duckytoi`, `Eino`, `FabioAArtGallery`, `Fabricios`, `FattyBite`, `FaultStudios`, `FetchAMovie`, `FilmFileRental`, `FixedTraffic`, `FlowersFlours`, `BedbugHostel`. |
| PSAType | `String`| `PSA` | NULL | Possible values : `Low Electricity Radio Event`, `Low Water Radio Event`, `Traffic Accident Radio Event`, `City Promotion Policy Radio Event`, `Energy Consumption Awareness Policy Radio Event`, `Recycling Policy Radio Event`, `Smog Warning Radio Event`. |
| AlertType | `String`| `Emergency` | NULL | Possible values : `Contaminated Drinking Water Radio Event`, `Forest Fire Radio Event`, `Hail Radio Event`, `Tornado Radio Event`. |
| NewsType | `String`| `News` | NULL | Possible values : `Crime Rate High Radio Event`, `Commerce On The Rise Radio Event`, `Commerce Struggling Radio Event`, `Industry On The Rise Radio Event`, `Industry Struggling Radio Event`, `Traffic Accident Educational Message Radio Event`, `Traffic Accident Radio News Event`, `Birth Rate Down Radio Event`, `Death Rate Down Radio Event`, `Death Rate Up Radio Event`, `High Unemployment Radio Event`, `Tourism Decreased Radio Event`, `Tourism On the Rise Radio Event`, `Aurora Borealis Radio Event`, `City Service Trade Export Radio Event`, `City Service Trade Import Radio Event`, `High Residential Demand Radio Event`, `Noise Pollution Radio Event`, `Stinky City Radio Event`, `Traffic Slow Radio Event`. |
| WeatherType | `String`| `Weather` | NULL | Possible values : `Weather Report Clear`, `Weather Report Cloudy`, `Weather Report Rainy`, `Weather Report Stormy`, `Weather Report Sunny`, `Weather Report Cold`, `Weather Report Freezing`, `Weather Report Hot`. |
<!--| loopStart | `Int` | | -1 | NOT SUPPORTED BY THE MOD ANY MORE, if you want to touch these value DM me on Discord. |-->
<!--| loopEnd | `Int` | | -1 | NOT SUPPORTED BY THE MOD ANY MORE, if you want to touch these value DM me on Discord. |-->
<!--| alternativeStart | `Int` | | -1 | NOT SUPPORTED BY THE MOD ANY MORE, if you want to touch these value DM me on Discord. |-->
<!--| fadeoutTime | `Int` | | -1 | NOT SUPPORTED BY THE MOD ANY MORE, if you want to touch these value DM me on Discord. |-->
<!--| RadioStation | `String`| ALL | NULL | The RadioStation/RadioNetwork where this AudioAsset play. |-->
<!--| RadioChannel | `String`| ALL | NULL | The RadioChannel where this AudioAsset play. |-->

# RadioAddons

## RadioAddon

### The JSON Format
```json
{
    "RadioNetwork": "My Network",
    "RadioChannel": "I love My Radio",
    "Program": "My Custom Program",
    "SegmentType": "Playlist"
}
``` 
### The properties
| Key | Value Type | Default Value | Description |
| -   | -          | -             | -           |
| RadioNetwork | String | NULL | The name of the network |
| RadioChannel | String | NULL | The name of the rad channel |
| Program | String | NULL | the name of the program |
| SegmentType | String | NULL | the segment type, can be `Playlist`, `Talkshow`, `PSA`, `Weather`, `News`, `Commercial` and `Emergency`.|
