In het eerste Artikel wil ik het hebben over Object/Array Types in Typescript. 

In Typescript heb je "primitive types" wat neer komt op het typen van basic types: strings, numbers & booleans. Dit kan je op de volgende manier typen namelijk; 

**1: Boolean**
```
// On Variables

(react) const [isAuthenticated, setIsAuthenticated] = useState<boolean>(false);

(JS) let isAuthenticated: boolean = true; 
```

```
// On Functions

const checkIfAuthenticated = (isAuthenticated: boolean) => {
console.log(`Is this user Authenticated? ${isAuthenticated}`); 
}

checkIfAuthenticated(true); 
```

**2: Number** 
```
// On Variables

(react) const [ageOfUser, setAgeOfUser] = useState<number | null>(null);

(JS) let ageOfUser: number | null = null;  
```

```
// On Functions

const happyBirthdayUser = (currentUserAge: number | null) => {
 return currentUserAge + 1; 
}

happyBirthdayUser(42); 
```

**3: String**
```
// On Variables

(react) const [username, setUsername] = useState<string | null>(null);

(JS) let username: sting | null = null; 
```

```
// On Functions
const logFirstLetterOfUserName = (username: string | null) => {
 if(typeOf username === string){
    return username.splice(0);
 } else{
    return null; 
 }
}

logFirstLetterOfUsername("Tristan"); 
```

Hierboven kun je zien hoe je primitive types kan maken en hoe je deze in typscript zou declareren om juiste feedback te verwachten als een developer een variabele of function op een andere manier wilt gebruiken van hoe hij bedoeld is. Maar variabelen typen spreekt voor zich omdat je er meestal wel vanuit gaat dat een variabelen gebruikt wordt, omdat je hem anders uberhaubt niet zou aanmaken. Maar wat als je bijvoorbeeld een user profiel aan het maken bent die je van je api terug krijgt en niet zeker weet of alle values ook daadwerkelijk zijn en je niet zeker weet wat die values zijn en hoe je deze zou mogen gebruiken. 

Values in objects zijn heel flexible omdat het van alles zou kunnen zijn (wat je terug krijgt uit je dataset) denk aan arrays, numbers, promises, en meer hoe ga je hier voorzichtig mee om en hoe maak je een structuur zodat het zo duidelijk mogelijk is wat er nou daadwerkelijk wordt verwacht. Hieronder zal ik het hebben over Object Types aan de naar mijn mening meest interressante onderwerpen uit lichten: 


## Object Types

In brede zin zijn er 3 manieren waarop je een Object kan typen namelijk; 

```
// Anonymous

const congratulatePerson = (person: {name: string, courseName: string, isFinished: boolean}):string => {
 return `Congratulations: ${person.name} on finishing the ${courseName} course! `
}

congratulateUser({name: 'Tristan', 
                  courseName: 'Typescript for Starters', 
                  isFinished: true
                 }); 

```

```
// Interface

interface User {
 name: string, 
 courseName: string, 
 isFinished: boolean
}

const congratulatePerson = (person: User):string => {
 return `Congratulations: ${person.name} on finishing the ${courseName} course! `
}

congratulateUser({name: 'Tristan', 
                  courseName: 'Typescript for Starters', 
                  isFinished: true
                 }); 
```

```
// Type alias

type User = {
 name: string, 
 courseName: string, 
 isFinished: boolean
}

const congratulatePerson = (person: User): string => {
 return `Congratulations: ${person.name} on finishing the ${courseName} course! `
}

congratulateUser({name: 'Tristan', 
                  courseName: 'Typescript for Starters', 
                  isFinished: true
                 }); 
```

Hierboven zie je dus hoe je op de meest simpele manier een object kan typen en kan gebruiken in functies, dit voorbeeld is erg simpel omdat de data in het object statische is nu ga ik voorbeelden geven over hoe je de data complexer en realisticher kan typen. 


### Optional & readOnly types

Soms kan het zijn een value niet verplicht en dus optioneel is dit als dit zo is dat je dit typen met een "?" en in een ander geval kan het zijn dat een value readOnly is en niet bedoeld is om te overschrijven/aan te passen denk bijvoorbeeld aan een ID je kan dit dan typen met "readOnly" hieronder zie je een voorbeeld van een User; 

```
interface User {
 readOnly id: string, <----- readOnly value  
 name: string,
 age: number, 
 emailAddress?: string,  <----- optional value
 phoneNumber?: string, <----- optional value
 course: string, 
 isFinished: boolean, 
}

```
Een optional value betekent dus als ik een User binnen krijg zonder emailAdress dan krijg ik hier geen error van, omdat ik heb getypt dat een emailAddress optioneel is. 

En wat gebeurt er als ik een readOnly value wil aanpassen? 

```
const modifyUser = (user: User): void => {
  user.id = "123";  <---- error cannot re-assign a readOnly value;
  console.log(user.emailAddress) <----- undefined 
}
```

### Extending types

Soms kan het zijn dat je een object hebt dit bestaat uit values van een ander object met wat nieuwe values bijvoorbeeld als je een User hebt maar deze User heeft een premium account hierdoor heeft hij meer values zoals: price plan, Rewards en premium courses. Het zou zonde zijn om dit object weer te moeten typen terwijl hij best erg lijkt om de type van de User zonder premium dit kan je op deze manier oplossen. 

Dit is wat je niet wilt doen: 

```
interface User {
 readOnly id: string,  
 name: string,
 age: number, 
 emailAddress?: string,  
 phoneNumber?: string, 
 readOnly freeCourse: string,  
}

interface PremiumUser {
 readOnly id: string,  
 name: string,
 age: number, 
 emailAddress?: string,  
 phoneNumber?: string, 
 readOnly freeCourse: string, 
 pricePlan: string, 
 Rewards?: {
  beginner: boolean, 
  intermediate: boolean, 
  advanced: boolean
 }, 
 premiumCourses: string[], 
}
```

Inplaats van hierboven kan je de type "extenden": 

```
interface User {
 readOnly id: string,  
 name: string,
 age: number, 
 emailAddress?: string,  
 phoneNumber?: string, 
 readOnly freeCourse: string,  
}

interface PremiumUser extends User { 
 pricePlan: string, 
 Rewards?: {
  beginner: boolean, 
  intermediate: boolean, 
  advanced: boolean
 }, 
 premiumCourses: string[], 
}
```

Nu heb je de de nieuwe values van 'PremiumUser' met de keys van 'User' Hier kan je nog verder mee gaan door meerdere interfaces de extended in nieuwe types: 

```
interface User {
 readOnly id: string,  
 name: string,
 age: number, 
 emailAddress?: string,  
 phoneNumber?: string, 
 readOnly freeCourse: string,  
}

interface PremiumAssets { 
 pricePlan: string, 
 Rewards?: {
  beginner: boolean, 
  intermediate: boolean, 
  advanced: boolean
 }, 
 premiumCourses: string[], 
}

interface UltimateUser extends User, PremiumAssets {
 freeAcces: boolean
}
```

### Index Signatures

Het kans soms voorkomen dat je nog niet weet wat de 'key name' van een value is of moet zijn om dit toch te typen kan je gebruik maken van index signatures hiermee kan je toch nieuwe values assignen en gebruiken; 

```
type Person = {
  name: string;
  address: {
    country: string;
    city: string;
    [key: string]: any; <------- index signature
  };
};

const person: Person = {
  name: 'James',
  address: {
    country: 'Chile',
    city: 'Santiago',
  },
};

person.address.street = 'Example str. 123';
person.address.postCode = 123;
```

Dus zonder de 'street' & 'postCode' the hebben getypt kunnen we deze toch manupuleren dit komt door het gebruik van de index signature. 

### Intersection Types

Een andere manier om interfaces de extenden is met intersection types hiermee maak je een type alias doormiddel van meerder interfaces dit lijkt erg op de manier hierboven maar ziet er toch net iets anders uit. 

```
interface User {
 readOnly id: string,  
 name: string,
 age: number, 
 emailAddress?: string,  
 phoneNumber?: string, 
 readOnly freeCourse: string,  
}

interface PremiumAssets { 
 pricePlan: string, 
 Rewards?: {
  beginner: boolean, 
  intermediate: boolean, 
  advanced: boolean
 }, 
 premiumCourses: string[], 
}

type PremiumUser = User & PremiumAssets


// function anonymous 

const greetPremiumUser = (PremiumUser: User & PremiumAssets): string => {
return `Hello World! ${PremiumUser.name} your price plan is ${PremiumUser.pricePlan}!`

}
```

Hierboven is de PremiumUser Type een samenvoeging van User en de PremiumAssets die een PremiumUser heeft. 


### Generic Object Types

Wat gebeurt er als je simpelweg niet weet wat voor type een bepaald key value krijgt, wat als het kan verschillen tussen primitives zoals een string, number of boolean. Als dit het geval is kan je dit dus niet static typen maar gebruiken we iets dat een Generic Object Type heet, dit ziet er als volgt uit: 

```
interface NumberBox { <------- dit is een optie maar dit zorgt voor veel herhalingen en boilerplate interfaces
  contents: number;
}
 
interface StringBox {
  contents: string;
}
 
interface BooleanBox {
  contents: boolean;
}

```

Aangezien we op dit punt toch nog niet weten wat 'contents' inhoud zal het netter zijn om dit te declaren wanneer we dit wel zeker weten daarom zullen we 'contents' als volgt typen en later wanneer we het zeker weten declaren. 

```

interface Box<Type> { <--- <Type> Geeft aan dat dit elke van de primitive types zou kunnen zijn. (placeholder type)
  contents: Type;
}


let box: Box<string> = { contents: "hello" }; <---- De placeholder <Type> is nu een string waardoor contents nu een string kan hebben. 
```


Dit was het eerste artikel met het belangrijke onderwerp "Object Types". 

Bronnen: 

* [https://www.typescriptlang.org/docs/handbook/2/objects.html](https://www.typescriptlang.org/docs/handbook/2/objects.html)
* [https://react-typescript-cheatsheet.netlify.app/docs/basic/getting-started/hooks#usestate](https://react-typescript-cheatsheet.netlify.app/docs/basic/getting-started/hooks#usestate)
* https://bobbyhadz.com/blog/typescript-type-nested-object


