# Plugins / Add-ons

Plugins are files that can share implementation for the TrueEngine.

The goal is to create dynamic library that can create component, systems and events to a game without changing the source code of TrueEngine. So then everyone can implement easily his own tools.

If you want to create a plugin you can see this page [here](https://github.com/TrueMoonn/TrueEngine/wiki/Newcomer#plugins).

# Default plugins

TrueEngine provide default plugins for you to use. As now you can use:
* **sfml** - *Wich is a graphic library plugin*
* **physic** - *A 2d physic management*
* **interaction** - *Manage player interactions*
* **entity spec** - *Characteristics for entities*
* **display** - *Display specialities*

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

```
> Constructors
```c++
```

* **"window"**

### Systems

* **"follow_player"**
* **"draw"**
* **"display"**

## Physic

### Components

### Systems

## Interaction

### Components

### Systems

## Entity spec

### Components

### Systems

## Display

### Components

### Systems

