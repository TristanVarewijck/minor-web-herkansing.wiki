In het laatste artikel wil ik het hebben over het testen van je react components/functions, ik wil het hier over hebben omdat ik heb ervaren dat wanneer je applicatie groter wordt je lakser en sneller components developed waarvan je misschien helemaal niet zeker wat er nou daadwerkelijk uit komt.. 

### Hoe kan ik testen? 

Voor het testen van React components zijn er twee manieren waarop dit wordt gedaan namelijk; 
1. Rendering component tree
> Dat is een component testen in isolatie om te kijken of het de juiste / verwachte output leverd. 

2. Running a complete app
> Dat is testen in de browser en kijken of de gehele app werkt zoals hoort. 

De meest efficiente manier van testen is de eerste vorm, in dit artikel zal ik het daarom ook uitsluitend daar over hebben. 

### Tools

Voor het testen van components zijn er een aantal tools beschikbaar die hiervoor handig zijn namelijk; 

* [jest](https://jestjs.io/)
* [React Testing Library ](https://testing-library.com/docs/react-testing-library/intro/)

```
$ npm install --save-dev jest
$ npm install --save-dev @testing-library/react
$ npm install --save-dev @testing-library/jest-dom
```

In dit artikel zal ik ze beide gebruiken. 

### Test voorbeelden

Op het moment dat je een react app maakt genereerd react autmatische een test bestand voor je waar jij je testen kan schrijven. Dit bestand heet: `App.test.js`

**1. Test DOM Rendering**
Stel dat we een <Navbar /> component hebben met daarin een <ul> </ul> die een navbar moet voorstellen. In dit geval willen we zeker weten of de navbar op de juiste manier naar de dom wordt gerendered. Het kan zijn dat die in de UI niet juist tevoorschijn komt je kan hiermee dus testen of dat het geval is; 


**./components/Navbar**
```
import React from "react"; 

const Navbar = (): JSX.element => {
return (
  </>
  <ul className="navbar" data-testid="navbar-test">
    <li>link 1</li>
    <li>link 2</li>
    <li>link 3</li>
  </ul>
  <>
 )
}

export default Navbar; 
```

Hierboven zie je het component die we graag willen testen op of het correct naar de dom rendered. 
Die doen we in het test file van react hieronder; 

**/App.test.js**

```
import Navbar from "./components/Navbar"; 

describe('Test for Navbar', () => {
 test('Test DOM Rendering', () => {
   const {getByTestId} = render(<App />)
   expect(getByTestId('navbar-test')).toBeInTheDocument()
 })
})
```

Hierboven is een test omschreven die het volgende doet: 
1. test: 2 parameters -> 1 omschrijving test | 2 functie die test
2. describe: Zelfde als test heeft een titel omschrijving met daarin de 'test'
3. expect: is wat je uit de test wilt halen dus wat je verwacht te gebeuren. 
4. render: is de component die je test (die heb je geimporteerd)
5. getTestById: is het element dat je aan het testen bent dit id heb je meegegeven aan `data-testid`
6. toBeInTheDocument: is een custom method van react testing library die checked of dit element in de DOM verschijnd.

**2. Test onClick Event**
Hieronder zal ik laten zien hoe je een click Event kan testen en dat je dus kan weten of ie werkt en doet wat ie moet doen, React Testing Library heeft hier een functie voor genaamd `fireEvent`. 

Hieronder heb ik een Button component die een state telkens met 1 opteld als de button wordt geklikt; 

**./components/Button**
```
import React, {useState} from 'react'; 

const Button = (): JSX.element => {
 const [count, setCount] = useState<number>(0); 

 const handleClick = (): void => {
  setCount((count: number) => count + 1); 
} 
 return (
  <button data-testid='ButtonClick' onClick={handleClick}> {count} </button> 
)
}

```

Nu we willen we testen of het click Event werkt en juist werkt, dit kunnen we doen door dit Event the simuleren in ons test bestand. Dit ziet er als volgt uit: 

**/App.test.js**

```
describe('Test for button component', () => {
 test('Test Click Event', () => {
  const {getByTestId} = render(<App />)
  const button = getByTestId('ButtonClick')

  expect(button.textContent).toBe('0')
  fireEvent.click(button)
  expect(button.textContent).toBe('1')
 })
})
```

Wat ik hierboven test is dat wanneer de click Event wordt afgevuurd dan wil ik dat de button textContent (mock) veranderd van 1 naar 0 net zoals bij de counter, op deze manier mock ik deze event en test ik of hij correct wordt afgevuurd. 


### Conclusie
Je kan React components op vele manieren testen, in dit artikel heb ik twee manieren laten zien 1 voor het testen van DOM rendering en 1 voor het testen van een button click Event. Dit zijn maar twee methodes maar ik hoop dat je het nut en doel / werking ervan heb begrepen. 


Bronnen: 
* [https://reactjs.org/docs/testing.html#:~:text=There%20are%20a%20few%20ways,to%2Dend%E2%80%9D%20tests).](https://reactjs.org/docs/testing.html#:~:text=There%20are%20a%20few%20ways,to%2Dend%E2%80%9D%20tests)
* [https://medium.com/swlh/a-beginners-guide-for-testing-react-function-component-part-i-5c2ceef3fbde](https://medium.com/swlh/a-beginners-guide-for-testing-react-function-component-part-i-5c2ceef3fbde)
* [https://www.digitalocean.com/community/tutorials/how-to-test-a-react-app-with-jest-and-react-testing-library](https://www.digitalocean.com/community/tutorials/how-to-test-a-react-app-with-jest-and-react-testing-library)