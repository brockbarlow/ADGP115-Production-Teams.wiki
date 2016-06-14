The following code is in the “Base.cs” script: (created by Austin Morrell)
////////////////////////////////////////////////////////////////
//Austin Morrell//
//May 31 2016//
//ADGP-115 Production Teams//
///////////////////////////////////////////////////////////////

using UnityEngine;
using System.Collections;

public class Base : MonoBehaviour
{

    // The max amount of HP the base can have.
    public float max_HP;
    // The amount of HP the base has.
    public float HP;
    // The max amount of Armor the base can have.
    public float max_Armor;
    // The amount of armor the base has.
    public float Armor;
    // The GameController.
    public GameController GC;
    // Stops the check for losing
    private bool Stop;


    // This is used for initialization.

    void Start()
    {

        GC = FindObjectOfType<GameController>();
        max_HP = 300;
        max_Armor = 200;
        HP = max_HP;
        Armor = max_Armor;
        Stop = false;
    }

    // Is called every frame.
    void Update()
    {
        // Makes sure armor can never be negative.
        if (Armor <= 0)
        {
            Armor = 0;
        }

        // If the base has no HP left you lose.
        if (HP <= 0 && Stop == false)
        {
            HP = 0;
            GameObject explosion = (GameObject)Instantiate(Resources.Load("Explosion", typeof(GameObject)));
            explosion.transform.position = transform.position;
            Destroy(gameObject.GetComponent<MeshRenderer>());
            StartCoroutine(Wait(2));
            Stop = true;
        }
    }

    private IEnumerator Wait(float a)
    {
        yield return new WaitForSeconds(a);
        GC.GameOver();
    }
}

The following code is in the “buttonFunctions.cs” script: (created by Brock Barlow)
using UnityEngine;
using UnityEngine.SceneManagement;

//script created by Brock Barlow
//this script will give buttons things to do when clicked.;

public class buttonFunctions : MonoBehaviour {

	public void startGame() //this function is used to load the game scene.
    {                       //this function will also be used for the restart button.
        SceneManager.LoadScene("Game");
    }

    public void viewBoard() //this function is used to load the leaderboard scene.
    {
        SceneManager.LoadScene("Leaderboard");
    }

    public void returnTitle() //this function will reload the main/title scene.
    {
        SceneManager.LoadScene("Main");
    }

    public void viewControls() //this function will load the controls scene.
    {
        SceneManager.LoadScene("Controls");
    }

    public void viewCredits() //this function will load the Credits scene.
    {
        SceneManager.LoadScene("Credits");
    }

    public void exitGame() //this function is used to exit the game (will only work when built as an exe)
    {
        Application.Quit();
    }
}

The following code is in the “ControllerRect.cs” script: (created by Austin Morrell)
////////////////////////////////////////////////////////////////
//Austin Morrell//
//May 31 2016//
//ADGP-115 Production Teams//
///////////////////////////////////////////////////////////////

using UnityEngine;
using System.Collections;
using UnityEngine.UI;

public class ControllerRect : MonoBehaviour {

    // All the buttons traversable in the scene.
    [SerializeField]
    private GameObject[] Buttons;
    // Just a number used for counting. :]
    [SerializeField]
    private int Counter;
    // Stops if the player is holding down the input.
    private bool Hold;

    // This is used for initialization.
    void Start ()
    {
        Counter = 0;
	}

	void Update ()
    {
        // Incraments the Counter when the player presses up or down.
	    if (Input.GetAxis("RightJoystickY") != 0 && Hold)
        {
            //-----------------------------------------------
            if (Input.GetAxis("RightJoystickY") > 0)
            {
                Counter--;
            }
            else
            {
                Counter++;
            }
            if (Counter > (Buttons.Length - 1)) { Counter = 0; }
            if (Counter < 0) { Counter = (Buttons.Length - 1); }
            // -----------------------------------------------

            // Sets hold to false, implying the player is holding the stick down.
            Hold = false;
            // Shows the currently selected button.
            Buttons[Counter].GetComponent<Button>().Select();
        }

        // Returns the hold to true when the player stops holding the joystick down.
        if (Input.GetAxis("RightJoystickY") == 0)
        {
            Hold = true;
        }

        // Presses the currently selected button.
        if (Input.GetButtonDown("A"))
        {
			Buttons[Counter].GetComponent<Button>().Select();
        }
	}
}

The following code is in the “Credits.cs” script: (created by William Montero)
using UnityEngine;
using System.Collections;
/// Creater: William Montero
public class Credits : MonoBehaviour {
    //Sets the camera to a for reference 
    public GameObject camera;
    //Set the camera speed 
    public int speed = 1;
    //Time set for when the scene should transition to the next scene
    public float waitTime = 20;
    //Public refrence to what 
    public string level;

	// Update is called once per frame
    //On Update the the cam will travel throught the scene until Code routin accures
	void Update () {
        camera.transform.Translate(Vector3.down * Time.deltaTime * speed);
        StartCoroutine(waitFor());
        if (Input.GetAxisRaw("B") != 0)
            Application.LoadLevel(level); 

    }
    //Sets the pera,eter for the code routin
    IEnumerator waitFor() {
        yield return new WaitForSeconds(waitTime);
        Application.LoadLevel(level);
    }
    // Creats a a button so the user has the option to return to the previose menu on click 
    void OnGUI() {
        if (GUI.Button(new Rect(15, 15, 100, 50), "(B)ack"))
            Application.LoadLevel(level);
            }  
}

The following code is in the “DamageDespawn.cs” script: (created by Eugene Hochenedel)
///////////////
//Created by Eugene Hochenedel
//
//////////////
using UnityEngine;
using System.Collections;

//This script is used for despawning the connected object
//It performs trigger checks to destroy it and decrement values associated with the Base class

public class DamageDespawn : MonoBehaviour
{
	//Accesses the Base and creates an object from it
	Base Objective;
	//Accesses an object with the GameController script attached to it
	public GameController GC;
	//An arbitrary value that's used for certain triggers
	float damage = 10.0f;

	//Called when the object's collider trigger enters another collider 
	void OnTriggerEnter(Collider col)
	{
		GC = FindObjectOfType<GameController>();
		//Allows for access to all values in the the Base.cs script
		Objective = FindObjectOfType<Base>();
		//Checks the tag of the object the Collider is attached to
		if (col.gameObject.tag == "Base")
		{
			GC.PlaySound(1, 0.8f, 1);
			//Destroys this instance of the object
			Destroy(gameObject);
			
			//Checks if the value of Armor on the Base class is greater than zero
			if (Objective.Armor > 0)
			{
				//Decrements the value of Armor by the damage value
				Objective.Armor -= damage;
				Objective.HP -= 1;
			}

			//Checks if the Armor value is less than or equal to zero
			else if (Objective.Armor <= 0 && Objective.HP > 0)
			{
				//Decrements the value of HP by damage
				Objective.HP -= damage;
			}
		}

		//Checks if the Collider is attached to a gameobject with the player tag
		else if (col.gameObject.tag == "Player")
		{
			Destroy(gameObject);
		}
	}
}

The following code is in the “DestroyByTime.cs” script: (created by Austin Morrell)
////////////////////////////////////////////////////////////////
//Austin Morrell//
//May 31 2016//
//ADGP-115 Production Teams//
///////////////////////////////////////////////////////////////

using UnityEngine;
using System.Collections;

public class DestroyByTime : MonoBehaviour {

    void Start()
    {
        // Wait for half a second.....Kill myself
        Destroy(gameObject, 2f);
    }
}

The following code is in the “EnemyAI.cs” script: (created by William Montero)
using UnityEngine;
using System.Collections;
/// <summary>
/// Creater: William Montero
/// EnemyAI is a class made for the enemies movement 
/// It makes a few checks 
/// if base exists
/// if if the base hp is greater then 0 
/// Enemy well taht travel to said location 
/// </summary>
public class EnemyAI : MonoBehaviour
{

    // Players Transformer Will be used to track the players location 
    Transform @base;
    //Instance so i can reffer wether or not it has found the wall.
    public GameObject Prefab;
    //Refrence to the audio sorce 
    AudioSource sfx;
    //Sets the enemy speed sets to the players location 
	public float attackSpeed;
    //Time between projectile  
    public float time;
    //Time till next shot 
    private float timeCap;
    
    //Referres to the games naviagtion mesh 
    //GameObject wall;
    NavMeshAgent navMash;

    // Use this for initialization
    //Set Refrences
    void Start()
    {
        @base = GameObject.FindGameObjectWithTag("Base").transform;

        navMash = GetComponent<NavMeshAgent>();

        sfx = GetComponent<AudioSource>();

    }

    // Update is called once per frame
    void Update()
    {
        Locate();

		timeCap += Time.deltaTime;
		if (navMash.enabled == false && timeCap > time)
		{
			//timeCap = Time.time + time;
			timeCap = 0;
            sfx.Play(); 
			EnemyShot();
            
		}
		//Debug.Log("Time " + timeCap);
	}

    // Looks for base unless it exists or the health is greater then 0
    void Locate()
    {
		if (@base != null && navMash.enabled == true)
		{
			if (@base.GetComponent<Base>().HP > 0)
			{
				navMash.SetDestination(@base.position);
			}
		}
    }
    // Check for collider that the object comes in contact with 
    void OnTriggerEnter(Collider collision)
    {
		if (collision.gameObject.tag == "Wall" || collision.gameObject.tag == "Enemy")
		{
			navMash.enabled = false;
			gameObject.GetComponent<Rigidbody>().constraints = RigidbodyConstraints.FreezeAll;
		}
    }

    //Instantiate the projectile if it meet
    //If the time meets the time cap it creats another projectile
	//
    void EnemyShot()
    {
		//Creats a new object instance from a prefab
		GameObject enemyProjectile = Instantiate(Prefab);
		//Creates a Vector3 for the direction of a force vector
		Vector3 Targeting = (@base.position - transform.position).normalized;
		//
		enemyProjectile.transform.position = transform.position + transform.forward;
		//
		enemyProjectile.transform.localRotation = transform.rotation;
		//
		enemyProjectile.transform.Rotate(90, transform.rotation.x, transform.rotation.y);
		//
		enemyProjectile.GetComponent<Rigidbody>().AddForce(Targeting * attackSpeed, ForceMode.Force);
	}
}

The following code is in the “GameController.cs” script: (created by Austin Morrell)
////////////////////////////////////////////////////////////////
//Austin Morrell//
//May 31 2016//
//ADGP-115 Production Teams//
///////////////////////////////////////////////////////////////

using UnityEngine;
using System.Collections;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class GameController : MonoBehaviour {

    // This is a list of empty gameObjects that have a transform. Used for spawn positions.
    [SerializeField]
    private GameObject[] spawnPoints;

    // This is the Enemy Prefab.
    [SerializeField]
    private GameObject EnemyPre;

    // Use for the Leaderboard Serializing.
    [SerializeField]
    private GameObject Leader;

    // Use for playing audio.
    [SerializeField]
    private AudioClip[] listOfAudio;

    private AudioSource SFX;

    // This is the number of enemies that will be spawned.
    private float numbEnemies;
    // This is the amount of time between each enemy being spawned.
    private float spawnWait;
    // This is the amount of Gold the Player has.
    public float Gold;
    // This is the wave the Player is on.
    private float numbWaves;

    // Show I spawn the next wave?
    public bool spawnWave;
    // Checks to do something.
    public bool Doit;
    // Checks if we are ready to start checking.
    private bool Ready;

    // The UI text for the wave.
    [SerializeField]
    private Text waveText;
    // The UI text for the gold.
    [SerializeField]
    private Text goldText;
    // The UI text for Base HP.
    [SerializeField]
    private Text baseHPText;
    // The UI text for Base Armor.
    [SerializeField]
    private Text baseArmorText;
    // The UI text for the amount of current enemies.
    [SerializeField]
    private Text numbEnemiesText;

    // These are the power-up buttons.
    [SerializeField]
    private GameObject UIButton1;
    [SerializeField]
    private GameObject UIButton2;
    [SerializeField]
    private GameObject UIButton3;
    [SerializeField]
    private GameObject UIButton4;
    [SerializeField]
    private GameObject SkipButton;
    [SerializeField]
    private GameObject upgrades;
    [SerializeField]
    private GameObject ControllerSelect;
    [SerializeField]
    private GameObject TheBase;

    // This is used for initialization.
    void Start ()
    {
        spawnWait = 1;
        numbEnemies = 5;
        numbWaves = 0;
        Gold = 0;

        spawnWave = true;
        Doit = true;
        Ready = false;

        TurnUIOff();

        SFX = GetComponent<AudioSource>();

        StartCoroutine(SpawnWaves());
	}
	
	void Update ()
    {
        waveText.text = "Wave: " + numbWaves;
        goldText.text = "Gold: " + Gold;
        baseHPText.text = "HP: " + TheBase.GetComponent<Base>().HP;
        baseArmorText.text = "Armor: " + TheBase.GetComponent<Base>().Armor;
        numbEnemiesText.text = "Enemies Remaining: " + GameObject.FindGameObjectsWithTag("Enemy").Length;



        if (GameObject.FindGameObjectsWithTag("Enemy").Length <= 0 && Doit && Ready)
        {
            TurnUIOn();
            GameObject.Find("upgrades").GetComponent<Upgrades>().Active = true;
            GameObject.FindGameObjectWithTag("Player").GetComponent<PlayerMovement>().MoveVelocity = GameObject.FindGameObjectWithTag("Player").GetComponent<PlayerMovement>().newVelocity;
            GameObject.FindGameObjectWithTag("Player").GetComponent<PlayerMovement>().projectileRate = GameObject.FindGameObjectWithTag("Player").GetComponent<PlayerMovement>().newRate;
            DestroyAll(GameObject.FindGameObjectsWithTag("Projectile"));
            Doit = false;
            Ready = false;
            if (numbWaves == 6)
            {
                TurnUIOff();
                StartCoroutine(Wait(2));
            }
        }
    }

    // This couroutine will spawn the enemies in the game.
    public IEnumerator SpawnWaves()
    {
        // Spawn the wave.
            while (spawnWave)
            {
                int g = 0;
                TurnUIOff();
            // Increase the wave count.
            numbWaves++;

            for (int i = 0; i < numbEnemies; i++)
                {
                    Vector3 spawnPosition = spawnPoints[g].transform.position;
                    Quaternion spawnRotation = Quaternion.identity;
                    Instantiate(EnemyPre, spawnPosition, spawnRotation);
                    g++;
                    if (g >= spawnPoints.Length)
                    {
                         g = 0;
                    }
                    yield return new WaitForSeconds(spawnWait);
                }
                // We are now ready to start checking if the enemies are dead.
                Ready = true;
                // Increase the number of enemies next wave.
                numbEnemies *= 1.5f;
                Mathf.Round(numbEnemies);
                // Pause the couroutine.
                spawnWave = false;
            }
    }

    private void TurnUIOff()
    {
        UIButton1.SetActive(false);
        UIButton2.SetActive(false);
        UIButton3.SetActive(false);
        UIButton4.SetActive(false);
        SkipButton.SetActive(false);
        ControllerSelect.SetActive(false);
        upgrades.SetActive(false);
    }

    private void TurnUIOn()
    {
        UIButton1.SetActive(true);
        UIButton2.SetActive(true);
        UIButton3.SetActive(true);
        UIButton4.SetActive(true);
        SkipButton.SetActive(true);
        ControllerSelect.SetActive(true);
        upgrades.SetActive(true);
    }

    public void GameOver()
    {
        Leader.GetComponent<Serializer>().Scores.Add(numbWaves);
        Leader.GetComponent<Serializer>().Scores.Sort(MySorter);
        Leader.GetComponent<Serializer>().Save();
        SceneManager.LoadScene("GameOver");
    }

    public void YouWin()
    {
        SceneManager.LoadScene("Win");
    }

    public int MySorter(float a, float b)
    {
        if (a > b)
            return -1;
        else if(a < b)
            return 1;

        return 0;
    }

    void DestroyAll(GameObject[] a)
    {
        foreach(GameObject b in a)
        {
            Destroy(b);
        }   
    }

    public void PlaySound(int a, float audioLevels, float audioPitch)
    {
		SFX.pitch = audioPitch;
        SFX.PlayOneShot(listOfAudio[a], audioLevels);
    }

    private IEnumerator Wait(float a)
    {
        yield return new WaitForSeconds(a);
        YouWin();
    }
}

The following code is in the “Leaderboard.cs” script: (created by Austin Morrell)
using UnityEngine;
using System.Collections;
using System.Xml.Serialization;
////////////////////////////////////////////////////////////////
//Austin Morrell//
//May 31 2016//
//ADGP-115 Production Teams//
///////////////////////////////////////////////////////////////

using System.Collections.Generic;
using System.IO;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

public class Leaderboard : MonoBehaviour {

    // This is the list of scores to be displayed.
    private List<float> Scores;
    // This is the UI element I will use for displaying.
    [SerializeField]
    private Text text;
    // This is the canvas I will display UI elements on.
    [SerializeField]
    private Canvas Can;
    // This is the distance I will separate the UI elements by.
    private float Distance;

    // This is used for initialization.
    void Start ()
    {
        // I set the distance to an interger of 1.
        Distance = 1;
        // I load from the SaveData.xml.
        Load();
        // And then display that information.
        ShowLeaderboard();
	}

    void Update ()
    {
        // Will return the user to the main menu after pressing B.
        if (Input.GetKeyDown("b") || Input.GetButtonDown("B"))
        {
            SceneManager.LoadScene("Main");
        }
    }

    // This sets the list of scores equal to the list of scores in the SaveData.xml file.
    void Load()
    {
        var serializer = new XmlSerializer(typeof(List<float>));
        var stream = new FileStream(System.Environment.CurrentDirectory + "\\SaveData.xml", FileMode.Open);
        Scores = serializer.Deserialize(stream) as List<float>;
        stream.Close();
    }

    void ShowLeaderboard()
    {
        // Continues for as long as the list Scores is OR until 8 have been displayed.
        for (int i = 0; i < Scores.Count && i < 8; i++)
        {
            // Makes sure it doesn't display any more than 8 scores.
            if (i == Scores.Count || i > 8)
            {
                break;
            }

            // Instantiates a Score's UI element.
            Text UIElement = Instantiate(text, text.transform.position, text.transform.rotation) as Text;
            // Parent the UI element to the canvas.
            UIElement.transform.SetParent(Can.transform);
            // Changes the position of the UI element on the canvas.
            UIElement.transform.position = new Vector3(UIElement.transform.position.x, UIElement.transform.position.y - 60 * Distance, UIElement.transform.position.z);
            // Changes what the UI element's text says to the score.
            UIElement.text = (i + 1) + ".     " + Scores[i];
            // Increases the distance between the UI element and the next one.
            Distance++;
        }
    }
}

The following code is in the “MovingImage.cs” script: (created by Austin Morrell)
////////////////////////////////////////////////////////////////
//Austin Morrell//
//May 31 2016//
//ADGP-115 Production Teams//
///////////////////////////////////////////////////////////////

using UnityEngine;
using System.Collections;

public class MovingImage : MonoBehaviour {

    // A list of 2d images in the sprite format.
    [SerializeField]
    private Sprite[] Image;
    // The speed the Images are looped at.
    [SerializeField]
    private float Speed;
    private float Count = 0;
    private int i = 0;
	
    // Loops through all the Images in the Image list at a speed.
	void Update ()
    {
	    if (Count % Speed == 0)
        {
            gameObject.GetComponent<SpriteRenderer>().sprite = Image[i];
            i++;
            if (i > (Image.Length - 1))
            {
                i = 0;
            }
        }
        Count++;
	}
}

The following code is in the “PauseScript.cs” script: (created by William Montero)
using UnityEngine;
using UnityEngine.UI;
using System.Collections;
//Script Inspired by Andrew Millers Code
/// <summary>
/// Creater: William Montero
/// Class is ment to have a control on the games pause settings in the game scene
/// </summary>
public class PauseScript : MonoBehaviour {
    //Audio for when the game has been PAUSED
    AudioSource audio;


    //Bool variable that keeps track weather the game has benn paused or not 
    public bool paused;
    //Container for the "Pause" text 
    public Text pauseText;
    //Referes to the canvas that the pase statement will be placed at
    public Canvas canvas; 
	// Use this for initialization
	void Start () {
        //At Start paused will be disabled 
        paused = false;
        //
        audio = GetComponent<AudioSource>();
        //Set the refrence to canvas at the start of the game 
        canvas = canvas.GetComponent<Canvas>();
	}
	
	// Update is called once per frame
	void Update () {
        PausedClicked();
        Paused();
	}
    void PausedClicked() {
        //Sets the Conditions for when the space bar has been preesed down
        if (Input.GetKeyDown(KeyCode.Space) || Input.GetButtonDown("B")) {
            //Set the bool oppisite to what the curret stat
            paused = !paused;
            //Set the text on the UI
            pauseText.text = "PAUSED";
        }
    }
    void Paused() {
        //Check if the paused button has been pressed 
        if (paused) {
            //Enables the canvas to appear on the screen
            canvas.enabled = true;
            //Pauses the in game time 
            Time.timeScale = 0;
            //Set Game Main Audio Sond to 0.05f
            audio.volume = 0.05f;
        }
        //Check if the paused button 
        if (!paused) {
            //Set the Conves with a clear text
            pauseText.text = "";
            //Relinquishes time to normal state
            Time.timeScale = 1;
            //Disables the Convase that pauses the game
            canvas.enabled = false;
            //Sets Curret Game Audio to 0.4f
            audio.volume = 0.4f;
        }
    }
}

The following code is in the “PlayerMovement.cs” script: (created by Eugene Hochenedel)
///////////////
//Created by Eugene Hochenedel
//
//////////////
using UnityEngine;
using System.Collections;
using UnityEngine.EventSystems;

public class PlayerMovement : MonoBehaviour
{
	//The speed at which the player will move
	public float MoveVelocity;
	//A constant value that's used as the base speed for the player to move
	public float newVelocity;
	//The speed of projectiles that the player instantiates
	public float projectileVelocity;
	//A value that determines the amount of time in between each projectile
	public float projectileRate;
	//A constant value that's used as the base time in between each projectile
	public float newRate;
	//A changing value that will be used to check if a projectile can be instantiated
	private float nextProjectile;
	//Accesses the Base class
	Base Defend;
	//Used for accessing a child of this game object
	GameObject Ship;
	//Provides access to the Game Controller script
	GameController GC;

	//Function that's used to instantiate a projectile object with a velocity 
	void FireProjectile()
	{
		//Instantiates a game object by loading a prefab located in the Resources folder
GameObject playerProjectile = (GameObject)Instantiate(Resources.Load("Projectile", typeof(GameObject)));
		
		//Performs the PlaySound function from the GameController script on instantiation
		GC.PlaySound(2, 0.45f, 1.5f);
		//Accesses the rigidbody of the gameobject
		Rigidbody rbShot = FindObjectOfType<Rigidbody>();
		//Places the new game object relative to the player object
		playerProjectile.transform.position = transform.position + transform.right;
		//Rotates the spawned projectile with the player object's movement.
		playerProjectile.transform.localRotation = transform.rotation;
		//Rotates the spawned object an additional ninety degrees on the Y-Axis
		playerProjectile.transform.Rotate(transform.rotation.z, transform.rotation.x, 90);
		//Applies a force to the game object that changes the magnitude and direction
		rbShot.AddForce(transform.right * projectileVelocity, ForceMode.Force);
	}

	void Start()
	{
		GC = FindObjectOfType<GameController>();
		newVelocity = 1.0f;
		newRate = 1.0f;
		MoveVelocity = newVelocity;
		projectileRate = newRate;
		Defend = FindObjectOfType<Base>();
		Ship = GameObject.Find("ShipGRP");
	}

	// Update is called once per frame
	void Update()
	{
		//Limits the projectile rate
		if (projectileRate < 0.2)
		{
			projectileRate = 0.0625f;
		}

//Allows for movement of the Player gameObject using 'A' & 'D' or the 'left' & 'right' arrow keys
		float Movement = Input.GetAxis("Horizontal") * MoveVelocity;
//Allows for movement of the Player gameObject using 'W' & 'S' or the 'up' & 'down' arrow keys
		float adjustDistance = Input.GetAxis("Vertical") * MoveVelocity;
		//Float that's used to determine the amount of time in between each shot.
		nextProjectile += Time.deltaTime;

		//Used to prevent the player from moving and shooting while the game is paused
		if (Time.deltaTime != 0 && GC.Doit == true)
		{
			//Cirularizes the player's movement to be around the base game object
transform.RotateAround(Defend.transform.position, Vector3.up, Movement * 4);
//Connects the vertical input to the player’s local rotation
Vector3 radialMotion = transform.localRotation * new Vector3(adjustDistance, 0, 0);
CharacterController distanceControl = GetComponent<CharacterController>();

//Checks the distance between the player and the base
//Creates a maximum and minimum distance the player can be from the base
if (Vector3.Distance(Defend.transform.position, transform.position) < 6.5f &&
Vector3.Distance(Defend.transform.position, transform.position) > 2||
Vector3.Distance(Defend.transform.position, transform.position) > 6.5f &&
			Input.GetAxis("Vertical") < 0 ||
Vector3.Distance(Defend.transform.position, transform.position) < 2 &&
Input.GetAxis(“Vertical”) > 0)
			{
				distanceControl.Move(radialMotion);
			}

//Checks for input and if the value of nextProjectile is greater than projectileRate
			if (Input.GetButton("Fire1") && nextProjectile > projectileRate)
			{
//Sets the value of nextProjectile to zero
				nextProjectile = 0;
				//Executes the FireProjectile function
				FireProjectile();
			}
			
			//Changes the Ship object's localRotation about the Y-axis to 180
			if (Input.GetAxis("Horizontal") > 0 && Ship.transform.rotation.y < 1)
			{
				Ship.transform.localRotation = Quaternion.Euler(0, 180, 0);
			}

			//Changes the Ship object's localRotation about the Y-axis to 0
			if(Input.GetAxis("Horizontal") < 0 && Ship.transform.rotation.y > -1)
			{
				Ship.transform.localRotation = Quaternion.Euler(0, 0, 0);
			}
		}
	}
}

The following code is in the “ProjectileDespawn.cs” script: (created by Eugene Hochenedel)
///////////////
//Created by Eugene Hochenedel
//
//////////////
using UnityEngine;
using System.Collections;

//Destroys instantiations of the attached object on trigger detection
//And destroys marked objects that the trigger detected
//And increments a value named gold

public class ProjectileDespawn : MonoBehaviour
{
	//Empty value that's used for despawning the projectile
	float projectileTime;
	//An arbitrary value that's used when an enemy object is destroyed
	float enemyDrop = 20.0f;
	//Accesses the GameController script
	GameController GC;

	// Update is called once per frame
	void Update ()
	{
		//Adds the value of deltaTime to projectileTime
		projectileTime += Time.deltaTime;
		
		//Checks if the value of projectileTime is greater than or equal to 2.0
		if (projectileTime >= 2.0f)
		{
			//Destroys this game object
			Destroy(this.gameObject);
		}
	}

	//Called when the Collider col enters this object's trigger
	void OnTriggerEnter(Collider col)
	{
		//Allows for access to all values in the GameController.cs script
		GC = FindObjectOfType<GameController>();

		//Checks if this game object collided with another that has the Enemy tag
		if(col.gameObject.tag == "Enemy")
		{
GC.PlaySound(0, 0.75f, 1);
// Makes an explosion at the enemy's position
GameObject explosion = (GameObject)Instantiate(Resources.Load("Explosion", typeof(GameObject)));
explosion.transform.position = col.transform.position;
            		//Destroys this game object
Destroy(gameObject);
			//Destroys the game object that this one collided with
			Destroy(col.gameObject);
//Accesses a value named Gold in the GameController script and adds the value of enemyDrop to it
			GC.Gold += enemyDrop;
		}

		//Checks if the tag of the object the Collider is attached to is Projectile
		if (col.gameObject.tag == "Projectile")
		{
			GC.PlaySound(1, 0.5f, 1);
			Destroy(gameObject);
			//Destroys the object with the Projectile tag
			Destroy(col.gameObject);
		}
	}
}

The following code is in the “Serializer.cs” script: (created by Austin Morrell)
////////////////////////////////////////////////////////////////
//Austin Morrell//
//May 31 2016//
//ADGP-115 Production Teams//
///////////////////////////////////////////////////////////////

using UnityEngine;
using System.Collections;
using System.Xml;
using System.Xml.Serialization;
using System.Collections.Generic;
using System.IO;

public class Serializer : MonoBehaviour {

    // This will be the Location of the Leaderboard's saved data.
    public string path;

    // This is a list of the scores the player has obtained.
    [XmlArray("Scores")]
    public List<float> Scores;

    // This is used for initialization.
	void Start ()
    {
        // I set the path equal to the location of the file SaveData.xml.
        path = System.Environment.CurrentDirectory + "\\SaveData.xml";
        // If the file SaveData.xml exists I will load it.
        if (File.Exists(path))
        {
            Load();
        }
	}
	
    // This serializes the information in the Scores list into the SaveData.xml.
    public void Save()
    {
        var serializer = new XmlSerializer(typeof(List<float>));
        var stream = new FileStream(path, FileMode.Create);
        serializer.Serialize(stream, Scores);
        stream.Close();
    }

    // This sets the list of scores equal to the list of scores in the SaveData.xml file.
    public void Load()
    {
        var serializer = new XmlSerializer(typeof(List<float>));
        var stream = new FileStream(path, FileMode.Open);
        Scores = serializer.Deserialize(stream) as List<float>;
        stream.Close();
    }
}

The following code is in the “SpawnMoveHorizontal.cs” script: (created by Brock Barlow)
using UnityEngine;
//using System.Collections;

//script created by Brock Barlow
//this script will give the enemy spawn points the ability to move

public class SpawnMoverHorizontal : MonoBehaviour
{
    private bool back, forth = false; //if the spawn points can move or not. starts off false.

    // Use this for initialization
    void Start()
    {

    }

    void Lerp(float a, float b, float c) //custom lerp function. gameObject's transfrom position becomes a new vector3 variable.
    {
        gameObject.transform.position = new Vector3(transform.position.x + a, transform.position.y + b, transform.position.z + c);
    }

    // Update is called once per frame
    void Update()
    {
        if (forth == true && Time.deltaTime > 0) //if the forth variable is equal to true, the game objects's x position will become positive over
        {                  //time
            Lerp(0.4f, 0, 0);
        }		// x,  y,  z

        if (back == true && Time.deltaTime > 0) //if the back variable is equal to true, the game object's x position will become negative over time.
        {
            Lerp(-0.4f, 0, 0);
        }		// x,  y,  z

        if (gameObject.transform.localPosition.x <= -60) //if the game object's x position is less than or equal to -29, set the 
        {                                           //forth variable to true and set the back variable to false.
            forth = true;
            back = false;
        }

        if (gameObject.transform.localPosition.x >= 60) //if the game objects's x position is greater than or equal to 29, set the 
        {                                          //forth variable to false and set the back variable to true.
            forth = false;
            back = true;
        }
    }
}

The following code is in the “SpawnMoverVertical.cs” script: (created by Eugene Hochenedel)
///////////////
//Created by Eugene Hochenedel
//
//////////////
using UnityEngine;
using System.Collections;

//This script allows for objects to move along a vertical path
//This is based off of the SpawnMoverHorizontal.cs script

public class SpawnMoverVertical : MonoBehaviour
{
	private bool leave = false; //if the spawn points can move or not

//Custom Lerp function by the project manager. The object's transform.position becomes a new Vector3 variable
	void Lerp(float a, float b, float c)
	{
gameObject.transform.position = new Vector3(transform.position.x + a, transform.position.y + b, transform.position.z + c);
	}

	// Update is called once per frame
	void Update()
	{
		//Checks if the deltaTime is greater than 0
		if (Time.deltaTime > 0)
		{
			//If leave is true, the object's Z-Coordinate will increase
			if (leave == true)
			{
				Lerp(0, 0, 0.4f);
			}
			//If leave is false, the object's Z-Coordinate will decrease
			if (leave == false)
			{
				Lerp(0, 0, -0.4f);
			}
		}

//If the object's Z-Coordinate, relative to its parent, is less than or equal to -10, set leave to true
		if (gameObject.transform.localPosition.z <= -10)
		{
			leave = true;
		}

//If the object's Z-Coordinate, relative to its parent, is greater than or equal to 35, set leave to false
		if (gameObject.transform.localPosition.z >= 50)
		{
			leave = false;
		}
	}
}

The following code is in the “Upgrade.cs” script: (created by Austin Morrell)
////////////////////////////////////////////////////////////////
//Austin Morrell//
//May 31 2016//
//ADGP-115 Production Teams//
///////////////////////////////////////////////////////////////

using UnityEngine;
using System.Collections;
using UnityEngine.UI;
using UnityEngine.EventSystems;

public class Upgrades : MonoBehaviour {

    [SerializeField]
    private EventSystem ES;
    // The game controller.
    [SerializeField]
    private GameObject GC;
    // The base.
    [SerializeField]
    private GameObject TheBase;
    // The Player.
    [SerializeField]
    private GameObject PM;
    [SerializeField]
    private GameObject costText;
    private float cost1, cost2, cost3, cost4;
    private float a, b, c, d;
    public bool Doit;
    public bool Active;

    // This is used for initialization.
    void Start()
    {
        cost1 = 30;
        cost2 = 30;
        cost3 = 15;
        cost4 = 15;
        a = cost1;
        b = cost2;
        c = cost3;
        d = cost4;
        Doit = true;
        costText.SetActive(false);
        Active = false;
        ES = FindObjectOfType<EventSystem>();
    }

    void Update()
    {
        // Resets the cost to the original cost.
        if (Active && Doit)
        {
            a = cost1;
            b = cost2;
            c = cost3;
            d = cost4;
            Doit = false;
            costText.SetActive(true);
        }
        costText.GetComponent<Text>().text =  "Cost: " + a + "     Cost: " + b + "     Cost: " + c + "     Cost: " + d;
    }

    // Gives HP back to the base.
	public void Repair()
    {
        if ((GC.GetComponent<GameController>().Gold >= a) && (TheBase.GetComponent<Base>().HP < TheBase.GetComponent<Base>().max_HP))
        {
            TheBase.GetComponent<Base>().HP += 200;
            if (TheBase.GetComponent<Base>().HP > TheBase.GetComponent<Base>().max_HP)
            {
                TheBase.GetComponent<Base>().HP = TheBase.GetComponent<Base>().max_HP;
            }
            GC.GetComponent<GameController>().Gold -= a;
            a *= 2;
            GetComponent<AudioSource>().Play();
        }
    }

    // Gives Armor back to the base.
    public void Armor()
    {
        if ((GC.GetComponent<GameController>().Gold >= b) && (TheBase.GetComponent<Base>().Armor < TheBase.GetComponent<Base>().max_Armor))
        {
            TheBase.GetComponent<Base>().Armor += 150;
            if (TheBase.GetComponent<Base>().Armor > TheBase.GetComponent<Base>().max_Armor)
            {
                TheBase.GetComponent<Base>().Armor = TheBase.GetComponent<Base>().max_Armor;
            }
            GC.GetComponent<GameController>().Gold -= b;
            b *= 2;
            GetComponent<AudioSource>().Play();
        }
    }

    // Increase the player's movement speed.
    public void Speed()
    {
        if (GC.GetComponent<GameController>().Gold >= c)
        {
            PM.GetComponent<PlayerMovement>().MoveVelocity += .5f;
            GC.GetComponent<GameController>().Gold -= c;
            c *= 2;
            GetComponent<AudioSource>().Play();
        }
    }

    // Increases the player's rate of fire.
    public void Rate()
    {
        if (GC.GetComponent<GameController>().Gold >= d)
        {
            PM.GetComponent<PlayerMovement>().projectileRate -= .2f;
            GC.GetComponent<GameController>().Gold -= d;
            d *= 2;
            GetComponent<AudioSource>().Play();
        }
    }

    // Proceeds to the next wave.
    public void None()
    {
        GetComponent<AudioSource>().Play();
        GC.GetComponent<GameController>().spawnWave = true;
        GC.GetComponent<GameController>().StartCoroutine(GC.GetComponent<GameController>().SpawnWaves());
        GC.GetComponent<GameController>().Doit = true;
        costText.SetActive(false);
        ES.SetSelectedGameObject(null);
        Doit = true;
    }
}
