In het tweede Artikel ga ik het hebben over Custom hooks in React, hoe dit werkt en waarom je dit zou willen gebruiken. 

Custom hooks geeft je de mogelijkheid om component logic te splitten in herbruikbare stukken code. Dit is handig op lange termijn omdat je hierdoor niet telkens de zelfde functie hoeft te kopieren op meerdere plekken. 

Een Custom hook wordt door react gezien als een build-in hook zoals: useState, useEffect en useCallback dit zijn ook soort custom hooks maar dan die van React zelf. 

Om een Custom hook op de juiste manier te initializen wil dat de functie naam begint met 'use' net zoals de build-in hooks van React. 

Net zoals een build-in hook is de state van een custom hook isolated dit betekent dat als je een value meegeeft aan deze hook dat die alleen voor die specifieke use case op die manier wordt gebruikt dus het is niet zo als je een string: "hello world" meegeeft aan de hook dat die dan overal deze string implementeerd dan ligt echt aan waar en hoe je hem op die use case gebruikt. 

### Example:

Hieronder zal ik een voorbeeld geven van hoe we een useEffect kunnen gebruiken voor het ophalen van data en dit op meerdere plekken kunnen gebruiken zodat we dit niet telkens opnieuwe hoeven te doen. 

Laten we zeggen dat we 2 components hebben met 1 daarvan een lijst met tutorials en 1 met een enkele tutorial. De twee componenets zien er als volgt uit: 


**// tutorialsList.js**
```
import axios from "../http-common.js";

const TutorialsList = () => {
  const [tutorials, setTutorials] = useState([]);
  const [currentTutorial, setCurrentTutorial] = useState(null);
  const [searchTitle, setSearchTitle] = useState("");

  useEffect(() => {
    retrieveTutorials();
  }, []);

  const retrieveTutorials = () => {
    axios.get("/tutorials")
      .then(response => {
        setTutorials(response.data);
        console.log(response.data);
      })
      .catch(e => {
        console.log(e);
      });
  };

  const findByTitle = () => {
    axios.get(`/tutorials?title=${searchTitle}`)
      .then(response => {
        setTutorials(response.data);
        console.log(response.data);
      })
      .catch(e => {
        console.log(e);
      });
  };

  return (...);
}
```

**// tutorial.js**
```
import { useParams} from 'react-router-dom';

const Tutorial = props => {
  const { id }= useParams();

  const initialTutorialState = ...;
  const [currentTutorial, setCurrentTutorial] = useState(initialTutorialState);

  const getTutorial = id => {
    axios.get(`/tutorials/${id}`)
      .then(response => {
        setCurrentTutorial(response.data);
        console.log(response.data);
      })
      .catch(e => {
        console.log(e);
      });
  };

  useEffect(() => {
    if (id)
      getTutorial(id);
  }, [id]);

  return (...);
}
```

Zoals je hierboven kunt zien worden er meerdere keren een fetch gedaan naar een api endpoint - maar deze calls zijn allemaal vrijwel het zelfde het enige dat anders is, is de URL 

Om dit meer efficienter te maken kunnen we het fetchen doen in een Custom Hook zodat we dit maar 1 keer hoeven uit te schrijven en kunnen gebruiken op meerdere plekken de 'url' kunnen we natuurlijk meegeven als param. 

**// customer-hooks/useAxiosFetch.js**

```
import { useState, useEffect } from "react";
import axios from "axios";

axios.defaults.baseURL = "http://localhost:8080/api";

export const useAxiosFetch = (url) => {
  const [data, setData] = useState(undefined);
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(true);

  const fetchData = async () => {
    try {
      const response = await axios.get(url);
      setData(response.data);
    } catch (error) {
      setError(error);
      setLoading(false);
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchData();
  }, []);

  return { data, error, loading };
};

```

Zoals eerder al gezegd kan je nu dus zien dat er een param 'url' is zodat je die zelf kan meegeven van welk endpoint je wilt fetchen in welke component. En als toevoeging returned deze Custom Hook de 'data', 'error' en de 'loading' state. Deze states zijn nodig voor de UI. 

Nu kunnen we inplaats van de eerdere fetches deze Custom Hook gebruiken en de UI laten reageren op de return values!!! Veel handiger dus...


### General Rules of Custom Hooks and Hooks in General
Voor het gebruiken van een Custom Hook zijn de volgende regels erg belangrijk om te onthouden: 

* Gebruik Hooks alleen op top-level gebruik ze niet in loops, conditions of nested functies. 
* Gebruik Hooks alleen in React function components
* Gebruik een Hook niet in normale Javascript functies. 


Bronnen: 
* [https://reactjs.org/docs/hooks-custom.html](https://reactjs.org/docs/hooks-custom.html)
* [https://www.bezkoder.com/react-custom-hook/](https://www.bezkoder.com/react-custom-hook/)
* [https://blog.logrocket.com/create-your-own-custom-react-hooks/](https://blog.logrocket.com/create-your-own-custom-react-hooks/)