# Teacup File
A teacup file has to be located in the ``plugins/Teacups/teacups`` directory to be loaded. It contains all important data to create the teacup in the server. The name (without extension) of the teacup file will be the name of the teacup in-game. Multiple sections of the teacup file will be referenced, to see the entire file, [click here](#An-example-of-a-teacup-file) or scroll down to the end of the page.

### settings
The main settings of the teacup.
```yml
settings:
  radius: 10
  location:
    world: World
    x: -173.5
    y: 5
    z: -60.5
  player-input:
    sensitivity: 1
    rpm-limit: 30
  show:
    auto-start-delay: 15
    default-show: defaultshow
```
#### radius
`Value: Double (Radius)`
The radius of the main circle of the teacup. The cartgroups will spawn on this circle.
#### location
```yml
settings:
  location:
    world: World
    x: -173.5
    y: 5
    z: -60.5
```
##### world
`Value: String (name of the world, is case-sensitive!)`
The world where the teacup should spawn.
##### x
`Value: Double (X-coordinate of the location, can be negative)`
The x-coordinate of the location where the teacup should spawn.
##### y
`Value: Double (Y-coordinate of the location, can be negative)`
The y-coordinate of the location where the teacup should spawn.
##### z
`Value: Double (Z-coordinate of the location, can be negative)`
The z-coordinate of the location where the teacup should spawn.

#### player-input
The settings of this teacup regarding player input (players rotating their carts).
```yml
settings:
  player-input:
    sensitivity: 1
    rpm-limit: 30
```
##### sensitivity
`Value: Integer (rpm)` `!THIS MIGHT CHANGE TO A DOUBLE IN THE FUTURE!`
With how much rpm the cart's rpm should increase when the STEER_VEHICLE packet is received (when the player is steering). I would recommend you to just experiment with this value.
##### rpm-limit
`Value: Integer (rpm)`
The max rpm when player-input is enabled.

#### show
The settings of this teacup regarding shows.
```yml
settings:
  show:
    auto-start-delay: 15
    default-show: defaultshow
```
##### auto-start-delay
`Value: Integer (seconds)`
The time the teacup should wait before starting (if there are players on the ride). This auto-starting behaviour will disable if the value of this setting is 0 or negative. Leaving this setting from your file will also disable the feature.
##### default-show
`Value: String (Name of the show, case-sensitive)`
The show that is started whenever the teacup is auto-started or started with the start command without providing a show to start.

### cartgroups
These settings will determine the layout of your teacup. You can add as many cartgroups and carts as you want, as long as you give them a different name.
```yml
cartgroups:
  #automatically spaces them out evenly
  cartgroup1:
    radius: 3.5
    model:
      type: brick
      modeldata: 1
    #automatically spaces them out evenly
    carts:
      cart1:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'a b cd '
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
            c:
              type: JUNGLE_TRAPDOOR
            d:
              type: SPRUCE_TRAPDOOR
      cart2:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'abab'
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
```
#### How to make a cartgroup
A cartgroup exists out of the following components.
```yml
cartgroups:
  cartgroup1:
    radius: 3.5
    model:
      type: brick
      modeldata: 1
    carts:
      cart1:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'a b cd '
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
            c:
              type: JUNGLE_TRAPDOOR
            d:
              type: SPRUCE_TRAPDOOR
```
##### radius
`Value: Double (Radius)`
The radius of the circle of the cartgroup that will spawn on the circle of the teacup. The carts will spawn on this circle.
##### model
`NOT-MANDATORY!`
`Value: Configurationsection (data for the model)`
The model that will spawn in the middle of the cartgroup. Please look at [model-format](#model-format) for more information regarding the data necessary for the model.
##### carts
`Value: Configurationsection (data for the carts)`
The carts that will be in this cartgroup, these will spawn on the circle of the cartgrouo. Please look at [how-to-make-a-cart](#how-to-make-a-cart) to learn how to make a cart.

#### How to make a cart
A cart exists out of the following components.
```yml
cartgroups:
  cartgroup1:
    carts:
      cart1:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'a b cd '
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
            c:
              type: JUNGLE_TRAPDOOR
            d:
              type: SPRUCE_TRAPDOOR
```
##### radius
`Value: Double (Radius)`
The radius of the circle of the cart that will spawn on the circle of the cartgroup. The seats will spawn on this circle.
##### model
`NOT-MANDATORY!`
`Value: Configurationsection (data for the model)`
The model that will spawn in the middle of the cart. Please look at [model-format](#model-format) for more information regarding the data necessary for the model.
##### seats
The seats that will spawn on the circle on the circle of the cart.
```yml
cartgroup:
  cartgroup1:
    carts:
      cart1:
        seats:
          seatlayout: 'a b cd '
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
            c:
              type: JUNGLE_TRAPDOOR
            d:
              type: SPRUCE_TRAPDOOR
```
###### seatlayout
`NOT-MANDATORY! It will use a default if no value is given. However, it is recommended to configure this.`
`Value: String (an array of chars really)`
The layout of how the models should be placed on the cart's circle. This string will contain the  A space will be an empty space without a seat.
###### models
`Value: Configurationsection (Which model to use for which character in the string)`
This contains the data for which models to use for which character in the seatlayout string.
The name of your model must equal a character in your seatlayout, so it can take its place.

## Model Format
The following settings are currently possible for a model. A model will use **default-values** if the given values are **incorrect**.
```yml
yourmodel:
  type: GRASS_BLOCK
  modeldata: 1
```
### type
`Value: String (The name of the material to use)`
This is the name of the item you want the model to be. You have to use the name of [Spigot's Materials](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html), otherwise the plugin won't be able to detect which item you want to use.

### modeldata
`NOT-MANDATORY!`
`Value: Integer (Your custom model data integer value)`
This setting will only be of use if you use a resource pack to provide custom models. If you want this model to use such a custom model, and it uses custom model data for it. Then you can set this number to the number which you have used for the custom model data of that model in the resource pack. [More info regarding custom model data](https://mcmodels.net/how-to-tutorials/resource-pack-tutorials/what-is-custommodeldata-2/).

## An example of a teacup file
```yml
settings:
  location:
    world: World
    x: -173.5
    y: 5
    z: -60.5
  radius: 10
  #player-input is not mandatory if you don't use the playerinput showaction
  player-input:
    sensitivity: 1
    rpm-limit: 30
  show:
    auto-start-delay: 15
    default-show: defaultshow

cartgroups:
  #automatically spaces them out evenly
  cartgroup1:
    radius: 3.5
    model:
      type: brick
      modeldata: 1
    #automatically spaces them out evenly
    carts:
      cart1:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'a b cd '
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
            c:
              type: JUNGLE_TRAPDOOR
            d:
              type: SPRUCE_TRAPDOOR
      cart2:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'abab'
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
  cartgroup2:
    radius: 3.5
    model:
      type: brick
      modeldata: 1
    carts:
      cart1:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'abab'
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
      cart2:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'abab'
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
  cartgroup3:
    radius: 3.5
    model:
      type: brick
      modeldata: 1
    carts:
      cart1:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'abab'
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
      cart2:
        radius: 2
        model:
          type: brick
          modeldata: 2
        seats:
          seatlayout: 'abab'
          models:
            a:
              type: OAK_TRAPDOOR
            b:
              type: BIRCH_TRAPDOOR
```

