# Day-In-The-Life-Of-A-Game-Designer
A short linear game I developed that contains 3 scenes to briefly explain how i go about my mornings on how I get to college. This project includes a dressup 2d minigame and dialogue from yours truly.

**Link to game**
https://blankcanvass.itch.io/day-in-the-life-of-a-game-designer

Patrycja Stawska

32630

A00032630@myTUDublin.ie

tu984

## what have i learned? ##
I've learnt through countless help and error how to navigate through the engine, how to fix errors and how to make beautiful scenery with interaction. While I wrote everything myself, Through lectures and tips from others. It has helped me develop my first complete godot game!

## what I am proud of ##
I'm most proud of the sprites and art I have made for the dialogue and the minigame. As an artist always what I make through my digital space and pen will be what im most prideful about.

# all assets made in aseprite # 

# Controls

W-A-S-D to move up, down, left, right
Move uo close to interactable areas such as people and doors to access what they offer.
right click on continue to move onto next bit of dialogue.

# Code examples

**dialogue trigger**

extends Node3D

@onready var dialogue_ui = get_tree().current_scene.get_node("dialogue_ui/canvas")
@onready var speaker_name: RichTextLabel = get_tree().current_scene.get_node("dialogue_ui/canvas/speaker_name")
@onready var dialogue_text: RichTextLabel = get_tree().current_scene.get_node("dialogue_ui/canvas/dialogue_text")
@onready var Player: CharacterBody3D = get_tree().current_scene.get_node("Player")

@export var dialogues: Array[String]
@export var speaker_names: Array[String]
@export var speaker: Node3D

var current_dialogue = -1
var started = false

func _ready() -> void:
	dialogue_ui.get_node("continue").connect("pressed", Callable(self, "continue_dialogue"))

func start_dialogue(body):
	if body == Player and !started:
		started = true
		Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)
		Player.get_node("Head").sensitivity = 0.0
		dialogue_ui.visible = true
		continue_dialogue()
		
func end_dialogue():
	Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)
	Player.get_node("Head").sensitivity = 0.0
	dialogue_ui.visible = false
		
func continue_dialogue():
	current_dialogue += 1
	if current_dialogue < dialogues.size():
		dialogue_text.text = dialogues[current_dialogue]
		speaker_name.text = speaker_names[current_dialogue]
	else:
		end_dialogue()

  ## player control ##
  
  extends CharacterBody3D
class_name Player

@export var sensitivity: float = 0.005
@export var movement_speed: float = 4.0
@export var jump_force: float = 3.5

@onready var head: Node3D = $"Head"
@onready var player_camera: Camera3D = $Head/Camera3D

func _ready():
	Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)

func _input(event: InputEvent) -> void:
	if event.is_action_pressed("ui_cancel"):
		Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)
	
	elif event is InputEventMouseMotion:
		rotate_y(-event.relative.x * sensitivity)
		player_camera.rotate_x(-event.relative.y * sensitivity)
		player_camera.rotation.x = clamp(player_camera.rotation.x, deg_to_rad(-90), deg_to_rad(90))

func _physics_process(delta: float) -> void:
	if not is_on_floor():
		velocity += get_gravity() * delta
	
	if Input.is_action_just_pressed("Jump"):
		if is_on_floor():
			velocity.y = jump_force
	
	var input_dir := Input.get_vector("Left", "Right", "Forward", "Backward")
	var direction = (head.transform.basis * transform.basis * Vector3(input_dir.x, 0, input_dir.y))
	if direction:
		velocity.x = direction.x * movement_speed
		velocity.z = direction.z * movement_speed
	else:
		velocity.x = move_toward(velocity.x, 0, movement_speed)
		velocity.z = move_toward(velocity.z, 0, movement_speed)
	
	move_and_slide()


## drag and drop ##

func _process(_delta: float) -> void:
	if dragging:
		position = get_global_mouse_position() - of

func _on_area_2d_input_event(_viewport: Node, event: InputEvent, _shape_idx: int) -> void:
	if event is InputEventMouseButton:
		if event.pressed:
			var parameters := PhysicsPointQueryParameters2D.new()
			parameters.position = get_global_mouse_position()
			parameters.collide_with_areas = true
			
			var result = get_world_2d().direct_space_state.intersect_point(parameters)
			var colliders = result.map(func(dict): return dict.collider)
			
			if colliders.size() > 0:
				colliders.sort_custom(func(c1, c2): return c1.z_index < c2.z_index)
				
				if colliders[-1] == area_2d:
					dragging = true
					of = get_global_mouse_position() - global_position
					#audio_stream_player.pitch_scale = 1.0
					#audio_stream_player.play()
		
		else:
			dragging = false
			
			var close_enough = abs(position.x - perfect_position.x) < position_forgiveness.x \
			and abs(position.y - perfect_position.y) < position_forgiveness.y
			
			if close_enough:
				position = perfect_position
				
				if not selected:
					Minigame.collect_clothes()
					selected = true
					
					if Minigame.clothes_counter != Minigame.total_clothes:
						pass
						#audio_stream_player.pitch_scale = 1.3

## minigame ##

extends Node2D

var clothes_counter = 0
var total_clothes = 3

func collect_clothes():
	clothes_counter += 1
	if clothes_counter == total_clothes:
		win_dressup_game()

func win_dressup_game():
	get_tree().change_scene_to_file("res://Scenes/Main.tscn")
	
func _ready():
	Input.mouse_mode = Input.MOUSE_MODE_VISIBLE

## patrycja npc ##

extends Node3D

@export var fade_obj: Node2D
@onready var area = $Area3D

func _ready():
	area.body_entered.connect(_on_body_entered)

func _on_body_entered(body):
	if body.name == "Player":
		start_transition()

func start_transition():
	var fade = get_tree().root.get_node("final/FadeLayer")
	fade_obj.fade_to_black()
	await get_tree().create_timer(1.0).timeout
	get_tree().change_scene_to_file("res://Scenes/END.tscn")

