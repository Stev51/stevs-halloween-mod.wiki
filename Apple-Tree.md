# Apple Tree

Apple Tree is a new type of tree which can be considered a variant of Oak Trees. It uses Oak Logs as its wood and Apple Leaves as its leaves. It's grown with Apple Saplings.

Apple Trees serve to give the player a more reliable source of Apples, which are used to craft [Caramel Apples](https://github.com/Stev51/stevs-halloween-mod/wiki/Caramel-Apple) and [Candy Apples](https://github.com/Stev51/stevs-halloween-mod/wiki/Candy-Apple).

Apple Trees do not generate in the world naturally. They can be obtained by planting an Apple Core. Once one tree is grown, more can be grown from Apple Saplings, which drop from its leaves.

It grows in the exact same shape as non-fancy Oak Trees, but it cannot grow with only one block of space between the bottom leaves and the ground. Therefore, a player always has enough room to walk underneath any Apple Tree.

## Appearance

| No Apples | With Apples |
|-----------|-------------|
| <img width="600" alt="Screenshot of Apple Tree without apples" src="https://github.com/user-attachments/assets/010c43ac-b368-4ee0-8090-627a1e19a291" /> | <img width="600" alt="Screenshot of Apple Tree with apples" src="https://github.com/user-attachments/assets/fe653112-c3a5-45df-819a-0f86f2012265" /> |

# Apple Core

Apple Core is an item crafted from Apples. Its only purpose is to place Apple Saplings. Right-click with the Apple Core to place it just as you do with any sapling item.

## Recipes

1. Shapeless (1x Apple Core)
    - 1x Apple

## Sprite

<img width="256" height="256" alt="Apple Core sprite" src="https://github.com/user-attachments/assets/78e36db4-9cb9-4bf4-9a17-e9107300cf35" />

# Apple Sapling

It's identical to vanilla saplings, but grows Apple Trees.

Like vanilla saplings, it can be placed in Flower Pots.

It can be obtained by placing down an Apple Core, or from Apple Leaves (either breaking without shears or decaying).

## Sprite

<img width="256" height="256" alt="Apple Sapling sprite" src="https://github.com/user-attachments/assets/c5b28199-1288-4710-a9df-54a3582ecb65" />

# Apple Leaves

Apple Leaves is a block very similar to Oak Leaves, but with expanded functionality.

Apple Leaves blocks initially appear as a yellow variant of Oak Leaves, but eventually grow visible apples. When apples are present, the block may be right-clicked to harvest the apples (1-3 apples each harvest).

The block may be right-clicked with Bone Meal at any time to use up the Bone Meal and grow apples.

Like vanilla leaf blocks, it must be sheared to obtain. When broken without shears or decayed, its drops are identical to Oak Leaves, except that it drops Apple Saplings instead of Oak Saplings. Also like vanilla leaves, the block is very flammable, and decays naturally based on the presence of Oak Logs.

**Technical details:** Apple Leaves blocks are given an Age property of 0 when placed. When they are randomly ticked, their Age increases by 1, until they reach the Age value of 3; apples are present at Age 3. Bone Meal sets Age to 3, and harvesting sets Age back to 0.

## Sprites

| No Apples | With Apples |
|-----------|-------------|
| <img width="256" height="256" alt="Apple Leaves sprite without apples" src="https://github.com/user-attachments/assets/f6599bc3-d866-4cdf-b9e9-c48a6e0b1097" /> | <img width="256" height="256" alt="Apple Leaves sprite with apples" src="https://github.com/user-attachments/assets/02382711-3485-470c-9d54-ff17e3ae2e7a" /> |
