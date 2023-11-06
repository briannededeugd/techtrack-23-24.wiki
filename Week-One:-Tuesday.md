## Assignment one
In assignment one, I turned strings to numbers using parseInt and base 10, which is further
explained in the code.
```js
const data = [
	1,
	2,
	"3",
	"4",
	5
]

function convertArrayStringsToNumbers() {
  /* I create a new variable in which I go through the array with .map. "item" is stated
for all items in the array. I say I want to get back: this item in base10. Base10 is
the official name for the decimal system, so numbers from 0 to 9 such as 6 or 176 or 20.
So he turns those strings in the data into a number from the decimal system. I log
that new data and then I call this entire function so that it is executed. */
	let newData = data.map(item => {
    return parseInt(item, 10);
  });
  
  console.log(newData);
}

convertArrayStringsToNumbers();
```

**Assignment two**<br>
In assignment two, I learned to turn strings into uppercase texts.
```js
const data = [
	"robert",
	"vincent",
	"lAuRa",
	"Cas",
	"wIMER",
	"rOOs"
];

function convertArrayStringsToCapitalized() {

/* New variable with the new names: from the strings I take the first letter with [0] and
make that uppercase. Then I splice the rest of the letters from the second letter with .splice(1).
Then I create a new variable from the rest of the letters and create all the letters
in it lowercase. In a new variable newNames I merge the first letter with again
the rest. */
  let newNames = data.map(namen => {
    let eersteLetter = namen[0].toUpperCase();
    let restvdLetters = namen.slice(1);
    
    let andereLetters = restvdLetters.toLowerCase();
    
    let nieuweNamen = eersteLetter + andereLetters;
    
    console.log(nieuweNamen);
  })
}

convertArrayStringsToCapitalized();
```

## Assignment three
In assignment three, I combined all new things I learned in assignment one and two. I used upper-
and lowercase, turned strings into numbers and sorted based on age.

```js
let data = [
	{
		name: "robert",
		age: "29",
		residence: "amsterdam",
		work: {
			title: "Lecturer",
			employer: "Hogeschool van Amsterdam"
		}
	},
	{
		name: "berend",
		age: "32",
		residence: "rotterdam",
		work: {
			title: "Front-end Developer",
			employer: "DEPT"
		}
	},
	{
		name: "ubaida",
		age: "26",
		residence: "Amersfoort",
		work: {
			title: "Project Manager",
			employer: "Clarify"
		}
	}
];

function transformArrOfObj() {

  // CAPITALIZE NAMES
  
  /* I first go through all the objects and grab the "name". I also say that [0] upper-
case and that uppercase letter should be added to the rest of the word. */
  data.forEach(obj => {
    obj.name = obj.name[0].toUpperCase() + obj.name.slice(1);
    // I actually want to do the same for the residence, so:
    obj.residence = obj.residence[0].toUpperCase() + obj.residence.slice(1);
  });
  
  
  // AGES TO NUMBERS
  
  /* I grab each object again and then say with obj.age that the 'age' fields become slightly different.
I take the age and turn it into a decimal. */
  data.forEach(obj => {
    obj.age = parseInt(obj.age, 10);
  });
  
  // SORT BY AGE
  
  /* each time an object is grabbed (in this case the age property of the object) and
it is compared with the age properties of other objects in the list, resulting in
is sorted. */
  data.sort((a, b) =>
            a.age - b.age);
  
  // REMOVE WORK
  const dataWithoutWork = data.map(obj => {
  // I'm creating a new object without 'work':
  const { work, ...newObj } = obj;
  return newObj;
});
  
  data = dataWithoutWork;

  console.log(data);
}

transformArrOfObj();
```