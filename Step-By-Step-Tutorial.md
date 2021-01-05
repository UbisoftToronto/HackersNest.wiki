# WORK IN PROGRESS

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
- Entity also has [Components](LINK TO COMPONENTS SECTION).

So let’s start off by creating our Player entity. In GameBoard.cpp we add a new function and a new member *m_player*:

//Missing code here

Inside that function the actual player entity is created and added to the main engine system. Without it the entity will not be updated and it will not be rendered. The engine needs to know that we created it, in order to work with it, this step ensures that.

## First component

At this point, if we run the app nothing will happen. We first need to tell our engine to **draw** the player. To do that, we’re going to use a component

**Components** are what we equip the entity with, in order to give it functionality. A set of components ultimately controls what an entity can do.


