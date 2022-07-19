# About Just DSA CSharp

This is a project meant specifically for self taught developers who did not have the benefit of a Computer Science education. As the name implies, a basic understanding of C# is assumed, and all code implementations and examples are in C#.

## Why Yet Another Data Structures And Algorithms Course?
### The Problems
1. **The Self Taught Developer's Trap**: As a self taught developer myself, I know that a commonly taken path is that once an you have learnt **flow control**, and mastered **arrays** (or in C# their analogs as well such as  *ILists* and *IEnumerable*. Throughout this text, though not exactly the same, I'll use *List* and *Array* interchangeably to refer to all *ILists* and *IEnumerables*), and you begin to writing increasingly complex code (that actually works!), then all further learning into the background of the field of computer programming is forgotten in preference to getting down and dirty.

   I myself took this path, and was content for many years to rely on the almighty List to hold my data, and was blissfully ignorant of how to write efficient code, additionally, with the crutch that is Linq handling all my searching and sorting, C# was happy to maintain the illusion of performant code.

   But, nothing lasts forever, as datasets start growing, I found that not even Linq could save me from naively nest loops, operation on unsorted data; code that I once thought was *production* quality started bogging down programs and worse yet, in instances, programs would terminate with out of memory exceptions, the absolute total nightmare of massive technical debt.

   Pepper in the fact that other popular languages like JavaScript/TypeScript do not have anything as powerful as Linq to outsource work to, so many so-called fullstack developers doing C# on the backend will then result to poor algorithms and data handling on the frontend, resulting in a non-scalable combination of backend & frontend that will ultimately be rendered useless when it grinds to a halt.

1. **Career Stagnation**: Even if you get away with writing non-efficient code in your current job, with Computer Science and related course graduates [continuously increasing year over year](https://datausa.io/profile/cip/computer-science-110701), employers are now subject interviewees to rigorous screening to ensure that they only hire candidates who are demonstrably good at thinking through problems and solving them in the most efficient way possible.
   This means that with employers having a rich selection of knowledgeable developers to pick from, for a developer without a proper handle on data structures and algorithms, chances of move up to a better job are diminishingly small, and will doubtlessly, eventually vanish altogether.

### Possible Solutions
1. **YouTube Tutorials + A Myriad Of Other Online Websites & Courses**: There is a wealth of knowledge on internet, a lot of courses and walk-throughs. I cannot stress enough how helpful it is to have a seasoned Computer Science professional guide you on the importance of  measuring code efficiency, introduce you to new data structures past those that you're used to, and also show you the importance of sorting your data and smartly searching through it.
   If at any point you feel **Just DSA CSharp** isn't for you, please do not fail to take advantage of other similar tutorials on the internet.

1. **This Course: Just DSA CSharp**: There are three reasons why this course was created:-
   1. To learn data structures and algorithms, many developers will go with solution one above, but what they find is that, sites tended to be strong on one data structure and weak on others, they'll put out long videos on a give algorithm, and next to nothing or even literally exclude another. There are no doubt excellent courses (many of them paid but not everyone is able to afford the fees) and many developers can't find any free ones that full suit their needs. Learning DSA is by no means easy, but introducing the cognitive load of context switching brought on by jumping from site-to-site, substantially increases the learning curve, frustration and potential of a developer to give up.
   1. A secondary effect of hopping across various sites and courses results in a disjointed and unstructured acquisition of information, which makes it difficult for the developer to figure out parts complement each other, and many times, the significance of something things learnt may take days or weeks (if at all) to sink in.
   1. To capture a wide audience as possible, a lot of the courses will result to using pseudo code and pictorial representations for information delivery. While there is nothing nefarious about either, these information delivery methods require the learner to engage their imagination in visualizing the solution being presented to them. Asking an individual to visualize a data structure or algorithm that they are yet to fully grasp results in additional work for the brain, and overall results are hit-or-miss.

   With the **Just DSA CSharp** the idea is to establish a way with which ideas are introduced and explained, and steps and exercises that will allow the learner to practice topics methodically, until they are properly ingrained in them, additionally the ideas are to be presented in a structured way, such that on mastering one topic, the learner will be able to tell how it fits into earlier topics and those that come after it.
   Lastly to unburden the learner, this course is specifically targeted to C# developers, and in lieu of pseudo code & pictographs, we'll favor actual [open source executing C# code](https://github.com/nyingimaina/just-dsa-csharp/), which the developer can map 1-to-1 in their minds.

