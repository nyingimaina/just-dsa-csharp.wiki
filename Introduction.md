# About Just DSA CSharp

This is a project meant specifically for self taught developers who did not have the benefit of a Computer Science education. As the name implies, a basic understanding of C# is assumed, and all code implementations and examples are in C#.

## Why Yet Another Data Structures And Algorithms Tutorial?
### The Problems
1. **The Self Taught Developer's Trap**: As a self taught developer myself, I know that a commonly taken path is that once an you have learnt **flow control**, and mastered **arrays** (or in C# their analogs as well such as  *ILists* and *IEnumerable*. Throughout this text, though not exactly the same, I'll use *List* and *Array* interchangeably to refer to all *ILists* and *IEnumerables*), and you begin to writing increasingly complex code (that actually works!), then all further learning into the background of the field of computer programming is forgotten in preference to getting down and dirty.

   I myself took this path, and was content for many years to rely on the almighty List to hold my data, and was blissfully ignorant of how to write efficient code, additionally, with the crutch that is Linq handling all my searching and sorting, C# was happy to maintain the illusion of performant code.

   But, nothing lasts forever, as datasets start growing, I found that not even Linq could save me from naively nest loops, operation on unsorted data; code that I once thought was *production* quality started bogging down programs and worse yet, in instances, programs would terminate with out of memory exceptions, the absolute total nightmare of massive technical debt.

   Pepper in the fact that other popular languages like JavaScript/TypeScript do not have anything as powerful as Linq to outsource work to, so many so-called fullstack developers doing C# on the backend will then result to poor algorithms and data handling on the frontend, resulting in a non-scalable combination of backend & frontend that will ultimately be rendered useless when it grinds to a halt.

1. **Career Stagnation**: Even if you get away with writing non-efficient code in your current job, with Computer Science and related course graduates [continuously increasing year over year](https://datausa.io/profile/cip/computer-science-110701), employers are now subject interviewees to rigorous screening to ensure that they only hire candidates who are demonstrably good at thinking through problems and solving them in the most efficient way possible.
   This means that with employers having a rich selection of knowledgeable developers to pick from, for a developer without a proper handle on data structures and algorithms, chances of move up to a better job are diminishingly small, and will doubtlessly, eventually vanish altogether.

