These cards only have an element to them but not both. You can use these to make Pure Hands to get multiplier bonus for commitment to the hand.

<img width="282" height="372" alt="image" src="https://github.com/user-attachments/assets/6eb74f53-560d-4a98-bbbe-c613a979d90d" />

## Adding your Custom Suit and Rank support

Simply defining `akyrs_pure_rank_atlas` and `akyrs_pure_suit_atlas` to a table that contains atlas **atlas_key** and **pos** on the atlas.
```lua

SMODS.Rank{
    ...,
    akyrs_pure_rank_atlas = {
        atlas_key = 'akysh_haidrank', -- here
        pos = { x = 0 , y = 0 }       -- here too
    }
}
-- alternatively you can do this if you are an add on mod adding to it
AKYRS_CROSSMOD.suit_to_atlas_map["akysh_tree"] = -- for suit Tree 🌲
        { 'akysh_suit_rank', { x = 1 , y = 0 } }
```
For more advanced usage, you may hook into `AKYRS.other_mods_suit_to_atlas(suit_key, card)` and `AKYRS.other_mods_rank_to_atlas(rank_key, card)` for more control over what you want to show.

## Art Guide
### Pure Suits
To make simple Pure Suit, simply take an Ace, remove the rank, invert the fill, crop to card size, cut the corners, add back the suit icons, and give one pixel outline to the center cutout.

<img width="100" alt="image" src="https://github.com/user-attachments/assets/047c1634-ff03-4284-ad8d-f6c513ac6da1" />
<img width="100" alt="image" src="https://github.com/user-attachments/assets/f43b0493-af5e-4e9a-b938-6dab7150e3b1" />
<img width="100" alt="image" src="https://github.com/user-attachments/assets/1c5428ac-919c-4cff-9d13-d658cd79a288" />
<img width="100" alt="image" src="https://github.com/user-attachments/assets/e82942f8-4ab2-4dec-bb07-3116360d1985" />
<img width="100" alt="image" src="https://github.com/user-attachments/assets/353cced9-8577-4c3a-b262-291f73232683" />
<img width="100" alt="image" src="https://github.com/user-attachments/assets/016731d3-5c68-4dc4-a26d-1067c82b7a96" />
<img width="100" alt="image" src="https://github.com/user-attachments/assets/52337c97-e5b3-4082-9355-be18ff83710b" />


You might also want to add a white outline in the center for clarity and better separation between this and enhancements.

#### High Contrast Suits

For High Contrast Suit, you will also need to add a gradient to everything on the card.

Included with the mod file is this thing here

<img width="923" height="190" alt="image" src="https://github.com/user-attachments/assets/1d859f1d-a1fb-4bbd-ab34-6a5396e27b73" />

You will notice that there's blue twin triangle. That is delete mask for Pure Suit cards. You may use it to trim out filled suit cards for consistency.

### Pure Ranks 
Ranks are slightly harder to make art for because each ranks are different.
What I did with the base game suit is that I removed the suits, if it's a number rank, then I scaled up the rank by 4 times and try to fill in the missing pixels so it is scaled up properly (it ended up looking like Fast and Furious numbers). For face cards, I randomly picked one of the face cards of each ranks and removed all colours from them. The last step I did was to add a slight gradient to these cards so that they are slighly different from suited cards.