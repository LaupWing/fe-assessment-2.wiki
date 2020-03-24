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