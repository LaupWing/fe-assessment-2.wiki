# Welcome to the fe-assessment-2 wiki!
Here you can find my documentation about the diffrent javascript concepts for the subject Frontend Development 2 of the Hva. Consult the table of contents to jump to diffrent topics.

**Job Story**
> When I'm single, I want to signup for an dating site easily and give my preference, So i can find my true love.

## Table of contents
* [Progressive Enhancement](https://github.com/LaupWing/fe-assessment-2/blob/master/docs/README.md)
* [Closure](#closure)
  * [Closure Functions within Functions](#closure-functions-within-functions)
  * [Closure in my project](#closure-in-my-project)
  * [Sources Closure](#sources-closure)
* [Hoisting](#hoisting)
  * [Hoisting: functions](#hoisting-functions)
  * [Hoisting: var](#hoisting-var)
  * [Hoisting: using un declared variables](#hoisting-using-un-declared-variables)
  * [Hoisting in my own project](#hoisting-in-my-own-project)
  * [Sources Hoisting](#sources-hoisting)
* [Scope](#scope)
  * [Global Scope](#global-scope)
  * [Local Scope](#local-scope)
  * [Scope in my own project](#scope-in-my-own-project)
  * [Sources Scope](#sources-scope)
* [Context](#context)
  * [`this` Global Scope](#this-global-scope)
  * [`new` keyword](#new-keyword)
  * [`this` in the event function](#this-in-the-event-function)
  * [`bind`, `call` and `apply`](#bind-call-and-apply)
  * [Context in my project](#context-in-my-project)
  * [Sources Context](#sources-context)

## Closure
A closure is created everytime you create an function. Creating a function enclosed the variables so that the outside scope cant reference to that variable. Only functions within that function can access the variables. Functions enclose the variables within the function.

_**Error:** global scope cant get to the variable because of function closure_
```js
function test(){
  const enclosed = 'cant get me'
}
test()
console.log(enclosed) // error
```
### Closure Functions within Functions
When you pass in a argument in a function, the inner functions will have acces to that variable (But not vice versa!!). Even when you passed the argument a much sooner in the outer function the inner function will still have acces to that argument, because the javascript engine will remember that argument.

_**Memory:** Outter function argument will be rememberd_
```js
function outerFunction(arg1){
  return function innerFunction(arg2){
     console.log(arg1, arg2)
  }
}

const outer = outerFunction("outer argument")

// Doing some other stuff

const inner = outer("inner argument") // in the console you will see "outer argument inner argument"
```

### Closure in my project
In the function below the build in `querySelector` method has acces to the agrument of the outer function named `applyTransitions`.

_**Link:** https://github.com/LaupWing/fe-assessment-2/blob/83536c1898585c83082ccf0125d1fc5b286506bc/main.js#L21_
```js
function applyTransitions(el) {
    document.querySelectorAll(el).forEach(x => x.style.transition = 'all .5s')
}
```
### Sources closure
* _Web Dev Simplified. (2019, December 3). Learn Closures In 7 Minutes. Retrieved from https://www.youtube.com/watch?v=3a0I8ICR1Vg_

## Hoisting
The real world definition of hoisting is to "raise" something. Well in javascript is hoisting something equalivant to that. Code usually read from top of the document to the bottom. So if you use some variable that is defined below where you use it at, it will cause you an error. 

_**Error:** variable is not defined before using_
```js
console.log(`${teacher} give me sufficient grade`) // teacher has to be defined
const teacher = 'Janno'
```

_**Works:** variable is defined before using_
```js
const teacher = 'Janno'
console.log(`${teacher} give me sufficient grade`) // teacher has to be defined
```
There are a few exceptions to this rule mainly functions but also `var` keyword for some weird reason. (as far as I know) Because these exceptions are getting **hoised** to the top of the document by the javascript engine. Therefore you can use functions before you even declared them.
### Hoisting: functions
Functions are getting hoised in Javascript. What do I mean with this? Well the javascript engine reads your code and will raise (hoise) your functions to the top of the file. This means when you define your functions below where you use them it will work (unlike variables, which will cause errors).

_**Works:** Function Hoisting_
```js
getGrade()

function getGrade(){
  console.log('ONVOLDOENDE!!!')
}
```
#### And functions expressions?
Well functions expressions are usually stored in a variable so the rules of a variable applies here... So you have to define it first before using it!

_**Error:** variable is not defined before using_
```js
getGrade()
const getGrade= ()=> console.log('ONVOLDOENDE!!!)
```

### Hoisting: var
Hoisting with variables is a weird one. In the older version of javascript where you would only use the `var` keyword to declare your variables, if you would use an variable before defining it, it would not throw an error. 

_**Not an Error but undefined:** variable has undefined as value instead of giving error_
```js
console.log(teacher) // undefined
var teacher = 'Janno'
``` 
It will only throw an undefined. This is because variables with they keyword `var` will get hoisted to the top with a value of undefined. In this little example below nowhere in the scope and global scope is the variable `hoisted` defined except for in the if block. As you can see the if block will only be executed when the `hoisted` variable is falsy aka not defined, but it still executes it! Why? Because of `var` hoisting

_**variable exists:** variable exists even though it isnt defined yet_
```js
function test(){
    if(!hoisted){
        console.log(hoisted)
        var hoisted = 'this is getting hoisted with value of "undefined"'
        console.log(hoisted)
    }
    console.log('runned test')
}
// OUTPUT
// undefined
// 'this is getting hoisted with value of "undefined"'
// 'runned test'
```

### Hoisting: using un declared variables
When you have not defined a variable in the current scope you are using it in neither in global scope. Javascript will create that variable in the global scope. 
What the javascript engine does is search for a declaration in the current scope you are using that variable, if it cannot find it there it will move up one level and search it there. If the engine searches all the way through the global scope and doesnt find it there it will create that variable on the global level.

_**using undeclared variable:** the undeclared variable will be created in global scope_
```js
function test(){
    x = 'test'
}
test()
console.log(x) // this is possible because x is used without ever delaring it, therefore the eninge created this var in global
```
### Hoisting in my own project
In my projects I use hoisting to keep my code clean and structural. I always save my functions in an variable aka functions expressions. So that i am forced to first declare my functions before using them. I also declare all my global variables on the top of the document so that everyone immediatly sees what the global variables are.

_**Link:** https://github.com/LaupWing/Project-Tech/blob/a267613ed83a1f1d4bc689d28fcab6518a1447e4/App/public/scripts/app.js#L1_
```js
const socket = io({transports: ['websocket'], upgrade: false});
import Matching      from './app-parts/Matching.js'
import MatchesList   from './app-parts/MatchesList.js'
import Details       from './app-parts/Details.js'
import SwitchPanel   from './app-parts/SwitchPanel.js'
import SwitchList    from './app-parts/SwitchList.js'
import Messages      from './app-parts/Messages.js'
import Mobile        from './app-parts/Mobile/Mobile.js'
import Chat          from './app-parts/Chat.js'
import deleteActives from './app-parts/utils/deleteActives.js'
import youGotAMatch  from './app-parts/youGotAMatch.js'

const init = ()=>{
    const mobile      = window.innerWidth <= 500 && new Mobile(socket)
    const matches     = new Matching(socket)
    const matchesList = new MatchesList((e)=>{
        deleteActives()
        socket.emit('show detail', e.target.id)
    }, mobile, socket)
    const chat        = new Chat(socket)
    const messages    = new Messages(socket, chat, mobile)
    const details     = new Details(socket)
    new SwitchPanel()
    new SwitchList()
    
    // Sockets
    socket.on('you got a match',         youGotAMatch)
    socket.on('sending match',           matches.renderMatch.bind(matches))
    socket.on('send matchesList',        matchesList.renderList.bind(matchesList))
    socket.on('other user accepted',     matchesList.otherUserAccepted.bind(matchesList))
    socket.on('user detail',             details.gotUserDetail.bind(details))
    socket.on('initialize chatrooms',    messages.initializeMessages.bind(messages))
    socket.on('send first chat',         messages.renderFirstMessage.bind(messages))
    socket.on('updated unread messages', messages.updateUnreadOfChat.bind(messages))
    socket.on('update chatroom in list', messages.updateChatRoomInList.bind(messages))
    socket.on('user sended msg',         chat.addMessage.bind(chat))
    socket.on('open existing chat',      chat.openExistingChat.bind(chat))
    socket.on('other user message',      chat.addMessage.bind(chat))    
}

init()
```

#### Sources Hoisting
* _Hoisting. (2020, March 9). Retrieved from https://developer.mozilla.org/en-US/docs/Glossary/Hoisting_
* _Colt Steele. (2018, December 6). WTF Is JavaScript Variable Hoisting. Retrieved from https://www.youtube.com/watch?v=j-9_15QBW2s_
* _Steve Griffith. (2019, September 24). Hoisting with var vs let (and const). Retrieved from https://www.youtube.com/watch?v=cHyydUnsaWI_

## Scope
Scope is the current context of the code execution. In which values and variables are visible for that particular code execution. So in short what variables your code at that moment have acces to. 

### Global Scope
When you define a variable on the root of your file, it will be accesible for every function (scope). 
```js
const name = 'Janno'
function sayMyNameSayMyName(){
  console.log(name)
}
sayMyNameSayMyName() // logs out Janno
```
But a very big downside of using to many global variables are name collisions. Maybe you want to use a variable called `name` in some other functions? This will lead to unexpected outcomes. 

By creating a function, if statemtents or forEach loops (basically almost everything with the use of curly braces {}), you will automatically create a new scope. In that newly created scope only that scope and the scopes inside it has acces to the variables that you define in there. You can think as the global scope as your universe but now you are creating your own planets. 

_**universe:** universe (global scope) and plantes (local scope)_
```js
// the universe aka global scope

function planetScope(){
   // planet aka local scope
}

```

### Local Scope
By creating a function you will create a local scope. In this scope only the function has acces to its variables and the functions within this function (lexical scope). In your local scope you have acces to the variables from the global scope but not vice versa. So your global scope doesnt have acces to your local scope variables.

_**global variables:** local scope has acces to global variables_
```js
const a = 'a'

function localScope(){
   console.log(a) // can log a because it is defined in global scope
}
```

_**local variables:** global scope has not access to local variables_
```js
function localScope(){
   const b = 'b'
}
console.log(b) // cannot log b because it is defined in local scope
```

### Scope in my own project
In the example below you can see that the import global variables can be used inside the `class`. But I cannot use the methods and properties of the class outside the class. Unless i have initialized it with the `new` keyword.

_**Link:** https://github.com/LaupWing/Project-Tech/blob/a267613ed83a1f1d4bc689d28fcab6518a1447e4/App/public/scripts/signup-parts/progress-bar.js#L1_
```js

import {checkDone, initValueChecks}     from './utils/utils.js'
import Warning from './FieldCheck/ProgressWarning.js'
import ProgressChecker from './utils/ProgressChecker.js'

export default class ProgressBar{
    constructor(){
        this.warning   = new Warning()
        this._bars     = document.querySelectorAll('.bar')
        this._fields   = Array.from(document.querySelectorAll('.field'))
        this._buttons  = document.querySelectorAll('form button')
        this.inputs    = document.querySelectorAll('input')
        this._progress = new ProgressChecker('mobile')
        checkDone(this._bars)
        initValueChecks()
        this._fields.forEach(field=>
            field.addEventListener('transitionend', checkDone.bind(this, this._bars))
        )
        this.inputs.forEach(input=>input.addEventListener('input', 
            this._progress.checkInput.bind(this._progress))
        ) 
        this._bars.forEach(bar=>bar.addEventListener('click', this.checkWarning.bind(this)))
    }
    checkWarning(e){
        this.warning.checkField(document.querySelector(`.step.${e.currentTarget.classList[1]}`))
    }
}
```
#### Sources Scope
* _LearnCode.academy. (2014b, July 24). Javascript Scope Tutorial - What Makes Javascript Weird...and Awesome Pt 4. Retrieved from https://www.youtube.com/watch?v=SBwoFkRjZvE_
* _Scope. (2020, February 12). Retrieved from https://developer.mozilla.org/en-US/docs/Glossary/Scope_

## Context
Context is equal what the value of `this` is in the current context of your code that is running.

### `this` Global Scope
By default if you console.log `this` in your global scope you will log out the window object. If you create an variable in the global scope in the background it attaches that variable to the window object. And if you gonna use that variable somewhere, javascripts just pasted the `window`. in front of it.

_**window object:** variable gets attached to the window object on global scope_
```js
const a = 1;
console.log(this.a) // 1
console.log(window.a) // 1
```

### `new` keyword
When creating a class object with the `new` key word, javascripts creates a new object in the background and therefore changes the context of `this`. By using the class instance as the context.

### `this` in the event function
When assigning an function to an event. The context of `this` will be changed to the element that triggers that event.

_**event function:** context of this in the function is the element_
```js
document.querySelector('#fakebox-input').addEventListener('click', test)

function test (){console.log(this)} // this is now the #fakebox-input element
```

### `bind`, `call` and `apply`
By using the `bind`, `call` and `apply` javascript methods you can change the context of this by passing the context you want to use in the first parameter of these methods.

_**bind:** change context of this_
```js
const obj = {
   text: function(){ console.log(this)} // this is now the current object
}
document.querySelector('#fakebox-input').addEventListener('click', test.bind(obj))
```
### Context in my project
In my code below  I haved the `bind` keyword to bind the `this` context back to the current class instance the code is running in. The reason why i have done that is because the `this` context will change whenever it is used inside a event listener. 

_**Link:** https://github.com/LaupWing/Project-Tech/blob/a267613ed83a1f1d4bc689d28fcab6518a1447e4/App/public/scripts/signup-parts/progress-hearth.js#L5_
```js
export default class ProgressHearth{
    constructor(){
        this.warning         = new Warning()
        this.stepsContainer  = document.querySelector('.progress')
        this.inputs          = document.querySelectorAll('input')
        this._svgs           = document.querySelectorAll('.step svg')
        this.steps           = document.querySelectorAll('.step')
        this._fields         = Array.from(document.querySelectorAll('.field'))
        this._progress       = new ProgressChecker('desktop')
        checkDone(this._svgs)
        this._fields.forEach(field=>
            field.addEventListener('transitionend', checkDone.bind(this, this._svgs))
        )
        this.inputs.forEach(input=>input.addEventListener('input', 
            this._progress.checkInput.bind(this._progress))
        ) 
        this.steps.forEach(step=>step.addEventListener('click', this.checkWarning.bind(this))) 
        initValueChecks()
    }
    checkWarning(e){
        this.warning.checkField(e.target.closest('.step'))
    }
}
```

_**change context:** changing the context of the function by binding_
```js
this._fields.forEach(field=>
      field.addEventListener('transitionend', checkDone.bind(this, this._svgs))
)
```

### Sources Context
* _302 Found. (n.d.). Retrieved March 31, 2020, from https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786_
* _LearnCode.academy. (2014c, July 25). Javascript Context Tutorial - What makes Javascript Weird...and Awesome Pt5. Retrieved from https://www.youtube.com/watch?v=fjJoX9F_F5g&t=_