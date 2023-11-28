## Service
To deploy my site, I used Vercel. I was introduced to Vercel via my classmate Nina

## Method
I managed to link the Vercel application with my Github repository. You can see that it works at the "Code" page of my repository. In the right sidebar, at the bottom, you'll see a section called 'Deployments', which tells you what has been deployed and when. The best part of Vercel is that I only needed to configure the initial set-up: I linked my repository on their site, specified the root directory, and selected Svelte from the dropdowns of frameworks.

There were a few problems I ran into at first. For one, I've spent these last few weeks working in a directory ("my-app") that's been set up for me by Svelte. This meant that the directory included things I ultimately would not be using, such as a directory called "sverdle" which included its own +page.svelte. When attempting to deploy my site, I ran into multiple errors pointing to this directory. Upon removal of "sverdle", these errors were replaced by other errors saying that "sverdle" was missing (surprise). These errors originated from yet another directory called "about", another page that wasn't mine. When I removed that one as well, the errors dissolved and my site was deployed.

Unfortunately, that wasn't the end. My first datavisualization failed to load. This turned out to happen because of the size of my data (movies.json). I've explained how I resolved this here.

Vercel's automatic deployments assured me of safe and hands-free solutions. As I've added the final details to my project, Vercel handled the deployments for me as I pushed my changes to Github and I got to see my work come to life in real-time. I am convinced that I will be using the app in future projects as well.