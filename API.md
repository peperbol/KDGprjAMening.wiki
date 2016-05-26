# API
De API van A mening zal beschikbaar zijn op < insert url here >/api/   
Deze wordt voornamelijk gebruikt om te comuniceren met onze mobiele applicatie

#### repsonse bij fout

    {  
      "error": "id not found."  
    }  

## GET /questions/getlistall
Geeft een lijst van alle publieke vraag id's

#### reponse voorbeeld
    {  
      "ids": ["123","542","345","8425","4354","2452","456"]  
    }  

## GET /questions/details/< id >
Geeft de details van die vraag

#### reponse voorbeeld
    {
      "id" : "1",
      "question": "Wat voor een vijver wil u in ons nieuw park?",
      "project": "Heraanlegging Koning Albertpark",
      "leftlabel": "Groot",
      "rightlabel": "Klein",
      "fullpicture": false,
      "phase": "21"
    }
## POST /questions/answer/
Verzend een antwoord op een vraag

#### Request voorbeeld
    {  
      "id" : "123",  
      "answer": "left",  
      "profile": {  
        "gender": "male",  
        "age": "38"  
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
JPEG 512x512px
## GET /questions/getimages/< question id >/[l of r]
Geeft de linker/rechter keuze image van de vraag in questie  
JPEG 512x512px
## GET /phases/getcomments/< Phase ID >
Geeft de laatste x aantal comments op deze fase  

#### response voorbeeld
    {  
      "comments": [  
        {  
          "id": "564",  
          "text": "ik ben het echt totaaal niet eens met deze opties! ik wil ...", 
          "time": 4581322
        },  
        {  
          "id": "565",  
          "text": "Dit lijkt mij echt een super goed initiatief.", 
          "time": 4584615 
        },  
        {  
          "id": "569",  
          "text": "wat dachten jullie aan vissen in de vijver te laten zwemmen?",  
          "time": 4566452
        }  
      ]  
    }  




## get_project_info/{id}
Geeft de project info van het project met dit id  

#### response voorbeeld
    {
     id_project: 2,
     name: "Renovatie Centraal Station",
     description: "Het Centraal Station is aan renovatie toe en omdat dit toch één van de iconen is van Antwerpen willen we ook jullie hierbij betrekken.",
     startdate: "2016-05-26",
     hidden: 0,
     imagepath: null,
     street: "SNCB Antwerpen Centraal Station, 2018 Antwerpen, België",
     house_number: 1,
     latitude: 51.22,
     longitude: 4.42,
     user_id: 1,
     created_at: "2016-05-13 11:20:03",
     updated_at: "2016-05-13 09:20:03"
     }

## get_phases_project/{id}
Geeft alle fases + info van de fases terug van een bepaald project  

#### response voorbeeld
    [
      {
       id_project_phase: 1,
       name: "Plan vastleggen",
       enddate: "2016-05-16",
       order: 1,
       description: "Beslissen voor welke look we gaan bij de renovatie van het Centraal Station.",
       bannerpath: null,
       imagepath: null,
       project_id: 2,
       created_at: "2016-05-05 19:37:56",
       updated_at: "-0001-11-30 00:00:00"
      },
      {
       id_project_phase: 2,
       name: "Architectenwedstrijd",
       enddate: "2016-06-30",
       order: 2,
       description: "Er wordt een wedstrijd uitgeschreven waarbij Antwerpse architecten hun ontwerpen kunnen insturen. Zo zal het station door en voor Antwerpenaren zijn.",
       bannerpath: null,
       imagepath: null,
       project_id: 2,
       created_at: "2016-05-08 14:46:33",
       updated_at: "2016-05-08 14:46:33"
      }
    ]

## get_phase_info/{id}
Geeft de fase info van de fase met dit id 

#### response voorbeeld
    {
        0: {
            id_project_phase: 1,
            name: "Plan vastleggen",
            enddate: "2016-05-16",
            order: 1,
            description: "Beslissen voor welke look we gaan bij de renovatie van het Centraal Station.",
            bannerpath: null,
            imagepath: null,
            project_id: 2,
            created_at: "2016-05-05 19:37:56",
            updated_at: "-0001-11-30 00:00:00"
        },
        is_current: false
    }
    
## get_events_project/{id}
Geeft de events van het project met dit id

#### response voorbeeld
    [
        {
            id_event: 1,
            startdate: "2016-05-03 17:00:00",
            enddate: "2016-05-03 20:00:00",
            name: "Info-avond",
            description: "Dinsdagavond 5 mei om 17u wordt er een info-avonf gehouden waarop iedereen uitgenodigd is. Nadien is er ook de mogelijkheid om uw opmerkingen te delen.",
            imagepath: null,
            project_id: 2,
            created_at: "2016-04-29 11:10:00",
            updated_at: "-0001-11-30 00:00:00"
        },
        {
            id_event: 2,
            startdate: "2016-07-02 14:00:00",
            enddate: "2016-07-02 17:00:00",
            name: "Stemming ontwerpen",
            description: "Op 2 juli 2016 om 14u is iedereen welkom om te stemmen op zijn/haar favoriete ontwerp voor de renovatie van het Centraal station. Deze stemming zal plaatsvinden in het Centraal Station zelf. Hapjes en drankjes zullen aanwezig zijn.",
            imagepath: null,
            project_id: 2,
            created_at: "2016-05-08 16:37:39",
            updated_at: "2016-05-08 16:37:39"
        }
    ]


## get_questions_phase/{id}
Geeft de fase info van de fase met dit id + geeft de questions (+info) die bij deze fase horen

#### response voorbeeld
    [
        {
            id_project_phase: 1,
            name: "Plan vastleggen",
            enddate: "2016-05-16",
            order: 1,
            description: "Beslissen voor welke look we gaan bij de renovatie van het Centraal Station.",
            bannerpath: null,
            imagepath: null,
            project_id: 2,
            created_at: "2016-05-05 19:37:56",
            updated_at: "-0001-11-30 00:00:00"
        },
        [
            {
                id_question: 1,
                questiontext: "Wilt u het Centraal station een moderne look geven of behouden we de oude look?",
                leftlabel: "Modern",
                rightlabel: "Oud",
                left_picture_path: null,
                right_picture_path: null,
                hidden: 0,
                project_phase_id: 1,
                created_at: "2016-04-29 09:14:36",
                updated_at: "-0001-11-30 00:00:00"
            }
        ]
    ]

## get_comments_phase/{id}
Geeft de comments van de fase met dit id 

#### response voorbeeld
    [
        {
            id_comment: 1,
            name: "Pepijn",
            age: 20,
            comment: "Het Centraal Station is een heel oud gebouw en we moeten de oude look respecteren!",
            hidden: 0,
            project_phase_id: 1,
            gender_id: 1,
            created_at: "2016-04-29 09:19:22",
            updated_at: "-0001-11-30 00:00:00"
        }
    ]

## get_question_ids
Geeft alle question id's van huidige fases (van alle projecten) terug

#### response voorbeeld
    [
        3,
        4,
        2
    ]

## get_question_info/{id}
Geeft een array terug met als eerste element project info en als tweede element question info

#### response voorbeeld
    [
       {
          id_project: 2,
          name: "Renovatie Centraal Station",
          description: "Het Centraal Station is aan renovatie toe en omdat dit toch één van de iconen is van Antwerpen willen we ook jullie hierbij betrekken.",
          startdate: "2016-05-26",
          hidden: "0",
          imagepath: null,
          street: "SNCB Antwerpen Centraal Station, 2018 Antwerpen, België",
          house_number: "1",
          latitude: "51.22",
          longitude: "4.42",
          user_id: "1",
          created_at: "2016-05-13 11:20:03",
          updated_at: "2016-05-13 09:20:03"
       },
       {
          id_question: 1,
          questiontext: "Wilt u het Centraal station een moderne look geven of behouden we de oude look?",
          leftlabel: "Modern",
          rightlabel: "Oud",
          left_picture_path: null,
          right_picture_path: null,
          hidden: "0",
          project_phase_id: "1",
          created_at: "2016-04-29 09:14:36",
          updated_at: "-0001-11-30 00:00:00"
       }
    ]

## post_answer
Gaat antwoord toevoegen aan database (verwachte params zijn age, gender_id, answer, question_id)  
Er zal geen page refresh zijn (aangezien dit gewoon met angular wordt uitgevoerd)
#### request voorbeeld
     {
       "age": "", 
       "gender_id": "", 
       "answer": 0,
       "question_id": "5"
     }
#### response voorbeeld
    {
        status: "success"
    }

## post_comment
Gaat comment toevoegen aan database (verwachte params zijn age, gender_id, comment, project_phase_id)  
Er zal geen page refresh zijn (aangezien dit gewoon met angular wordt uitgevoerd)

#### response voorbeeld
    {
        status: "success"
    }

## get_image_side/{id}/{side}
Gaat van een question met een bepaald id en een bepaalde side ("l" of "r") de image teruggeven in jpeg/png formaat

#### response voorbeeld
    jpeg/png bestand