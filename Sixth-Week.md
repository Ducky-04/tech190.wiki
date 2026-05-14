Throughout this entire week, I wanted to add dialogue for different characters to speak. Zep, the main guy, has a lot of dialogue, I mean, he is the main character. I took so long because I was not typing the words correctly and kept going back to fix them. I had help as well. 
I learned what an array is. I had to use arrays to handle the dialogue across different scenes. 

 if (/*CurrentScene == 1*/SceneManager.GetCurrentSceneByIndexNumber() == 1)
        {
            DialogArr = new string[2];
            DialogArr[0] = "I?m exhausted even though I just woke up.\nI have barely been able to get out of bed lately. Honestly, I feel crappy.\nI feel like I?m forgetting something. Ugh, my memories have been foggy.\nWhatever, let me take this medicine.";
            DialogArr[1] = "I forgot what the medication is for, but I feel a bit better.\n" + "I just know I have to take it? I think every day.\nNow that it's done, I?m going for a walk in the park.\n";
            ResetDialogCounter();
            AddDialog(DialogArr[0]);
            GetFirstDialog();
        }
        else if (/*CurrentScene == 2*/ SceneManager.GetCurrentSceneByIndexNumber() == 2)
        {
            
            WrongPathSceneActivated = DidUserGoToWrongPath();
            if (WrongPathSceneActivated == false)
            {
                DialogArr = new string[3];
                DialogArr[0] = "It feels nice to walk around.\nI?ve been walking almost every day at this park.\nUgh, I feel a bit odd. \nI feel a bit dizzy.\nWhat?s that on the ground?";
                DialogArr[1] = "There's writing on this note. \n\"To my dear friend, I miss you very much.\nSince you have left, I miss you everyday. - Z\"\nHuh, what a weird note.\nWell, it's not my business.";
                DialogArr[2] = "What is that!!!!!\nAm I seeing something right?\n*hides behind a tree*\nNo way that thing is real.\nI have to run. AAAAAAHHHHHHH\n(Zep runs)";
            }
            else if (WrongPathSceneActivated == true)
            {
                DialogArr = new string[1];
                DialogArr[0] = "I?ll go the other way";
            }
            ResetDialogCounter();
            AddDialog(DialogArr[0]);
            GetFirstDialog();
        }
        else if (/*CurrentScene == 3*/ SceneManager.GetCurrentSceneByIndexNumber() == 3)
        {
            DialogArr = new string[3];
            DialogArr[0] = "What the freak, that can't be real.\nI have to get out of the forest quickly before that creature kills me.\nThis must be the right path\nWait, I see something on the ground";
            DialogArr[1] = "Who is this person?\nThis person feels familiar.\nDo I know this person?\nI'm just going to leave this here\nI have to keep going, or else that creature will kill me";
            ResetDialogCounter();
            AddDialog(DialogArr[0]);
            GetFirstDialog();
        }