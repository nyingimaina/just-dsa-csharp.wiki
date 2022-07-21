# Chapter 1: Efficiency
   **T**he classic definition of a machine, is *a thing that makes work easier* and the success of a machine is measured by how efficient, i.e by how much it makes the task it was built to do, easier for the human. 

It is arguable that for software engineers, hardware is the greatest machine in existence, with software coming in a close and very necessary second, and together with the user, they make up the most important work system humanity has ever built; computer systems, also variously known more colloquially as *solutions*, *platforms*, and even more loosely, *programs* and *apps*.  

As software developers, we our knowledge of hardware may be exceedingly and rightfully small, so insofar as we're concerned, our only focus on hardware shall be the concepts of **calls to the processor**, and **memory usage**.

## 1. **Calls To The Processor**
The processor is the most expensive resource in a user's computer, and every single piece of software running on the computing device is competing to be allow to use the processor for fractions of seconds. 
   Computing devices continuously run critical real-time programs such as the operating system, and device drivers (without which the computing device cannot run any other program), and as a processor can handle exactly on program at a time, in an overly simplified way, the processor creates the illusion of multiple programs running concurrently by:
   1. Continuously receiving calls from all running programs.
   1. Prioritizing each call based on how critical to the operation of the computer it is, then adding it to the appropriate position in a  queue based on the priority.
   1. Picking the next call in the queue, allow it to run for a very tiny fraction of a second, pause the call, assigning it a new priority it and placing it back in queue, near the front of the queue or the back, based on the newly assigned priority.
   1. Continuously cycling through steps **1.** to **4.** until the computer is shutdown.

**The two critical takeaways, are:**
   1. Not only is any program we write competing for the processors attention with all other running programs, the processor also gets to decide how important our program is, an whether to repeatedly give other programs preference over our program, which would translate to our program appearing slow to the user.
  1. Even when we do get access to the processor, it is only for a fleeting amount of time, before we our program is paused, and booted out to wait again for our next turn at using the processor. In reality, a few lines of code to perform what we imagine is a simple task, when compiled may need multiple _wait−process−wait_ cycles before the task completes.

As such, we as developers should have an almost religious zeal, to ensure that when we write code, it completes the tasks with as few calls to the processor as possible, and thus, with as little time in the processor's wait queue as possible, or to put it even more plainly, to be as fast as possible. This is one half of how we measure how efficient our software is.

