# WORK IN PROGRESS
Partial documentation port from [Radoslaw's original Step by Step](https://docs.google.com/document/d/1bTPTlD0PllaxVQtgoKNokX5FARoK8X8t0rT3dObwR2I).

Windows only code examples from this step by step guide can be found [here](https://drive.google.com/drive/folders/1knQRmxINHBZdszO_fdbI47_dxVuzK9dr).

## UbiGame structure

The UbiGame project can be divided into:

- **GameEngine**: A basic SFML library wrapper and some utility tools to start out quickly. You are more than welcome to modify that part as needed, it only supports basic functionality.
- **Game**: Where the game logic happens. The game's entry point is in GameBoard class.

The best place to start to look for game logic would be the [GameBoard](https://github.com/UbisoftToronto/HackersNest/blob/3eb07853963049a1cecb840e1bc7cb48c4813a35/UbiGame_Blank/Source/Game/GameBoard.cpp#L8):

```
GameBoard::GameBoard()
{

}

GameBoard::~GameBoard()
{

}

void GameBoard::Update()
{	
	
}
```

## First Entity

The UbiGame is based on an Entity system. This means that everything that is shown, manipulated or moved will be called an [Entity](https://github.com/UbisoftToronto/HackersNest/blob/main/UbiGame_Blank/Source/GameEngine/EntitySystem/Entity.h).

```
class Entity
{
    public:
	Entity();
	virtual ~Entity();

	virtual void OnAddToWorld();
	virtual void OnRemoveFromWorld();

	virtual void Update();

	//Base entity params
	sf::Vector2f GetPos()  const { return m_pos; }
	sf::Vector2f GetSize() const { return m_size; }
	float		 GetRot()  const { return m_rotation; }
		
	void		 SetPos(sf::Vector2f pos)   { m_pos = pos; }
	void		 SetSize(sf::Vector2f size) { m_size = size; }
	void	     SetRotation(float rotation) { m_rotation = rotation; }	

        // ...
```

An Entity does not really do much:
- It has a position/size/rotation -> therefore it exists in *Game World*.
- It is *Updated* every frame, so every time a game logic frame ends, the entity will have it’s Update() function called.
- Entity also has [Components](https://github.com/UbisoftToronto/HackersNest/wiki/Step-By-Step-Tutorial#first-component).

So let’s start off by creating our Player entity. In GameBoard.cpp we add a new function and a new member *m_player*:

```
class GameBoard
{
    public:
	GameBoard();
	virtual ~GameBoard();

	void Update();		
	bool IsGameOver() { return false; }

    private:
	void CreatePlayer();          // <-- Added Function
	GameEngine::Entity* m_player; // <-- Added Member
};
```

```
GameBoard::GameBoard()
{
    CreatePlayer(); // <-- Create Entity on Constructor
}

void GameBoard::CreatePlayer()
{
    m_player = new GameEngine::Entity();                            // <-- Create new entity
    GameEngine::GameEngineMain::GetInstance()->AddEntity(m_player); // <-- Add the entity to the engine
}
```

Inside that function the actual player entity is created and added to the main engine system. Without it the entity will not be updated and it will not be rendered. The engine needs to know that we created it, in order to work with it, this step ensures that.

## First component

At this point, if we run the app nothing will happen. We first need to tell our engine to **draw** the player. To do that, we’re going to use a [component](https://github.com/UbisoftToronto/HackersNest/blob/main/UbiGame_Blank/Source/GameEngine/EntitySystem/Component.h).

**Components** are what we equip the entity with, in order to give it functionality. A set of components ultimately controls what an entity can do.

```
class Component
{
public:
	Component();		
	virtual ~Component();
	virtual void Update();

	virtual void OnAddToWorld() {};
	virtual void OnRemoveFromWorld() {};

	//No need to call that, entity is set automatically in GameEngineMain
	void    SetEntity(Entity* ent) { m_entity = ent; }
	Entity* GetEntity() const { return m_entity; }

private:
	Entity* m_entity;
};
```

In order to get our entity to be drawn on the screen we will use the [RenderComponent](https://github.com/UbisoftToronto/HackersNest/blob/main/UbiGame_Blank/Source/GameEngine/EntitySystem/Components/RenderComponent.h) and attach it to our player entity. Some basic components are ready to be used in the [GameEngine/EntitySystem/Components folder](https://github.com/UbisoftToronto/HackersNest/blob/main/UbiGame_Blank/Source/GameEngine/EntitySystem/Components). 

```
void GameBoard::CreatePlayer()
{
	m_player = new GameEngine::Entity();
	GameEngine::GameEngineMain::GetInstance()->AddEntity(m_player);

	m_player->SetPos(sf::Vector2f(10.0f, 10.0f));            // <-- Give the position 10,10 to the entity
	m_player->SetSize(sf::Vector2f(10.0f, 10.0f));           // <-- Give the size 10,10 to the entity

	m_player->AddComponent<GameEngine::RenderComponent>();   // <-- Add a RenderComponent to the entity
}
```

[Image91.png]()

### How does it work?

The [render function](https://github.com/UbisoftToronto/HackersNest/blob/3eb07853963049a1cecb840e1bc7cb48c4813a35/UbiGame_Blank/Source/GameEngine/EntitySystem/Components/RenderComponent.cpp#L30) is called every frame, in which it grabs the entity position and size, and draws a rectangle with **m_fillColor** (which can be set by `void SetFillColor(sf::Color fill) { m_fillColor = fill; }`). The render target provided as the function parameter is pointing to window, which in reality means - draw on the active window.

```
void GameBoard::CreatePlayer()
{
	m_player = new GameEngine::Entity();
	GameEngine::GameEngineMain::GetInstance()->AddEntity(m_player);

	m_player->SetPos(sf::Vector2f(50.0f, 50.0f));  // <-- Move its initial position
	m_player->SetSize(sf::Vector2f(50.0f, 50.0f)); // <-- Make the square bigger

	GameEngine::RenderComponent* render = m_player->AddComponent<GameEngine::RenderComponent>(); // <-- Capturing the new component

	render->SetFillColor(sf::Color::Red); // <-- Change the fill color to Red
}
```

[image28.png]()

## Input and Movement

This is the first game component we’ll create in this example. Let’s call it **PlayerMovementComponent**. For this we will create 2 new files called `PlayerMovementComponent.h` and `PlayerMovementComponent.cpp`.

```
#pragma once

#include "GameEngine/EntitySystem/Component.h"

namespace Game
{
    class PlayerMovementComponent : public GameEngine::Component
    {
    public: 
        virtual void Update() override;        
        virtual void OnAddToWorld() override;
    };
}
```

```
#include "PlayerMovementComponent.h"

using namespace Game; 

void PlayerMovementComponent::Update() {}

void PlayerMovementComponent::OnAddToWorld() {}
```

Once created, we can make our entity react to keyboard inputs in the component update function, and modify the game logic accordingly. Let’s expand our new component Update() function:

```
#include <SFML/Window/Keyboard.hpp>   //<-- Add the keyboard include in order to get keyboard inputs

#include "GameEngine/GameEngineMain.h" //<-- Add this include to retrieve the delta time between frames

using namespace Game;

void PlayerMovementComponent::Update()
{
    Component::Update(); 

    //Grabs how much time has passed since last frame
    const float dt = GameEngine::GameEngineMain::GetTimeDelta();

    //By default the displacement is 0,0
    sf::Vector2f displacement{ 0.0f,0.0f };

    //The amount of speed that we will apply when input is received
    const float inputAmount = 100.0f;

    if (sf::Keyboard::isKeyPressed(sf::Keyboard::Left))
    {
        displacement.x -= inputAmount * dt;
    }

    if (sf::Keyboard::isKeyPressed(sf::Keyboard::Right))
    {
        displacement.x += inputAmount * dt;
    }

    //Update the entity position
    GetEntity()->SetPos(GetEntity()->GetPos() + displacement);
}
```

`sf::Keyboard::isKeyPressed` will return true only if we actually press that key on the keyboard. Since this function is called every frame of the game, it translates to: *If user presses the key, grab the velocity, multiply it by dT, and apply it to our entity*.

Next step is to simply add the component to our Player Entity

```
#include "Game/Components/PlayerMovementComponent.h"

// ...

void GameBoard::CreatePlayer()
{
	m_player = new GameEngine::Entity();
	GameEngine::GameEngineMain::GetInstance()->AddEntity(m_player);

	m_player->SetPos(sf::Vector2f(50.0f, 50.0f));
	m_player->SetSize(sf::Vector2f(50.0f, 50.0f));

	//Render
	GameEngine::RenderComponent* render = m_player->AddComponent<GameEngine::RenderComponent>();

	render->SetFillColor(sf::Color::Red);

	//Movement
	m_player->AddComponent<Game::PlayerMovementComponent>();  // <-- Added the movement component to the player
}
```

[image2.gif]()

## Drawing Sprites

If we want to have something more artistic than a plain color square, UbiGame supports sprite rendering. The [SpriteRenderComponent](https://github.com/UbisoftToronto/HackersNest/blob/main/UbiGame_Blank/Source/GameEngine/EntitySystem/Components/SpriteRenderComponent.h) has the basics to start using sprites in our game.


Note that this component extends the [RenderComponent](https://github.com/UbisoftToronto/HackersNest/blob/main/UbiGame_Blank/Source/GameEngine/EntitySystem/Components/RenderComponent.h). The main new functionality is the method `void SetTexture(eTexture::type texture)`. This method needs a `eTexture::type`. This type is defined in [TextureManager.h](https://github.com/UbisoftToronto/HackersNest/blob/main/UbiGame_Blank/Source/GameEngine/Util/TextureManager.h).

