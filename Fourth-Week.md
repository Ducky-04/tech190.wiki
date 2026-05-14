The fourth week was the midterm exam, and I had to make sure I had all ten pages of my Game Design Document. I also started on my game; I made the kitchen scene and also made the main menu. I wanted to add calm music to the main menu and throughout the game. I also wanted to have a volume button to adjust the music. 

 void Start()
    {
        CalmAudioSource = GameObject.Find("Calm_Music").GetComponent<AudioSource>();
        Scene_Controller = GameObject.Find("SceneController").GetComponent<SceneController>();
        DontDestroyOnLoad(CalmAudioSource);
        DontDestroyOnLoad(Scene_Controller);
    }
  public void Start_Button()
    {
        Scene_Controller.GetComponent<SceneController>().LoadScene("Kitchen");
    }

    public void Quit_Button()
    {
        Application.Quit();
          
    }

    public void Volume_Up_Button()
    {
        if (CalmAudioSource != null)
        {
            CalmAudioSource.volume += .05f;
            //CalmAudioSource.volume++;
        }
        else if (CalmAudioSource == null)
        {
            Debug.Log("Can't find audio source.");
        }
    }

    public void Volume_Down_Button()
    {
        if (CalmAudioSource != null)
        {
            CalmAudioSource.volume -= .05f;
            //CalmAudioSource.volume--;
        }
        else if (CalmAudioSource == null)
        {
            Debug.Log("Can't find audio source.");
        }
    }
}
