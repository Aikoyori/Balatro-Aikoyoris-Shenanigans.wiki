Adds these cool Blind Icons to shorten the description of it for common abilities and difficulty.

This cross-mod stuff does not need to be put in the special file.

<img width="700" height="648" alt="image" src="https://github.com/user-attachments/assets/9627cb11-1225-4a18-beb6-6be0fab91d19" />
<img width="324" height="579" alt="BUG blind in Blind Select" src="https://github.com/user-attachments/assets/842622ab-d5b9-4b5c-b09a-ddd0f00c8a61" />


## Synopsis
<details>
<summary>Long Images: Click to Read</summary>
When I was creating my mod, I ran into a problem where the legibility of blind texts on small size is questionable. Here's an example

<img width="491" height="384" alt="Discord_20250725-214341" src="https://github.com/user-attachments/assets/d3617668-ec51-4f7e-9257-f9491d4633af" />

The Blind looks fine in Blind collection page. But how about in game?

<img width="260" height="338" alt="image" src="https://github.com/user-attachments/assets/56d7074c-6fb3-46e7-8614-18ac6c76b3f9" />

In this image, you can barely read it.
<img width="700" height="648" alt="Discord_20250725-221334" src="https://github.com/user-attachments/assets/ee54354b-eb0c-4c01-b108-2d5fa059b713" />
 It gets worse. That's why I created this system to make use of Balatro's info_queue style system.
</details>

## Using preexisting icons included with the mod
This section of the page lists Blind properties you can set to use the preexisting icons for your blinds. 

> [!NOTE]
> Setting some of these `debuff.???` for these not only shows the icon but makes the blinds have the ability that you set

> [!IMPORTANT]
> I will omit talking about the icons since you are already here. These features DO come included with icons anyway. I will just explain what they do. Also, to set these properties, all you have to do is put it in your definition.
> ```lua
> SMODS.Blind {
>    key = "the_intimidation",
>    mult = 1.5,
>    pos = { y = 30},
>    dollars = 5,
>    boss_colour = HEX("273eaa"),
>    debuff = {
>        akyrs_blind_difficulty = "expert" -- // here
>    },
>    loc_txt = {
>
>    }
> }
>```

- `blind.debuff.akyrs_blind_difficulty`
  - This icon has no direct effect on gameplay. Setting this property to one of the valid difficulties will show the difficulty icon for the blind.
  - Included difficulties are `expert`, `master`, `ultima`, `remaster`, `lunatic` and `dx`
    - These blinds should be harder as the difficulty progresses (noted by the style of them).
    - `dx` difficulty is reserved for More Fluff's The Ticket voucher which spawn DX variants of vanilla blinds in Ante 8 but you can use it if you want to.

- `blind.debuff.blind.debuff.akyrs_is_forgotten_blind`
    - This icon is reserved for **Forgotten Blinds**, blinds that only appear in Ante 0 or lower.

- `blind.debuff.akyrs_cannot_be_disabled`
    - Setting this for a blind prevents it from being disabled, ever.

- `blind.debuff.akyrs_cannot_be_rerolled`
    - Setting this for a blind prevents the boss from being rerolled.

- `blind.debuff.akyrs_is_word_blind`
    - Setting this for a blind only shows the icons for Word Blinds.
        - Word Blinds are Blinds that exclusively appear in Wording Mode aka. the mode where you can make words and stuff.

- `blind.debuff.akyrs_is_puzzle_blind`
    - Setting this for a blind only shows the icons for Puzzle Blinds.
        - Puzzle Blinds are Blinds that can only be defeated with a special win condition. For example, a blind might make you play 3 hands of the same type that is your most played hand.

- `blind.debuff.akyrs_is_endless_blind`
    - Setting this for a blind only shows the icons for Blinds that only appears in Endless Mode.
        - You will have to do `in_pool` function yourselves

- `blind.debuff.akyrs_is_postwin_blind`
    - Setting this for a blind only shows the icons for Blinds that only appears above winning Ante (no need to won).
        - You will have to do `in_pool` function yourselves too

> [!NOTE]
> Post Win Blind and Endless Blinds might seem the same to an average eye but they are not exactly the same.
> Post Win Blinds can appear as a choice in rerolls if you are above the winning ante and you have not won yet.
> Yes, it's niche but ¯\\\_(ツ)\_/¯

- `blind.debuff.akyrs_cannot_be_overridden`
    - Setting this for a blind prevents it from being overridden once it's set
        - This might be confusing but all that it does is make it so that the blind cannot change mid-blind to something else
        - Some mods do in fact change the blind mid-blind (such as mine) but they are niche.

- `blind.debuff.akyrs_cannot_be_skipped`
    - Setting this for a blind prevents it from being skipped in Blind Select
        - This might seem like a pointless property but some mods do in fact allow boss blinds to appear in place for Small Blind and Big Blind so this prevents them from being skipped in that part

## Adding Fully Custom Blind Icons
> [!WARNING]
> This only works with 0.2.0-alpha-250725i and newer! Update your mod if it's older.

> [!WARNING]
> This whole part will require you to put it in the special file if your mod priority is lower than (or equal to) 700.


### Step 1. Register your assets so that it can be used
In this step, you will have to hook to `AKYRS.other_mods_blind_icons_pos(key)`
Here is a skeleton for you.
```lua
local original_blind_icon_pos = AKYRS.other_mods_blind_icons_pos
AKYRS.other_mods_blind_icons_pos = function(key)
    -- insert your code over here
    return original_blind_icon_pos(key)
end
```
For this function, you will need to return asset atlas from `G.ASSET_ATLAS` as first return value and `pos` as second value.
Here's an example that uses the original asset's icon. The `pos` value is the exact same `pos` as when you define anything else.

```lua
local original_blind_icon_pos = AKYRS.other_mods_blind_icons_pos
AKYRS.other_mods_blind_icons_pos = function(key)
    if key == "akysh_no_perkeo" then -- [A] it is advised to put your mod prefix in this to not clash with other mods if you're doing the special file method
        return G.ASSET_ATLAS["akyrs_aikoyoriMiscIcons"], { x = 2, y = 0 } -- don't forget your mod's prefix if you use your own atlas
    end -- another note, this icon was actually planned for something else but for now it's unused
    return original_blind_icon_pos(key)
end

```
Do above as many icons as you need.

### Step 2. Hook so that the icons show up
Now that you got the function to return the assets object and position of it, you'll have to tell the game to display these icons on certain conditions
Skeleton:
```lua
local original_other_mods_blind_icon = AKYRS.other_mods_blind_icons
AKYRS.other_mods_blind_icons = function(blind,ability_text_table,extras,data)
    -- no need to return on this one
    original_other_mods_blind_icon(blind,ability_text_table,extras,data)
end
```
You can do it like me and put everything in `blind.debuff` or any other conditions for the blind.
```lua
local original_other_mods_blind_icon = AKYRS.other_mods_blind_icons
AKYRS.other_mods_blind_icons = function(blind,ability_text_table,extras,data)
    if blind.debuff.akysh_no_perkeo then
        AKYRS.generate_icon_blinds("akysh_no_perkeo",data) -- Don't forget the prefix if you have it in [A]!
    end
    original_other_mods_blind_icon(blind,ability_text_table,extras,data)
end
```
### Step 3. Put Text on the icons
One last thing you have to do is to add localization for these icons. First, you will have to create a new `AKYRS.DescriptionDummy` for localization as they are a helper for creating more fancy `info_queue` of the mod.
All you have to do in this step is to do it like this.
```lua
AKYRS.DescriptionDummy{
    key = "no_perkeo,
}
```
or if you are using special file...
```lua
AKYRS.DescriptionDummy{
    prefix_config = false, -- [B] // only do this if you
    key = "dd_akysh_no_perkeo", -- [C]
    -- you can do key = "no_perkeo" if you are not using special file
}
```
> [!NOTE]
> Due to how special files are loaded, if you are using special file, you will have to set `prefix_config` to `false` on [B] and define the object by typing the full key in [C].

For the time being, you can only localize it in `descriptions.DescriptionDummy[<your key with prefix>]`. (Which should be where you localize static text anyway)
```lua
DescriptionDummy={
    dd_akysh_no_perkeo = {
        name = "No Perkeo",
        text = {
            "Destroy Perkeo on sight",
        }
    }
},
```

And it should work!

### Adding custom difficulty icons

Similarly to how custom icons can be created, you may omit hooking into `AKYRS.other_mods_blind_icons` and suffix the end of your key with "_blind" then use the built in `blind.debuff.akyrs_blind_difficulty` to set your difficulty

