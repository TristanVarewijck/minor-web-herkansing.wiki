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



