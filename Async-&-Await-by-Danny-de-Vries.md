## Wat ik heb geleerd
1. Async is zodat je wacht op de data die ingeladen moet worden, ook zodat je errors kan afhandelen. Normaal gesproken gaat JavaScript een functie per keer uitvoeren, in de volgorde zoals hij in de code staat. Maar je wil niet moeten wachten als je bijvoorbeeld timeOut() gebruikt, je wil functies asynchroon uitvoeren.
2. HTTP is van zichzelf al asynchroon: je kan meerdere resources tegelijkertijd aanvragen, waardoor je een 'waterval' aan functies krijgt.
3. Call Stack: hoe functies worden uitgevoerd (hun volgorde). Dat kan je met Async bepalen.
4. Asynchroon code schrijven in JavaScript kan met Callbacks (XMLHTTPrequest), Promises (Fetch) en Async / Await (Fetch, deze is de voorkeur van ES6, the latest and greatest). Deze drie niet door elkaar heen gebruiken.
5. Promises is een object die of kan completen, of een error geven. Dit zegt, ik doe jou de belofte dat iets terugkomt. Het werkt (complete) of werkt niet (error/failure).

#### API's
1. Public: open url endpoint die gefetcht kan worden.
2. API Key: kan gefetcht worden, maar je hebt een identifier key nodig.
3. OAT (Open Authentication): Server-side geeft je een key/access token mee, en de API geeft je dan toegang.