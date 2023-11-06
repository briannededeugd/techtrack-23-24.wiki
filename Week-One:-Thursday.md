## Assignment one

```js
const data = [
	{
		id: 1,
		name: 'Robert',
		kaas: true,
	},
	{
		id: 2,
		name: 'Vincent',
		kaas: false,
	},
	{
		id: 3,
		name: 'Laura',
		kaas: true,
	},
]

function generateTable() {
  var entireTable = document.getElementsByTagName("table");
  var tableHeading = document.querySelector("thead tr");
  var tableBody = document.querySelector("tbody");
  
  // SELECTING THE RIGHT DATA
  
  /* keys actually represent the property names in an object, for example
  name; age; place of residence, etc. The data[0] refers to the first object
  in the data array, which also contains all properties. That's why I use
  forEach: for each property/key in the first object of data, before executing the
  function after it. */
  Object.keys(data[0]).forEach(key => {
    let newElement = document.createElement('th');
    
    // TURNING THE KEYS INTO HEADINGS
    
   /* I create a new element whose text (content) becomes the key/property name.
  With appendChild you essentially give a child to a parent at the HTML level: tableHeading
  is the parent, and the new element becomes the child. And we know that that new element
  is the table heading, and that we are making the text the key! */
	newElement.textContent = key;
	tableHeading.appendChild(newElement);
  })
  
  data.forEach(obj => {

   /* Each object must have a new row (because it goes from left to right for all three keys)
   and we can create that with createElement. That new row must become the child (remember,
   appendChild) of that entire table. */
	let tr = document.createElement('tr');
	tableBody.appendChild(tr); 
    
    // ADDING THE VALUES

    /* "for (const [key, value] of Object.entries)" says that you grab the properties and values
    of an object, and not just the values of the property (Object.keys) or value (Object.value ).
    If you were to log this you would get 'id: 5' back, for example. Then I create a new variable
    called tableData, which will be a child of the table row, and I tell its text to become the value
    from the data. */
	for (const [key, value] of Object.entries(obj)) {
		let tableData = document.createElement('td');
		tableData.textContent = value;
		tr.appendChild(tableData);
	}
})
}
 
generateTable()
```

## Assignment two

```js
const data = [
	{
		id: 1,
		name: 'ROBERT',
		kaas: false,
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
	{
		id: "2",
		name: 'viNcent',
		kaas: "true",
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
	{
		id: 3,
		name: 'laura',
		kaas: true,
		coords: {
			lat: "52.3676",
			long: "4.9041"
		}
	},
]

function generateTable() {
  
  // EDIT THE DATA
  // TURN ID'S INTO NUMBERS, CORRECTLY FORMAT NAMES
  
  const modifiedData = data.map(obj => {
    obj.id = parseInt(obj.id, 10);
    obj.name = obj.name[0].toUpperCase() + obj.name.slice(1).toLowerCase();
    obj.kaas = obj.kaas.toString();
    obj.coords = `lat: ${obj.coords.lat}, long: ${obj.coords.long}`;
    
    return obj;
    
  });
  
  
  // MAKING THE TABLE
  
	// var entireTable = document.getElementsByTagName("table");
  var tableHeading = document.querySelector("thead tr");
  var tableBody = document.querySelector("tbody");
  
  Object.keys(data[0]).forEach(key => {
    let newElement = document.createElement('th');
    
    newElement.textContent = key;
		tableHeading.appendChild(newElement);
  })
  
  data.forEach(obj => {
		let tr = document.createElement('tr');
		tableBody.appendChild(tr); 
    
    for (const [key, value] of Object.entries(obj)) {
			let tableData = document.createElement('td');
			tableData.textContent = value;
			tr.appendChild(tableData);
		}
	})
}

generateTable();
```