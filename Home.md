<p align="center"><img src="https://i.postimg.cc/yNRq8w6w/caelum.png"></p>

The goal of this wiki is to explain how to configure the Caelum mod. This wiki was made for the **1.20.1-2.0.0.0** version of the mod.

## Client Config
Being a client-side-only mod, there is just one config file, the client one called `caelum-client.toml`, located in your `.minecraft/config` folder.

By default, the client config looks like this:
```toml
[moon]
	#How long does it take for the Moon to complete its orbit in ticks.
	#Range: 1 ~ 9223372036854775807
	orbit_period = 708734

[earth]
	#How long does it take for the Earth to complete its orbit in ticks.
	#Range: 0 ~ 9223372036854775807
	orbit_period = 8765812

[stars]
	#What stars to use
	#Allowed Values: VANILLA, CUSTOM, NONE
	stars_type = "CUSTOM"
	#Stars with magnitude above this value won't be rendered.
	#Range: 0.0 ~ 1.7976931348623157E308
	max_magnitude = 5.0
	#Controls the brightness/opacity of the colors.
	#Range: 0.0 ~ 1.7976931348623157E308
	star_brightness = 2.0
	#Should stars have colors?
	star_colors = true
	#Controls the size of the (custom) stars
	#Range: 0.0 ~ 1.7976931348623157E308
	star_size = 1.0

[latitude]
	#What should be affected by the camera latitude (the z coordinate)
	#Allowed Values: NONE, STARS_ONLY, ALL
	latitude_effects = "ALL"
	#Should the northernmost/southernmost points be defined by the world border or by constants here in the config
	#Allowed Values: CONSTANT, BORDER
	world_height_type = "BORDER"
	#The min Z - basically what Z is considered to be the north pole
	#Range: -9223372036854775808 ~ 9223372036854775807
	min_z = -300000000
	#The max Z - basically what Z is considered to be the south pole
	#Range: -9223372036854775808 ~ 9223372036854775807
	max_z = 300000000
	#Shifts the min Z. The idea is that the day-night cycle breaks near poles, so this can help by moving the poles out of the map
	#Range: 0 ~ 9223372036854775807
	min_z_margin = 0
	#Shifts the max Z. The idea is that the day-night cycle breaks near poles, so this can help by moving the poles out of the map
	#Range: 0 ~ 9223372036854775807
	max_z_margin = 0
```

Here is an explanation of these properties:
### Moon 
* `orbit_period` - determines how long in ticks it takes for the Moon to finish its orbit, basically how long a month takes. This affects the position of the Moon on the sky at a given time, and the lunar phase. Keep in mind that currently, in order to keep the mod client sided, this does not affect the lunar phase perceived by the server, which in Vanilla Minecraft affects [Slime spawning in swamp biome](https://minecraft.fandom.com/wiki/Slime#Swamps).
### Earth
* `orbit_period` - determines how long in ticks it takes for the Earth to finish its orbit, basically how long a year takes. This currently affects only the rotation of the stars as slowly over the course of the year you will be able to see from given position different constellations. Setting this to `0` will disable this rotation.
### Stars
Any changes to these properties require you to reload resources to take effect. This can be done by pressing `F3 + T` in-game, changing resource packs or restarting the game.
* `stars_type` - Determines whether to use the Vanilla, Caelum, or none stars.
* `max_magnitude` - Each of the custom stars has an [apparent magnitude value](https://en.wikipedia.org/wiki/Apparent_magnitude), that determines how bright the star is, with larger values meaning dimmer. Stars with a magnitude above this value are not rendered. Has an effect only if `stars_type` = `custom`.
* `star_brightness` - Controls the brightness/opacity of the stars. Has an effect only if `stars_type` = `custom`.
* `star_colors` - If set to `false`, all stars are rendered as white to closer match the look of Vanilla Minecraft. Has an effect only if `stars_type` = `custom`.
* `star_size` - Controls the size of the stars. Has an effect only if `stars_type` = `custom`.
### Latitude
Latitude refers to how far north or south you are (which corresponds to the player's Z coordinate). This affects where on the sky the Sun, Moon, and the stars are. In order to figure out how close to the "poles" the player is it must be defined what Z coordinates represent the poles.

* `latitude_effects` - If set to `NONE`, the game treats everyone as if they were on the equator (which is similar to how Vanilla Minecraft works). If set to `STARS_ONLY`, the stars are rotated as they should be - meaning that certain constellations are not visible from far north/south, but the Moon and the Sun are unaffected. If set to `ALL`, the Moon and the Sun are affected just like the stars, so if you are close to the poles, the Sun and Moon don't climb high above the horizon.
* `world_height_type` - Determines whether the "polar z coordinates" should be calculated from the [world border](https://minecraft.fandom.com/wiki/World_border), or if they are defined in the config.
* `min_z` - The Z coordinate of the north pole. Has an effect only if `world_height_type` = `CONSTANT`.
* `max_z` - The Z coordinate of the south pole. Has an effect only if `world_height_type` = `CONSTANT`.
* `min_z_margin` - Shifts the Z coordinate of the north pole to be further away from the equator. Useful mainly if `world_height_type` = `BORDER`, because the actual lighting (that affects mob spawning) does not correspond to the apparent lighting near the poles (as the sun is always above the horizon).
* `max_z_margin` - Shifts the Z coordinate of the south pole to be further away from the equator. Useful mainly if `world_height_type` = `BORDER`, because the actual lighting (that affects mob spawning) does not correspond to the apparent lighting near the poles (as the sun is always above the horizon).

## Resource Packs
Certain features of the mod (currently just the stars) can be configured using resource packs. This wiki presumes you already know how to make a resource pack, otherwise, you might find useful information on the [Minecraft Wiki](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_resource_pack).
### Stars
To edit the stars used by the mod, create a `caelum` folder inside your `assets` folder. Inside the `caelum` folder create a `stars` folder, resulting in the `assets\caelum\stars` structure. If you use any namespace other than `caelum`, it will not work.

Inside the `stars` folder you can create as many `.json` files as you want, though I recommend having only one called `stars.json`

The structure of the `.json` files should look like this:
```json
{
  "replace": false,
  "stars": [
  ]
}
```
* `replace` affects whether the stars defined by this `.json` file should be added to the already loaded ones, or whether previously loaded stars should be removed.
* `stars` is an array of star objects.

Each star is represented by a `json` object like this:
```json
{
   "name":"HD48915",
   "ascension":1.7677943505,
   "declination":-0.2917512599,
   "magnitude":-1.46,
   "color":"587dff"
}
```
* `name` does not really have an effect on the game, it just makes it easier to navigate the .json files and debug what star is where during development.
* `ascension` represents the ascension of the star in radians
* `declination` represents the declination of the star in radians
* `magnitude` represents the apparent magnitude of the star
* `color` is a hexadecimal representation of the color of the star

The sky in the game is rotated so that the stars that at should be at the north are at the north. The default `stars.json` was generated from the data from [BSC5P-JSON-XYZ](https://github.com/frostoven/BSC5P-JSON-XYZ) by [Frostoven](https://github.com/frostoven).