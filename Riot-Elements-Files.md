#### Description
These files contain [[elements|Riot-Elements]] and their [[parameters|Riot-Parameters]].
Each of elements file contains offset value

    BaseOffset: 0,0

of contained elements and elements themselves

    Type: Text
    Name: ADStat
    (...)
    Size: 14
    Align: Left

each split by a single line of dashes

    //////////////////////////////////////

#### Location

    .../hud/elements/*.ini

#### Example

    .../hud/elements/championleft.ini

This file contains elements that if using default non-flipped hud, will display on bottom-left corner, like stats, frame (image), effects, portrait etc.

    BaseOffset: 0,0
    //////////////////////////////////////////
    Type: Text
    Name: ADStat
    Group: HUDLeft
    Enabled: 1
    AlwaysRespond: 0
    Draggable: 0
    Color: 255, 255, 255, 180
    Layer: 3
    Anchor: 0,1
    Rect: 199,956 - 263,970 / 1920x1080
    Font: Microsoft YaHei
    Size: 14
    Align: Left
    //////////////////////////////////////////
    Type: Text
    Name: APStat
    Group: HUDLeft
    Enabled: 1
    AlwaysRespond: 0
    Draggable: 0
    Color: 255, 255, 255, 180
    Layer: 3
    Anchor: 0,1
    Rect: 199,973 - 263,987 / 1920x1080
    Font: Microsoft YaHei
    Size: 14
    Align: Left
    //////////////////////////////////////////
    Type: Text
    Name: ASStat
    Group: HUDLeft
    (...)

#### Trivia

* elements can be removed without a problem as long as the proper structure is preserved
* some elements can be moved between files, but sometimes the elements seem to be hard connected to the file and will cause crash when loading the game or wont appear on screen if moved to another file
* files generally don't allow comments
* some properties don't seem to be used, but are still required for proper file structure