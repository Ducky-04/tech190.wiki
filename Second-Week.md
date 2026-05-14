I finally started on my Flappy Bird game. I started off making my own bird and pipe using Photoshop. I imported it into Unity. It took me at least two days to make the pipe and the bird itself. I had a hard time making the game stop when the bird goes out of bounds, but I figured it out. 

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class BirdyScript : MonoBehaviour
{

    public Rigidbody2D myRigidbody;

    public float flapStrength;

    public LogicScript logic;

    public bool birdIsAlive = true;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {

        logic = GameObject.FindGameObjectWithTag("Logic").GetComponent<LogicScript>();
    }

    // Update is called once per frame

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space) && birdIsAlive)

        {
            myRigidbody.linearVelocity = Vector2.up * flapStrength;
        }

        if (transform.position.y > 17)
        {
            logic.gameOver();
        }

        if (transform.position.y < -20)
        {
            logic.gameOver();
        }
    }

    private void OnCollisionEnter2D(Collision2D collision)
    {
        logic.gameOver();
        birdIsAlive = false; 
    }
}


