The fifth week was when I ran into many issues with Unity itself. I had to delete some files and close and open Unity a couple of times. Good thing I saved most of what I did in Unity as code. The coding was a lot. I wanted to make sure Zep, the main character, was showing and being triggered by different events in the game. I also wanted to use different background music for different scenes. 

public class PC_Controller : MonoBehaviour
{
    public GameObject[] Zep_Emotional_State;
    public GameObject Zep_Current_Emotional_State;
    public bool[] Zeps_Emotional_Triggers;
    private bool IsZepNormal;
    private bool IsZepAnxious;
    private bool IsZepScared;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        Zeps_Emotional_Triggers = new bool[3] { IsZepNormal, IsZepAnxious, IsZepScared };
        Zep_Emotional_State = new GameObject[3];
        GetEditorValues();
        HideZeps();
    }

    // Update is called once per frame
    void Update()
    {
        ChangeZepEmotion();
    }
    public void HideZeps()
    {
        for (int i = 0; i < 3; i++)
        {
            Zep_Emotional_State[i].gameObject.SetActive(false);
        }
        Zeps_Emotional_Triggers[0] = true;
    }

    public void GetEditorValues()
    {
        Zep_Current_Emotional_State = GameObject.Find("Zep_Current_Emotional_State");
        Zep_Emotional_State[0] = GameObject.Find("NormalZep");
        Zep_Emotional_State[1] = GameObject.Find("ScaredZep");
        Zep_Emotional_State[2] = GameObject.Find("AniouxsZep");
    }
    public int GetZepCurrentEmotionalState()
    {
        int EmotionalState = -1;
        if (Zeps_Emotional_Triggers[0] == true)
        {
            EmotionalState = 0;
        }
        else if (Zeps_Emotional_Triggers[0] == true)
        {
            EmotionalState = 0;
        }
        else if (Zeps_Emotional_Triggers[0] == true)
        {
            EmotionalState = 0;
        }
        return EmotionalState;
    }
    public void ChangeZepEmotion()
    {
        if (Zeps_Emotional_Triggers[0] == true)
        {
            //Zep_Current_Emotional_State = Zep_Emotional_State[0];
            Zep_Current_Emotional_State.GetComponent<SpriteRenderer>().sprite = Zep_Emotional_State[0].GetComponent<SpriteRenderer>().sprite;
            Zep_Current_Emotional_State.transform.localScale = new Vector3(3.092654f, 3.748321f, 3.092654f);
            Zep_Current_Emotional_State.transform.position = new Vector3(Zep_Current_Emotional_State.transform.position.x, -1.06f, Zep_Current_Emotional_State.transform.position.z);
            //Zeps_Emotional_Triggers[1] = false;
            //Zeps_Emotional_Triggers[2] = false;
        }
        if (Zeps_Emotional_Triggers[1] == true)
        {
            //Zep_Current_Emotional_State = Zep_Emotional_State[1];
            Zep_Current_Emotional_State.GetComponent<SpriteRenderer>().sprite = Zep_Emotional_State[1].GetComponent<SpriteRenderer>().sprite;
            Zep_Current_Emotional_State.transform.localScale = new Vector3(3.092654f, 3.748321f, 3.092654f);
            Zep_Current_Emotional_State.transform.position = new Vector3(Zep_Current_Emotional_State.transform.position.x, -1.06f, Zep_Current_Emotional_State.transform.position.z);
            //Zeps_Emotional_Triggers[0] = false;
            //Zeps_Emotional_Triggers[2] = false;
        }
        if (Zeps_Emotional_Triggers[2] == true)
        {
            //Zep_Current_Emotional_State = Zep_Emotional_State[2];
            Zep_Current_Emotional_State.GetComponent<SpriteRenderer>().sprite = Zep_Emotional_State[2].GetComponent<SpriteRenderer>().sprite;
            Zep_Current_Emotional_State.transform.localScale = new Vector3(3.092654f, 3.748321f, 3.092654f);
            Zep_Current_Emotional_State.transform.position = new Vector3(Zep_Current_Emotional_State.transform.position.x, -1.06f, Zep_Current_Emotional_State.transform.position.z);
            //Zeps_Emotional_Triggers[0] = false;
            //Zeps_Emotional_Triggers[1] = false;
        }
    }
    public void ChangeZepEmotion(int EmotionIndex)
    {
        if (EmotionIndex == 0)
        {
            Zeps_Emotional_Triggers[0] = true;
        }
        else if (EmotionIndex == 1)
        {
            Zeps_Emotional_Triggers[1] = true;
        }
        else if (EmotionIndex == 2)
        {
            Zeps_Emotional_Triggers[2] = true;
        }
    }

    public void ZepEmotionChange(int index)
    {
        if (index >= 0 && index < Zeps_Emotional_Triggers.Length)
        {
            Zeps_Emotional_Triggers[index] = true;
        }
    }
}


public class MusicController : MonoBehaviour
{
    public AudioSource[] MainGameMusic;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        MainGameMusic = GetComponents<AudioSource>();
        for (int i = 0; i < MainGameMusic.Length; i++)
        {
            MainGameMusic[i].playOnAwake = false;
            MainGameMusic[i].loop = true;
            if (MainGameMusic[i].clip.name == "Calm_Music")
            {
                MainGameMusic[i].Play();
            }
            else if (MainGameMusic[i].clip.name != "Calm_Music")
            {
                MainGameMusic[i].Stop();
            }
        } 
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}

 