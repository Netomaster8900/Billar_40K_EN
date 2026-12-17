# Billar_40K_EN
This is the official repository of the english version of the videogame "Billar_40K". Also, this repository includes extensive documentation that helps with the compilation and study of the source code

## Minimum Specs
Billar_40K is designed and optimized specifically for the Athlon 64 x2 6000+(2007) or newer and coded specificaly for MSVC 2022 with C++14.

## Contents
- "Source1.cpp" - The Full source code, ready to compile with an AGW header in the same directory
- "billar.exe" - The final executable, is the reference for any personal modification or proof of the code, and it's the only one that guarrantees the 40KiB of file size
- "LICENSE" - The license, read that, I recommend it
- "README.md" - The same file that you're reading

## How to run
The best part of this game, is that no requires installation, just run directly

## How to play
The most important part (even if not in the first). It is divided into 2 sub-blocks

### Controls
The controls in the spanish version are confusing, so I redesigned them:
|Key|Function|
|-----|--------|
|A|Rotate the cursor in counterclockwise direction|
|W|Increases the cursor distance to the white ball|
|S|Reduces the cursor distance to the white ball|
|D|Rotate the cursor in clockwise direction|
|J|Reduces the force of the shot|
|K|Shoots the white ball|
|L|Increases the force of the shot|

### Indicators
The interface has some indicators that indicate some things like the force of shot, the player who shoots, or the player who plays the striped/plain balls:

<img width="906" height="542" alt="image" src="https://github.com/user-attachments/assets/f0434be5-d5f5-45bc-b330-8f3fc8f5cbf3" />
In the Image, the bar in the red oval is the force indicator which goes from 0 to the maximum declared in the setting "maximum power" in centimeters per second
And the indicator in the blue corner indicates the player who has to shoot and the player who plays the plain colored balls(when it marks in gray) or the striped balls(when the center stays black)
Every valid ball you sink disappear from the table and are added into your designated indicator bar
