I wanted to add an audio to my bird every time I press the spacebar. I used this code to make it happen. 

public class AudioControl : MonoBehaviour
{
    public AudioSource audio_source; 
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {

        if(Input.GetKeyDown(KeyCode.Space) == true)
        {
            audio_source.Play();
        }
    }
}
