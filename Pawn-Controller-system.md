Many games don't make a distinction between a class that just receives inputs and a class that handles them, coding everything into the same class, which in the long run may obfuscate the code making it harder to implement features such as local/online multiplayer or complex AI behaviors, and makes the new code more complex than it should be.

To prevent this issue, Equinox provides two base classes to make a distinction between a Controller and a Pawn, with a class that enables a communication layer between them.

In Equinox:
- A ControlContext must only store values to enable a communication layer between a Controller and a Pawn
- A Controller must only receive inputs and write information to the associated ControlContext
- A Pawn must only write and read from the associated ControlContext and react to its information accordingly

## Creating a custom ControlContext
Let's create a sample ControlContext for a 2D platformer:
1. Create a new script
2. In **Inherits**, choose the ControlContext class
3. Modify your new script

All of the given values must be written using the `@export` tag of GDScript. Let's write a few relevant values for our 2D platformer ControlContext:

```gdscript
class_name ControlContextSample
extends ControlContext

# Define your context variables using @export

@export var jumping : bool = false
@export var on_floor : bool = false
@export var direction_x : int = 0 # -1 = LEFT, 0 = NONE, 1 = RIGHT

```

## Creating a custom Controller
Now that we have our ControlContext ready, let's make a Controller for our player inputs:
1. Create a new script
2. In **Inherits**, choose the Controller class
3. Modify your new script

The relevant inputs received from our Controller must be written to our ControlContext so the associated Pawn can react to the given context:
```gdscript
@tool
class_name ControllerSample
extends Controller

@onready var sample_context : ControlContextSample = control_context as ControlContextSample

# Virtual function, called on ready.
# Override to add your behaviour.
func ready() -> void:
	pass
	
# Virtual function, called on the associated [member pawn].
# Override to add your behaviour.
func input(event: InputEvent) -> void:
	if(event.is_action_pressed("ui_accept")):
		if(sample_context.on_floor and !sample_context.jumping):
			sample_context.jumping = true
	
# Virtual function, called on the associated [member pawn].
# Override to add your behaviour.
func process(delta : float) -> void:
	if(Input.is_action_pressed("ui_left")):
		sample_context.direction_x = -1
	elif(Input.is_action_pressed("ui_right")):
		sample_context.direction_x = 1
	else:
		sample_context.direction_x = 0
	
# Virtual function, called on the associated [member pawn].
# Override to add your behaviour.
func physics_process(delta : float) -> void:
	pass

```
## Creating a custom Pawn
Now that we have a ControlContext and a Controller, we need a Pawn that handles all this information and reacts accordingly:
1. Create a new script
2. In **Inherits**, choose the Pawn2D or Pawn3D class (in this sample, Pawn2D)
3. Modify your new script

The Pawn in this example will be using a CharacterBody2D as a child node to move:
1. Create a new Scene
2. Select your custom Pawn as the root of the scene
3. Instance a node of type CharacterBody2D in your scene

Now that we have our Pawn scene ready, it's time to handle the inputs:

```gdscript
class_name PawnSample
extends Pawn2D

@export var speed : float = 50.0
@export var jump_force : float = 50.0

@onready var body : CharacterBody2D = $CharacterBody2D as CharacterBody2D
@onready var sample_context : ControlContextSample = (context as ControlContextSample)

# Virtual function. Called on ready.
# Override to add your behaviour.
func ready() -> void:
	pass

# Virtual function. Called on input.
# Override to add your behaviour.
func input(event: InputEvent) -> void:
	pass
	
# Virtual function. Called every frame.
# Override to add your behaviour.
func process(delta : float) -> void:
	pass
	
# Virtual function. Called every physics frame.
# Override to add your behaviour.
func physics_process(delta : float) -> void:
	sample_context.on_floor = body.is_on_floor()
	body.velocity.x = sample_context.direction_x * speed
	
	if(body.is_on_floor() and sample_context.jumping):
		body.velocity.y = -jump_force
	
	if(!body.is_on_floor()):
		body.velocity.y += 1.0
	
	if(body.velocity.y > 0):
		sample_context.jumping = false
	
	body.move_and_slide()

```

## Connecting our custom Controller, Pawn and ControlContext
Now that we have all our classes prepared, we have to connect them inside a scene:
1. Create a new Scene
2. Instance a node of the type of your custom Pawn
3. Instance a node of the type of your custom Controller
4. Select the instance of your Controller
5. Set the **Pawn** property as your previously instanced custom Pawn
6. In the **Control Context** property, instance a new ControlContext of the type of your custom ControlContext

After following these steps, you will have a fully functional 2D platform controller. While this whole tutorial could be condensed and implemented into a CharacterBody2D directly without making a separation between a Controller and a Pawn, making it this way now allows us to create a custom AIController that writes to an instance of our custom ControlContext, making the Pawn and ControlContext reusable for different Controllers.