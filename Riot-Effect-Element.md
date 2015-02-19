#### Description

Effect element is a kind of element that contains some kind of animation, shader effect, or some kind of non-static effect. When [[positioning|Riot-Rect]] it behaves exactly like an [[Icon element|Riot-Icon-Element]].

##### Type-specyfic properties

[[Color|Riot-Color-Property]], [[Texture|Riot-Texture-Property]], [[UV|Riot-UV-Property]], [[Effect, EffectColor0, EffectColor1|Riot-Effect-Property]]

#### Example

    //////////////////////////////////////////
    Type: Effect
    Name: Spell0Highlight
    Group: HUDCenterHighlightFX
    Enabled: 0
    AlwaysRespond: 0
    Draggable: 0
    Color: 255, 255, 255, 255
    Layer: 4
    Anchor: 0.5,1
    Rect: 403.2,680.32 - 438.4,715.52 / 1024x768
    Texture: HUDAtlas
    UV: 958,953 - 1022,1017 / 1024x1024
    Effect: Glow
    EffectParams0: 1, 1, 0, 0
    EffectColor0: 255, 255, 255, 255
    EffectColor1: 255, 255, 255, 255
    //////////////////////////////////////////