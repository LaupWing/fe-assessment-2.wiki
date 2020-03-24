# Welcome to the fe-assessment-2 wiki!
Here you can find my documentation about the diffrent javascript concepts for the subject Frontend Development 2 of the Hva. Consult the table of contents to jump to diffrent topics.

**Job Story**
> When I'm single, I want to signup for an dating site easily and give my preference, So i can find my true love.

## Table of contents

## Hoisting
The real world definition of hoisting is to "raise" something. Well in javascript is hoisting something equalivant to that. Code usually read from top of the document to the bottom. So if you use some variable that is defined below where you use it at, it will cause you an error. 

**_Error: variable is not defined before using_**
```js
console.log(`${teacher} give me sufficient grade`) // teacher is undefined
const teacher = 'Janno'
```

**_Works: variable is defined before using_**
```js
const teacher = 'Janno'
console.log(`${teacher} give me sufficient grade`) // teacher is undefined
```
There are a few exceptions to this rule mainly functions but also `var` keyword for some weird reason. (as far as I know)
### Hoisting: functions
Functions are getting hoised in Javascript. What do I mean with this? Well the javascript engine reads your code and will raise (hoise) your functions to the top of the file. This means when you define your functions below where you use them it will work (unlike variables, which will cause errors).

**_Works: Function Hoisting_**
```js
getGrade()

function getGrade(){
  console.log('ONVOLDOENDE!!!')
}
```
#### And Arrow Functions?
Well arrow functions are usually stored in a variable so the rules of a variable applies here... So you have to define it first before using it!

**_Error: variable is not defined before using_**
```js
console.log(`${teacher} give me sufficient grade`) // teacher is undefined
const getGrade= ()=> console.log('ONVOLDOENDE!!!)
```