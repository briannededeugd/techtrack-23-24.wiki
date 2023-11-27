## Movies
The 'movies' json file had over 17,000 lines when I downloaded it, and this was without formatting - as formatting such a huge file took too much effort on my laptop's part. Each movie was an object with the following structure (if it had a schema, it'd look like this):

```json
[
   {
     field1: String,
     title: String,
     year: String,
     bt_score: String,
     dubious: String,
     imdbid: String,
     tmdbId: String,
     genres: Array,
     popularity: String,
     production_companies: Array,
     release_date: String,
     revenue: String,
     vote_average: String,
     vote_count: String,
     cast: Array,
     crew: Array,
     budget: String,
     cast_gender: Array,
     crew_gender: Array,
     cast_female_representation: String,
     crew_female_representation: String
    }
]
```
This data had multiple problems. For one, many numbers were actually strings, requiring me to convert them to numbers using `parseInt`. Additionally, there was a huge amount of data per object I didn't use in my data visualisation. This meant that my page took ages to load the data, and then about half a century to process that data and compute with it.

In week 6, this meant that I had some serious reforming to do. I made a Javascript file that ran the following code:

```js
import { readFileSync, writeFileSync } from "fs";

// Read the content of movies.json
const rawData = readFileSync("static/movies.json", "utf-8");
const moviesData = JSON.parse(rawData);

// Create a new array with selected properties (title, year, crew_gender)
const simplifiedMovies = moviesData.map((movie) => ({
	title: movie.title,
	year: movie.year,
	crew_gender: movie.crew_gender,
}));

// Write the simplified data to a new file
const simplifiedJson = JSON.stringify(simplifiedMovies, null, 2); // the last argument is for indentation
writeFileSync("simplified_movies.json", simplifiedJson);

console.log("Simplified data has been written to simplified_movies.json");
```

With this code, I'd made a new json file containing only the data I needed, which now looked like:

```json
[
    {
     title: String,
     year: Number,
     crew_gender: Array
    }
]
```

My site is fast as can be now, and something to definitively be proud of.

## Oscars
The Oscars data was pretty much the golden child. It loaded super fast despite its volume. Probably because its data looked like this:

```json
[
    {
     year: String,
     category: String,
     film: String,
     name: String,
     status: String,
     gender: String
    }
]
```

I only had to turn the year into a number with `parseInt`, and then it was good to go.
