# API
De API van A mening zal beschikbaar zijn op < insert url here >/api/   
Deze wordt voornamelijk gebruikt om te comuniceren met onze mobiele applicatie

#### repsonse bij fout

    {  
      "error": "id not found."  
    }  

## GET /questions/getlist/< phase id >
Geeft een lijst van alle publieke vraag id's betreffende deze fase

#### reponse voorbeeld
    {  
      "ids": [123,542,345,8425,4354,2452,456]  
    }  

## GET /questions/getlistall
Geeft een lijst van alle publieke vraag id's

#### reponse voorbeeld
    {  
      "ids": [123,542,345,8425,4354,2452,456]  
    }  

## GET /questions/details/< id >
Geeft de details van die vraag

#### reponse voorbeeld
    {
      "id" : 1,
      "question": "Wat voor een vijver wil u in ons nieuw park?",
      "project": "Heraanlegging Koning Albertpark",
      "leftlabel": "Groot",
      "rightlabel": "Klein",
      "fullpicture": false,
      "phase": 6551
    }
## POST /questions/answer/
Verzend een antwoord op een vraag

#### Request voorbeeld
    {  
      "id" : 123,  
      "answer": "left",  
      "profile": {  
        "gender": "male",  
        "age": 38  
      }  
    }  
**id:** id van de vraag waar je op antwoord als getal (verplicht)  
**answer:** "left" of "right" (verplicht)  
**profile:** object (optioneel)  
**gender:** "male", "female" of "other"  (optioneel)  
**age:** huidige leeftijd als positief geheel getal (optioneel)  

#### Response voorbeeld

    {}  

## GET /questions/getimage/< question id >
Geeft een de fullsize image van de vraag in questie
## GET /questions/getimages/< question id >/[l of r]
Geeft de linker/rechter keuze image van de vraag in questie
## GET /phases/getcomments/< x aantal >
Geeft de laatste x aantal comments op deze fase

#### response voorbeeld
    {  
      "comments": [  
        {  
          "id": 564,  
          "text": "ik ben het echt totaaal niet eens met deze opties! ik wil ...",  
          "name": "anoniem"  
        },  
        {  
          "id": 565,  
          "text": "Dit lijkt mij echt een super goed initiatief.",  
          "name": "anoniem"  
        },  
        {  
          "id": 569,  
          "text": "wat dachten jullie aan vissen in de vijver te laten zwemmen?",  
          "name": "Gerda De Jongh"  
        }  
      ]  
    }  