Other than having a difficult time with the dialogues, I also had a hard time importing the items in the game. I wanted to make a button so the player can click on it. For example, if Zep, the main character, needs to take a pill, then the image and the button will appear. Another thing I wanted to add was the game's antagonist. I also had a tricky time with him. I wanted to make sure the sound, that comes from him roaring at Zep plays when he shows up at the same time. 

 if (DialogIndex == DialogList.Count && /*CurrentScene == 2*/ PathsShownToUser == false && (SceneManager.GetCurrentSceneByIndexNumber() == 4))
            {
                //Code here 
                ShowNPC("Blob");
                PathsShownToUser = true;
                //CheckIfPathHasBeenShown();
            }

 public void ResetDialogCounter()
    {
        /*Reset the value of the stopwatch and reset the letter of the current word that is current in the list*/
        TimeLeft = 5000;
        DialogCharacterIndexCursor = 0;
    }
    public void ShowNPC(string NPCName)
    {
        if (/*CurrentScene == 2*/SceneManager.GetCurrentSceneByIndexNumber() == 2)
        {
            _NPC_Controller.GetComponent<NPC_Controller>().ShowNPC("Blob", "Aaaaarrrrrrrreehhhhhhhh");
            //ZepEmotionChange(1);
            Player_Controller.ZepEmotionChange(1);
            UpdateDialogList(0, DialogArr[2]);
            HideOrShowCharacterDialog("Hide");
        }
    }

  public void StartTimer()
    {
        if (HideCharDialog > 4997)
        {
            HideCharDialog -= Time.deltaTime;
        }
        else if (HideCharDialog <= 4997)
        {
            HideCharDialog -= Time.deltaTime;
            HideOrShowCharacterDialog("show");
            _NPC_Controller.GetComponent<NPC_Controller>().HideNPC("Blob");
        }
    }

{
    public GameObject ItemDialog;
    public Dialog_Controls dialog_controls;
    public bool ItemDialogShown;
    public ItemController Item_Controller;
    GameObject item;

    //Item List:
    public List<GameObject> Items;
    public GameObject ItemContainer;
    public bool ShowItem;
    string SearchItemName;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        SearchItemName = "";
        ShowItem = true;
        SetUpItemContainer();
        item = null;
        ItemDialog.SetActive(false);
        ItemDialogShown = false;
    } 
    public void SetUpItemContainer()
    {
        Items = new List<GameObject>();
        ItemContainer = GameObject.Find("Items");
        for (int i = 0; i < ItemContainer.transform.childCount; i++)
        {
            GameObject item = ItemContainer.transform.GetChild(i).gameObject;
            Items.Add(item);
            Items[i].SetActive(false);
        }
    }

    // Update is called once per frame
    void Update()
    {
        if (dialog_controls.GetComponent<Dialog_Controls>().ShowItemDialog == true && ShowItem == true)
        {
            Debug.Log("Item dialog should be shown.");
            //ItemDialog.SetActive(true);//Shows the "Yes" button
            int CurrentScene = SceneManager.GetActiveScene().buildIndex;
            Debug.Log("Current Scene: " + CurrentScene + "\nLooking for Kitchen");
            if (CurrentScene == 1)
            {
                ItemDialog.SetActive(true);//Shows the "Yes" button 
                //ItemDialog.transform.GetChild(0).GetComponent<Button>().GetComponent<Text>().text = "Take Pills";
                ItemDialog.transform.GetChild(0).transform.GetChild(0).GetComponent<Text>().text = "Take Pill"; 
                ItemDialog.transform.GetChild(0).transform.GetChild(0).GetComponent<RectTransform>().offsetMax = new Vector2(2,10);
                //ItemDialog.transform.GetChild(0).transform.GetChild(0).GetComponent<RectTransform>().rect.Set(-80,-26.75f,160,53.50f);
                //ItemDialog.GetComponent<RectTransform>().transform.
                Debug.Log("Should get Pills");
                SearchItemName = "Pills";
                GetItem(SearchItemName);
            }

    public void ItemDialogYes()
    {

        ItemDialogShown = true;
        ShowItem = false;
        DeleteItem(SearchItemName);
        dialog_controls.GetComponent<Dialog_Controls>().ResetDialogCounter();
        if (SearchItemName == "Pills")
        {