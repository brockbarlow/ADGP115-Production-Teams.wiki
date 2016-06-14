Brock Barlow
ID #1113
Austin Morrell
ID #1110
Eugene Hochenedel
ID #1106
Will Mon
ID #1116
AIE CIP_CODE_11.0804
Assessment_07 ADGP115_Production Teams

I.0 Requirements Documentation
I.1: Description of the Problem
Name: Production Teams (ADGP115)
Problem Statement: Create a game while simulating a corporate developmen/production team.
Problem Specification: Students will form teams of three to four people. Each group will have one team leader who will manage the project and report to the team’s supervisor. Game must be made in Unity as a 3d game. The game must incorporate the predetermined theme made by the supervisors. Game must be versioned using git hub.

I.2: Input Information
Name: Keyboard Presses
Description: The keyboard keys will be used to move the player object, pause the game, exit the leaderboard scene.
Type: Keyboard Keys
Range of Acceptable Values: A, D, Left Arrow, Right Arrow, B, SPACEBAR, W, S, Up Arrow, Down Arrow

Name: Mouse Clicks
Description: The mouse buttons will be used to have the player attack
Type: Mouse Buttons
Range of Acceptable Values: Left mouse button

Name: GamePad/Xbox360Pad Inputs
Description: The controller buttons, joysticks will be used to have the player move and attack, pause the game, interact with ui elements.
Type: GamePad buttons and GamePad joy sticks
Range of Acceptable Values: Left stick, right stick, A button, B button

I.3: Output Information
Results that are expected from “Keyboard Presses”: The player should move counter-clockwise when the “A” or “Left Arrow” key is pressed and should move clockwise when the “D” or “Right Arrow” key is pressed. The player should move closer to the base when the “S” or “Down Arrow” key is pressed and should move farther from the base when the “W” or “Up Arrow” key is pressed. The game should pause when the “SPACEBAR” key is pressed. When at the leaderboard scene, the “B” key should return the user to the title scene.
Results that are expected from “Mouse Clicks”: The player should shoot a projectile when the left mouse button is clicked/held down.
Results that are expected from “GamePad/Xbox360Pad”: The player should move counter-clockwise/clockwise around the base and closer to/farther from the base using the “left stick”. The player should be able to interact with the ui button elements with the “right stick” and “A” button. The “right stick” will be used to select a ui button and the “A” button will confirm the selection. The player should shoot when the “A” button is pressed during the game. The “B” button will pause the game scene during play. The “B” button must be pressed once to pause and again to unpause. The “B” button will allow the player to leave the credits scene.

I.4: User Interface Information
The game scene will display five text elements in the upper left corner.In the upper left hand corner: the current wave, remaining enemies, amount of gold, base health and base armor will be displayed. When the game is paused, a text element will appear in the upper right corner letting the user the game is paused. After clearing a wave, five buttons and one new text element will appear. The first four buttons are upgrade buttons while the last one will start the next wave. The text element will display the cost of the upgrades.

The main/title scene will display the game’s title and five buttons: start game, view controls view leaderboard, view credits and exit game.

The win scene will display the two text elements and four buttons. The four buttons are restart game, view leaderboard, back to title and exit game.

The leaderboard scene will display various text elements and one button. Text elements will only be added when the user fails the game. The first number will display the position of the score and the second number will display the highest wave they got to. The button ui element will return the user to the title/main scene.

The gameover scene will display one text element and four buttons: a restart button, view leaderboard button, back to title button and exit game button.

The controls scene will display various text elements and one button. Text elements are title and game controls. The button will return the user to the main/title scene.

The credits scene will display one ui button and text image displaying who worked on what.

I.5: Code Descriptions
buttonFunctions.cs (created by Brock Barlow):
This script will give the main, controls, win, leaderboard, and gameover scene buttons function. The startGame() function will load the game scene when clicked. startGame() will also function as a restart game option. This button will be available on the main, win and gameover scenes. The viewBoard() function will load the leaderboard scene. This button will be available on the main, win and gameover scenes. The returnTitle() function will reload the main scene. This button will be available on the controls, leaderboard, win and gameover scenes. The viewControls() function will load the controls scene. This button will be available on the main scene. The exitGame() function will quit/end the game. This button will be available on the main, win and gameover scenes. Will not work if playing the webGL version. The viewCredits() function will load the credits scene.

SpawnMoveHorizontal.cs (created by Brock Barlow):
This script will give the enemy spawners horizontal movement. This script has two private bool variables: back and forth, both set to false. This script also has a custom Lerp function which will be used to create a new Vector3 position. When the spawners x position reaches/hits the set distance, the bool variables state will change from false to true (respectfully). When the bool variable state equals true and delta time is greater than zero, the spawners movement will move forward/backward at a set speed.

Base.cs (created by Austin Morrell):
Script made to be placed on a gameobject. This gives the base a HP value for health, an Armor value for how much armor it has,  and max values for both (max_HP, max_Armor). This script makes sure the Armor never becomes negative and the game ends when the HP value is less than or equal to zero.

Serializer.cs (created by Austin Morrell):
Script used for Xml serialization. This contains a directory related string variable path, and a list of floats Scores. It sets the path to a file in the current directory SaveData.xml and loads the file if it exists. Load will set the Scores list to the information from the SaveData.xml. Save will serialize the list Scores into the file SaveData.xml.

Leaderboard.cs (created by Austin Morrell):
Script used to run the Leaderboard scene. Has a list of floats Scores, a UI text element text, a Canvas Can, and a single float variable Distance. The distance is set to one. It loads the file SaveData.xml and shows the leaderboard. Load will set the Scores list to the information from the SaveData.xml. ShowLeaderboard instantiates a text to the Can for the first eight Scores at a Distance between each other.
 
Upgrades.cs (created by Austin Morrell):
This Script is used for the entire process of upgrading. The script has 4 floats cost and another 4 floats a - d. Each function other than None has a cost and a temporary cost that doubles every time it is called. The cost of each is displayed on to the canvas. Repair will increase the amount of HP the base has. Armor will increase the amount of Armor the base has (Note: Neither HP or Armor can go above there max and will not take away money if they are at max). Speed will increase the player’s movement speed by .5. Rate will decrease how long before the next time the player can fire (Note: Both speed and rate will be reset back to their original value after the next wave). None will start up the next wave.

ControllerRect.cs (created by Austin Morrell):
Script used for traversing the UI buttons with the controller. Takes in a list of UI Buttons. It also contains an integer Counter and a boolean Hold.  Counter is incremented up and down  when the right joystick is moved and will not move increment multiple times if held down. The script will highlight Button at index Counter and invoke the function on that button if the player presses A.

MovingImage.cs (created by Austin Morrell):
Script to be put on a gameobject; used for making a makeshift gif. It will take in the different frames of the gif as a list of sprites Image and a float Speed. It changes the sprite to the loop indexes of Image at a speed of Speed.

DestroyByTime.cs (created by Austin Morrell):
This script waits for half a second, then destroys the gameobject it is on.

GameController.cs (created by Austin Morrell):
This script does a lot so this will be long (To save time I will not go over every variable declared but rather all the functionality of the script). It controls all the UI elements, the enemy spawning, the waves, the upgrade reset, game over, winning, and saving. SpawnWaves is a coroutine that turns off all Upgrade menu buttons, spawns in all the enemies at the position of the spawners that are constantly moving, signals when it’s time to check if all the enemies are dead, and increases the amount of enemies for the next wave. Update will constantly update the informative UI elements and check if all the enemies are dead after they have all spawned. After all enemies have died it turns on all the upgrade UI elements, destroys any roaming projectiles left using a custom destroy function, and reset the player’s upgradeable stats back to normal (then stops). If at that time the player has reached wave six, they will win the game. YouWin sends the player to the win scene. GameOver adds the wave number the player is on to the list of Scores, sorts that list of scores backwards using a custom comparison function, tells the serializer to save the Scores, and send the player to the GameOver scene. DestroyAll is a custom function that takes in a list of GameObjects as a parameter and loops through that list destroying ever GameObject in that list. MySorter is a custom comparison function that takes in two floats ‘a’ and ‘b’. It returns -1 if  ‘a’ is greater than ‘b’, 1 if ‘a’ is less than ‘b’, and 0 in any other case.

DamageDespawn.cs (created by Eugene Hochenedel):
This script handles destroying connected objects and their interactions with other objects. The script has a private Base Objective, a private float set to 10.0f, Damage, and a public GameController GC.  It utilizes an OnTriggerEnter event that checks for a Collider col.  In the trigger event the scripts finds an object of type GameController and sets GC to it and an object of type Base for Objective, allowing access to the objects and their values.  The function then checks the tag of the col gameobject.  If the tag of the gameobject has a tag that’s being checked for then the function will execute the GC.PlaySound function and the built in Unity function Destroy, to destroy this gameobject. The function will proceed to access and check values of Objective if it is attached to the tagged gameobject, then decrementing selected values.

Credits.cs (created by William Montero):
Name: Credits()
Description:  Class ment to manage the oporations happens in the credit scene
 Moves camera down on start of the scene 
 creats a button that on click returns to main menu
 on specified time it will traverse to the main menu as well
 On the click on the B button on the controller it will also traverse to the main menu

Data Member
N/A

Class Attributes 
Name: GameObject camera;
Description: Sets the camera to a for reference 
Type: Public
Range: Camera

Name: int speed;
Description: Set the camera speed 
Type: Public
Range: Numeric value

Name: float waitTime;
Description: Time set for when the scene should transition to the next scene
Type: Public
Range: Numeric value

Name: string level;
Description: Name of the scene that will be transitioned to
Type: Public
Range: String

Class Operations 

Name: IEnumerator waitFor()
Description: Sets the parameter for the code routine
Visibility: Private 

Name: void OnGUI()
Description: Creates a button so the user has the option to return to the previous menu on click 
Visibility: Private 



EnemyAI.cs (created by William Montero):
Name: EnemyAI()
Description: Set The exact definition of what a enemy does. Set Enemy movement from spawn it travels through the set plain till it collides with the wall placed in the plane. Colliding with the wall triggers it attack event, allowing it to show right at the players defending tower.

Data Member
N/A

Class Attributes 
Name: Transform @base;
Description: Players Transformer Will be used to track the player's location 
Type: Private
Range: Vector3 

Name: GameObject 
Description: Instance so i can refer whether or not it has found the wall.
Type: Public 
Range: Gameobject (Class)

Name: AudioSorece sfx; 
Description: Reference to the audio source 
Type: Private
Range: Audio Clip

Name: float attackSpeed; 
Description: Sets the enemy speed sets to the player's location 
Type: Public 
Range: a Numeric Value 

Name: float time; 
Description: Time between projectile 
Type: Public 
Range: a Numeric Value 


Name: float timeCAp; 
Description: Time till next shot 
Type: Public 
Range: a Numeric Value

Class Operations 

Prototype: Void Start()
Description: At the start of the scene 
Visibility: Private

Prototype: void Update()
Description: Updates the game info after every frame 
Visibility: Private 

Prototype: Void OnTriggerEnter (collider)
Description: Check for collider that the object comes in contact with 
Visibility: Private

Name: void EnemyShot()
Description: Instantiate the projectile if it meet
If the time meets the time cap it creates another projectile
Visibility: Private 

Name: void Locate() 
Description: Looks for base unless it exists or the health is greater than 0
 Visibility: Private 

PauseScript.cs (created by William Montero):
Name: PauseScript()
Description: At Start of of the game the player has a chance to pause the game. Gets the input then sets the bool variable paused to true if false and false if true.
Base Class: N/A

Data Member
N/A

Class Attributes
Name: AudioSorce audio;
Description: Audio for when the game has been paused. Ment to reduce the game’s current song 
Type: Private AudioSorce 
Range of acceptable values: .var, .mp3 mp2 i think  

Name: Public Bool paused;
Description: Gets the input then sets the bool variable paused to true if false and false if true.
Type: public Bool
Range of acceptable values: True or False

Name: Public Canvas canvas 
Description: Refers to the canvas that has been pasted in the highircy 
Type: public Canvas 
Range of acceptable values: Canvas only :P

Class Operations 
Prototype: Void Start()
Description: At the start of the scene 
Visibility: Private

Prototype: void Update()
Description: Updates the game info after every frame 
Visibility: Private 

Prototype: Void Paused()
Description: When paused the audio is set .05f  timeScale is set to 0; canvas is set off 
Once Spaced is pressed again the game set variables revert back to their previous values.
Visibility: Private  

PlayerMovement.cs (created by Eugene Hochenedel):
This script is used to encompass the majority of controls the player has at their disposal.  It has five public floats MoveVelocity, newVelocity, projectileVelocity, projectileRate, & newRate, one private float nextProjectile, a private Base Defend, a private GameObject Ship, and a private GameController GC.  The function FireProjectile takes no inputs and is used to instantiate a gameobject with a position and rotation relative to the player, executes the GC.PlaySound function, and adds a force to the rigidbody of the instantiated gameobject, using projectileVelocity to determine the Vector3 Force.
The Start function finds both the GameController  and the Base objects, sets Ship to an object with the name of ShipGRP, newVelocity and newRate to 1.0f as base/default values.  It also has the MoveVelocity equal to newVelocity and projectileRate to newRate.
The script then checks the value of projectileRate to limit it’s value to not surpas a specified value.  It creates two new floats, Movement which takes input from the Horizontal axis multiplied by MoveVelocity, and adjustDistance which takes input from the Vertical axis multiplied by MoveVelocity too.  nextProjectile gets set to be incrementing by Time.deltaTime. The script then begins checking that Time.deltaTime doesn’t equal 0 and that GC.Doit is true too.  It then executes the Unity function transform.RotateAround to where the player will move around the base’s Y-Axis with a speed of Movement multiplied by four.  Next is a Vector3 radialMotion which is the transform.localRotation multiplied by a new Vector3 with the values of adjustDistance, 0, 0. And a CharacterController distanceControl which gets the gameobject’s CharacterController component.
The next check is for both the value of input on the Vertical axis and the distance between the gameobject and the Defend.  The script then executes the function Move with radialMotion as the input.
The next check is for input from Fire1 and if the nextProjectile value is greater than that of projectileRate. If these both return as valid then the value of nextProjectile is reset to 0 and the FireProjectile function is executed. The next two checks look at the value of input from the horizontal axis and if the Ship.transform.rotation.y is greater than or less than a specified value before rotating it’s localRotation by 180 degrees respectively.

ProjectileDespawn.cs (created by Eugene Hochenedel):
This script handles destroying the connected object and its interactions with other objects. The script has two private floats projectileTime and enemyDrop, and a private GameController GC. In the update projectileTime is incremented by Time.deltaTime before checking if projectileTime is greater than or equal to a specified value. If that check returns a valid then the script will destroy the gameobject.
This script also utilizes an OnTriggerEnter event that checks for a Collider col.  In the trigger event the script finds an object of the GameController type and sets GC to it.  It then checks the tag of the col gameobject.  If the tag is one being looked for then the GC.PlaySound function is executed, both the gameobject and the col gameobject are then destroyed. Depending on the tag GC.Gold will then be incremented by a value set to enemyDrop and a GameObject explosion will be instantiated at the position of the col gameobject.

SpawnMoverVertical.cs (created by Eugene Hochenedel):
This script handles the movement of objects along the vertical axis.  The script has one private boolean set to false, leave.  It utilizes the project leader’s custom function Lerp to determine the movement speed of the spawners.  When the Z-Coordinate of the spawners reach a set value, the state of leave is changed to true or false.  When Time.deltaTime is greater than 0, the script will check the state of leave and executes the lerp function with two different sets of values depending on the state of leave.  The function will then begin to add the values to the transform.position of the spawner to increment the new Z-Coordinate each frame.

II.0 Design Documentation
II.1: Diagrams
General Design of Game:

https://docs.google.com/drawings/d/1ndlY4IagQFAqLnm0qrkq3YU0XTgs2h3vMRR3U3YpLVc/edit

Game Scene HUD Design:
https://docs.google.com/drawings/d/1Tkhq_AOkuk_Ilo9Lrg9nJ4UjmKXznfthlDc2J_u_P2Q/edit

Collision Wall Setup:
https://docs.google.com/drawings/d/1noRMsg0fMi3PQo3jhjP8CKRO8k_HZYkGVlds5DtW8_E/edit

Title/Main Scene Setup:
https://docs.google.com/drawings/d/1MpoEFbGow4NqMTlO-GZmTPwtLfTmxlg54_1x9rFOWfc/edit

Controls scene setup:
https://docs.google.com/drawings/d/11cUx_8ZCvYddKtfC-eRD1nCjUwNsG0a63tWfyxOJKvc/edit

Win scene setup:
https://docs.google.com/drawings/d/194aXmr7wLAflZgixSQE8eWzc-cQyprf9Gr9qqgyCjj4/edit

Leaderboard scene setup:
https://docs.google.com/drawings/d/1d6OyaL4vSq3AEiwgbKMYrYMw561HR3QI6V7cuqGrnjY/edit

Credits scene setup:
https://docs.google.com/drawings/d/1jSuHVQ_8MztVCt0b9VXeb5sgcYtb-OsYC-DR_1szZrc/edit

Gameover scene setup:
https://docs.google.com/drawings/d/1u0LODuYVc_IcuNYxitFo9uqb2BaGEzGjsdPW1eVuDS8/edit

III.0 Implementation Documentation
*(see “Scoure Code” section)*

VI.0 Verification & Validation Documentation
VI.1: Test Data
Test #1 - Test pause feature: This feature should pause all actions in the game scene.

Test #2 - Test player movement: The player should have the ability to move clockwise and countclockwise around the base. The player should also have the ability to move closer to and farther away from the base.

Test #3 - Test enemy spawners: The enemy spawners should move and spawn enemies during game play.

Test #4 - Test enemy movement: When the enemy spawns into the game, they should move towards the base. Once they get close enough to the base, they should stop and begin firing at the base.

Test #5 - Test player fire: The player should be able to fire projectiles during play.

Test #6 - Test ui button elements: The various ui buttons should perform their predetermined actions when clicked on with the mouse and activated with the a button on the gamepad setup.

Test #7 - Test enemy death: When the players projectile hits an enemy, they should be destroyed.

Test #8 - Test base damage and death: The base should lose armor and health points when the enemies projectiles hit it. The base should be destroyed once the health amount hits zero.

Test #9 - Test player and base upgrades: After defeating all enemies during a wave, the upgrades menu should appear. The player should be able to send gold on base and player upgrades. When a new wave begins all player stats should be reset. The “Go to next wave” button should start the next wave.

VI.2: Test Results
Test #1 - Test pause feature: When the game is paused, enemies and enemy projectiles will freeze. Enemy spawners will continue to move. If using the mouse and keyboard setup, the player will freeze when not moving. If the player is moving and pauses the game they will continuously move around the base. During this bug, they will be able to shoot one projectile. If using the Xbox 360 gamepad setup, the player can freely move while the game is paused. During this pause state, the player can shoot one projectile.

Test #1 - Test pause feature UPDATE: All game objects will freeze when the game is paused. All bugs that have occurred in past builds have been fixed.

Test #2 - Test player movement: The player can move both clockwise and counterclockwise around the base. The player can move farther away from the base. The player can move closer to the base.

Test #3 - Test enemy spawners: The enemy spawners will move during game play. When the game is paused, they will stop moving. The enemy spawners will spawn enemies into the game. When paused, the enemy spawners will not spawn enemies.

Test #4 - Test enemy movement: Enemies will move towards the base once they spawn in. Enemies will stop when near the base. When enemies stop, they will begin firing at the base.

Test #5 - Test player fire: During game play, the player can shoot projectile using both control setups.

Test #6 - Test ui button elements: When using the mouse and keyboard setup, the ui buttons will highlight when the mouse pointer goes over them and will perform their action when clicked. When using the xbox 360 gamepad setup, the ui buttons will highlight when selected with the right stick and will perform their action when activated with the a button. 

Test #7 - Test enemy death: Enemies will be destroyed once the players projectile collides with them.

Test #8 - Test base damage and death: When enemy projectiles hit the base, the armor amount and health amount will decrease. When the base’s health amount hits zero, the base will be destroyed.

Test #9 - Test player and base upgrades: Once all enemies during a wave are dead, the upgrades menu will appear. The player is able to send gold on base and player upgrades. The player’s stats are reset back to normal. The “Go to next wave” button will start the next wave.

VI.3: Operating Directions
Method #1 - Web Browser Version:
Go to http://brockbarlow.github.io/ADGP115-Production-Teams/ and wait for the game to load. Once loaded, the game can be played. The game is controlled by using the mouse and keyboard. The game can be controlled with an xbox 360 gamepad as well. For mouse and keyboard controls, the mouse will be used to fire projectiles from the player character and select/confirm ui element choices. The keyboard will be used to move the player character, exit the leaderboard screen and pause the game. For xbox 360 gamepad controls, the left stick will move the player. The right stick will select various ui options. The B button will pause the game. The A button will confirm the ui choice and fire projectiles from the player character.
Range of Acceptable Inputs (Mouse & Keyboard):
W, S, Up arrow, Down arrow - Move the player closer to/farther from the base
A, D, Left arrow, Right arrow - Move the player clockwise/counter-clockwise
SpaceBar - Pause game during play
B - Exit/leave the leaderboard screen
Left Mouse Button/Click - Fire projectiles and confirm ui element choices
Range of Acceptable Inputs (Xbox 360 Gamepad):
Left Stick - Move the player closer to/farther from the base and move the player clockwise/counter-clockwise
Right Stick - Select/Move to next interactive ui element
B Button - Pause game during play, leaves the credits scene
A Button - Fire projectiles and confirm ui element choices

VI.4: Bug Reports
Bug #1 - Movement when paused (Mouse & Keyboard): FIXED
When the game is paused while the player is moving, the player will continue to move. While in this continuous movement, the player can shoot one projectile. 

Bug #2 - Movement when paused (Xbox 360 gamepad): FIXED
When the game is paused, the player has the ability to move as if the game was never paused. The player can shoot one projectile while in the pause state.
