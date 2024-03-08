<p align="center">
     <a href="https://github.com/DeathAruban/Sidebar-Mcbe">
		<picture>
			<source srcset="https://github.com/DeathAruban/Sidebar-Mcbe/blob/main/img/sidebar.png" media="(prefers-color-scheme: dark)">
			<img src="https://github.com/DeathAruban/Sidebar-Mcbe/blob/main/img/sidebar.png" loading="eager" />
		</picture>
	</a><br>
	<b>Texture Sidebar+ from maximum scoreboard customization for servers dedicated, realms and vanilla worlds 1.20.60</b>
</p>

<p align="center">
	<a href="https://github.com/DeathAruban/Sidebar-Mcbe/releases/latest"><img alt="GitHub release (latest SemVer)" src="https://img.shields.io/github/v/release/DeathAruban/Sidebar-Mcbe?label=release&sort=semver"></a>
	<a href="https://github.com/DeathAruban/Sidebar-Mcbe/releases/latest"><img alt="GitHub release (latest by SemVer)" src="https://img.shields.io/github/downloads/DeathAruban/Sidebar-Mcbe/latest/total?sort=semver"></a>
<img alt="YouTube Video Views" src="https://img.shields.io/youtube/views/-xR-FUy7Jjk&t?style=social">
<img alt="GitHub repo size" src="https://img.shields.io/github/repo-size/DeathAruban/Sidebar-Mcbe">
<img alt="PingPong status" src="https://img.shields.io/pingpong/status/sp_7b7ce509b36c47ee9b20d041d018dc0a">
<img alt="GitHub" src="https://img.shields.io/github/license/DeathAruban/Sidebar-Mcbe">
</p>

## Support for minecraft base worlds

| World MCBE | Supported   |
| ------- | ------------------   | 
| 1.21.x   |:white_check_mark: | 
| 1.20.x   |:white_check_mark: | 
| 1.19.60   |:white_check_mark: |   
| 1.18.x   | :x:  | 
| 1.17.x   |  :x: |
| 1.16.x   | :x:  |
| < 1.15.x   | :x: |


## Support for minecraft Beta/Preview

| Version MCBE Beta| Supported   | 
| ------- | ------------------   | 
| 1.21.x   | :white_check_mark:  | 

## Support for minecraft base Server and Realms

| Server/Realms MCBE | Supported   |
| ------- | ------------------   |  
| 1.21.x   |:white_check_mark: | 
| 1.20.x   |:white_check_mark: | 
| 1.19.60   |:white_check_mark: |   
| 1.18.x   | :x:  | 
| 1.17.x   |  :x: |
| 1.16.x   | :x:  |
| < 1.15.x   | :x: |

## Suppport device for minecraft bedrock edition

| Device | Supported   |
| ------- | ------------------   |
| Android  | :white_check_mark:  |
| Ios  | :white_check_mark:  |
| windows 10/11  |  :white_check_mark: |
| PS4/PS5  | :white_check_mark: |
| Xbox x/s   | :white_check_mark: |
| Switch | :white_check_mark:  |

## Server Client support

| Device | Supported   |
| ------- | ------------------   |
| Pocketmine | :white_check_mark:  |
| Nukkit  | :white_check_mark:  |
| LiteLoader  |  :white_check_mark: |
| BedrockPowder  | :white_check_mark: |
| MiNET  | :white_check_mark: |
| Podrum | :white_check_mark:  |
| DragonFly | :white_check_mark:  |
| JukeBoxMC | :white_check_mark:  |
| BDSX | :white_check_mark:  |
| BlueBird | :white_check_mark:  |
| GreenFrogMCBE | :white_check_mark:  |
| Netrex | :white_check_mark:  |
| SteadFast2 | :white_check_mark:  |
| LiteCore | :white_check_mark:  |
| EskoBE | :white_check_mark:  |
| PieMC | :white_check_mark:  |

# How does it work
via the titleraw command your custom sidebar will appear
```json5
/titleraw @s title {"rawtext":[{"text":"Get Ready!"}]}
```
to make the text appear in the scoreboard use title, no actionbar or subtitle.
for more info on how to use the title raw go here:
[Link title raw 1 ](https://www.digminecraft.com/game_commands/titleraw_command.php)
or
[Link title raw 2 ](https://wiki.bedrock.dev/commands/tellraw.html#top)

to show the custom scoreboard that uses titleraw you must first create the scoreboard with the command:

Static Logo:
```json5
/scoreboard objectives add test dummy da.aru.logo
```
Animated Logo:
```json5
/scoreboard objectives add test2 dummy da.aru.anim'
```

once created you must make it visible to do what you do

```json5
/scoreboard objectives setdisplay sidebar test
```

## Sidebar + 
 Part edit
 
 | Code Score Custom | Property Name | Type | Default Value |
 | ------- | ------------------  | ------------------  | ------------------  | 
 | $position_score_aru | offset | Vector [x, y] | [0, 0] | 
 | $icon_size | size | Vector [width, height] | ["default", "default"] |
 | $anchor_from_aru | anchor_from | enum | center |
 | $anchor_to_aru| anchor_to | enum | center |
 | $position_icon | offset | Vector [x, y]| [0, 0] |
 | $title_score_aru | font_type | enum | default |
 | $title_size_aru | font_size | enum | normal |


## For more Info visit Wiki Bedrock Json Ui
[Link Wiki Bedrock Json Ui and more](https://wiki.bedrock.dev/json-ui/json-ui-documentation.html)
