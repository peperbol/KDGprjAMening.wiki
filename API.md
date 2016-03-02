# API
**De API van A mening zal beschikbaar zijn op < insert url here >/api/   
Deze wordt voornamelijk gebruikt om te comuniceren met onze mobiele applicatie**

## GET /questions/getlist/<phase id>
Geeft een lijst van alle publieke vraag id's betreffende deze fase

#### reponse example
    {  
      "ids": [123,542,345,8425,4354,2452,456]  
    }  

## GET /questions/getlistall
Geeft een lijst van alle publieke vraag id's

#### reponse example
    {  
      "ids": [123,542,345,8425,4354,2452,456]  
    }  

## GET /questions/details/< id >
Geeft de details van die vraag

#### reponse example
    {  
      "id" : 123,  
      "question": "Wilt u een vijver in ons nieuw park?",  
      "leftlabel": "nee",  
      "rightlabel": "ja",  
      "fullpicture": true,  
      "phase": 6551  
    }   
## POST /questions/answer/
Verzend een antwoord op een vraag

#### Request example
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

## GET /questions/getimage/< question id >
Geeft een de fullsize image van de vraag in questie
## GET /questions/getimages/< question id >/[l of r]
Geeft de linker/rechter keuze image van de vraag in questie
## GET /phases/getcomments/< x aantal >
Geeft de laatste x aantal comments op deze fase
