# Plugins / Add-ons

Plugins are files that can share implementation for the TrueEngine.

The goal is to create dynamic library that can create component, systems and events to a game without changing the source code of TrueEngine. So then everyone can implement easily his own tools.

If you want to create a plugin you can see this page [here](https://github.com/TrueMoonn/TrueEngine/wiki/Newcomer#plugins).

# Default plugins

TrueEngine provide default plugins for you to use. As now you can use:
* [**sfml**](https://github.com/TrueMoonn/TrueEngine/wiki/Plugins#sfml) - *Wich is a graphic library plugin*
* [**physic**](https://github.com/TrueMoonn/TrueEngine/wiki/Plugins#physic) - *A 2d physic management*
* [**interaction**](https://github.com/TrueMoonn/TrueEngine/wiki/Plugins#interaction) - *Manage player interactions*
* [**entity spec**](https://github.com/TrueMoonn/TrueEngine/wiki/Plugins#entity-spec) - *Characteristics for entities*
* [**display**](https://github.com/TrueMoonn/TrueEngine/wiki/Plugins#display) - *Display specialities*

## Sfml

### Components

* **"drawable"**

Just a component used as a boolean to check if the entity is drawable or not.
> Creation in toml
```toml
drawable = true
```
> Constructors
```c++
sfml::Drawable();
```

* **"sprite"**

A sf::Sprite base class that contain every information to display a texture on the screen.
> Creation in toml
```toml
[sprite]
path = "path/to/image"    # will be used for the texture
size = [0, 0]             # two values, size x and y to select in the texture in pixels
layer = 0                 # the layer of the sprite, strictly superior or equal to 0
scale = [0, 0]            # [OPTIONAL] two values, the actual size wanted in the window in pixels
```
> Constructors
```c++
sfml::Sprite(sf::Texture& texture, std::size_t layer, const sf::Vector2f& scale = {1.f, 1.f});
sfml::Sprite(sf::Texture& texture, std::size_t layer, const sf::Vector2i& size, const sf::Vector2f& scale = {1.f, 1.f});
```

* **"window"**
A sf::RenderWindow base class that create a window
> Creation in toml
```toml
window = true      # create with default parameters
```
```toml
[window]
name = "name of window"
size = [0, 0]
framerate = 60
```
> Constructors
```c++
Window(const std::string& name = "TE-Game", const mat::Vector2u& size = {1280, 720}, std::size_t framerate = 60);
```

### Systems

* **"follow_player"**

Follow player is a system that take set the sf::View of the window to the player actual position
> **Dependencies**
>* interaction - *player*
>* physic - *position2*

* **"draw"**

Draw every entities that has a sprite, a drawable and a position2 component to a window.
> **Dependencies**
>* physic - *position2*

* **"display"**

Display the window and clear it after
> **Dependencies**

* **"parallax_sys"**

Display parallax sprites based on parallax component informations.
> **Dependencies**
>* display - *parallax*

## Physic

### Components

* **"position2"**

Component that store the 2d position of the entity.
> Creation in toml
```toml
position2 = true    # for a future definition
```
```toml
[position2]
x = 0
y = 0
```
> Constructors
```c++
physic::Position2(float x, float y);
```

* **"velocity2"**

Component that store the 2d velocity of the entity.
> Creation in toml
```toml
[velocity]
x = 0
y = 0
```
> Constructors
```c++
physic::Velocity2(float x, float y);
```

* **"movable"**

Just a component used as a boolean to check if the entity is movable by other objects.
> Creation in toml
```toml
movable = true
```
> Constructors
```c++
sfml::Movable();
```

* **"hitbox"**

Component that store size and position of an hitbox.
> Creation in toml
```toml
[hitbox]
left = 0
top = 0
width = 0
height = 0
```
> Constructors
```c++
physic::Hitbox(const mat::Vector2f& position, const mat::Vector2f& size);
physic::Hitbox(float left, float top, float width, float height);
```

### Systems

* **"movement2"**

Add the position2 and velocity2 of the entity to update the position2.
> **Dependencies**

* **"bound_hitbox"**

Check if the entity hitbox does not collide with another hitbox and move the entity position2 otherwise.
> **Dependencies**

## Interaction

### Components

* **"player"**

Just a component used as a boolean to check if the entity can be interacted by the player.
> Creation in toml
```toml
player = true
```
> Constructors
```c++
interaction::Player();
```

## Entity spec

### Components

* **"health"**

Component that count entity health points.
> Creation in toml
```toml
[health]
amout = 0
delay = 0 | 0.0
```
> Constructors
```c++
eSpec::Health(const std::int64_t &amount, float delay);
eSpec::Health(const std::int64_t &amount, size_t delay);
```

* **"damage"**

Component that is the entity damages point to deal.
> Creation in toml
```toml
[damage]
amout = 0
```
> Constructors
```c++
eSpec::Damage(const std::int64_t &);
```

* **"team"**

Component that store a string as a team name for the entity.
> Creation in toml
```toml
[team]
name = "team_name"
```
> Constructors
```c++
eSpec::Team(const std::string &teamName);
```

### Systems

* **"deal_damage"**

Lower health point when a entity with damage collide.
> **Dependencies**
>* physic - *hitbox - position2*

* **"kill_entity"**

When health points are lower or equal to zero it kill the entity.
> **Dependencies**

## Display

### Components

* **"parallax"**

Component that store the number of duplication and where the sprite shall begin and where it shall end.
> Creation in toml
```toml
[parallax]
iteration = 0
reset = [0, 0]
```
> Constructors
```c++
eSpec::Parallax(std::size_t nb_iterations, const mat::Vector2i& reset);
```

### Systems

