Welcome to the wiki for the MC Eco Engine! This site should serve as the
definitive usage and API reference for the project.

This documentation is current with [v0.1.1](https://github.com/calebpower/mc-eco-engine/releases/tag/v0.1.1)
of the project.

Basically, the premise of this project is to make Minecraft economy planning a
little more concrete in nature, and as such the project is designed for use in
community-driven Minecraft economy servers. It should be noted that this
project is neither affiliated with nor sanctioned by either Microsoft or
Mojang.

You start of by gathering a list of commodities. Commodities represent any item
in the game that can be bought, sold, crafted, smelted, or otherwise generated,
as an ingredient in the generation of other commodities. For example, when
smelting cobblestone into stone, you would consider both cobblestone and stone
to be commodities for the purpose of this software.

Recipes represent the transmutation workflow allowing you to produce a
commodity from another commodity through some amount of work. To expand on the
example above, lets say that you can use one coal to convert eight cobblestone
into eight stone, and lets say this entire operation takes a total of sixteen
hundred game ticks. A recipe might have the following values:

- product (the thing you're producing): stone
- yield (the amount of stone you get): 8
- work (what you're doing to get the product): smelt
- cost (the amount of work you're putting in): 1600
- ingredients:
  - cobblestone; quantity: 8
  - coal; quantity: 1

Each time you choose to change your economy, you'll work with cookbooks.
Cookbooks are collections of recipes that can be copied over from one cookbook
to the next. A cookbook represents the state of your economy, or a draft of a
desired economy state, at any point in time. So, cookbooks generally correspond
(at the very minimum) to new versions of Minecraft that come out. Each cookbook
has a pantry--that is, out of the global set of commodities that the system is
aware of, a pantry represents only those commodities that are valid for that
particular cookbook. Let's say for example, that TNT is removed from the game
at some point. Well, instead of removing TNT as a global commodity, you'd just
clone a new cookbook and make sure that TNT is no longer in that cookbook's
pantry. This enables you to ensure that each cookbook, and each analytical
comparison of the two cookbooks, is as clean as possible and only contains the
information that you need to make appropriate economical decisions.

The current version (v0.1.1) of this software does not yet have the ability to
compare cookbooks and the recipes therein, but that functionality is certainly
planned, as it represents the core functionality of the product. Nevertheless,
the current iteration of this project should be functional enough to start
creating seed values for the first cookbook.
