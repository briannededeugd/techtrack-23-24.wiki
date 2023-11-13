## What I learned 
1. Async is for you tou wait for the data to be loaded, so that you can handle errors as well. Normally, JavaScript executes one function at a time, in the order it appears in the code. But you don't want to have to wait if you use timeOut(), for example, you want to execute functions asynchronously. 
2. HTTP is inherently asynchronous: you can request multiple resources at the same time, creating a 'waterfall' of functions. 
3. Call Stack: how functions are executed (their order). You can determine this with Async. 
4. Asynchronously writing code in JavaScript is possible with Callbacks (XMLHTTPrequest), Promises (Fetch) and Async / Await (Fetch, this is the preference of ES6, the latest and greatest). Do _not_ use these three interchangeably. 
5. Promises is an object that can either complete or give an error. This tells you, I'm making you a promise that something will come back. It works (completion) or it doesn't work (error/failure). 

#### APIs 
1. Public: open url endpoint that can be fetched. 
2. API Key: can be fetched, but you need an identifier key. 
3. OAT (Open Authentication): server-side gives you a key/accesstoken, and the API then gives you access.