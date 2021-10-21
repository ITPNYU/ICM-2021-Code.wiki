## Week 7
### RESOURCES FROM CLASS
   - [The DOM](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/07_dom.md)
   - [createInput() and createButton()](https://editor.p5js.org/icm4.0/sketches/sYwIMMJmP)

#### TEST YOURSELF
   * [Complete worksheet](https://docs.google.com/document/d/1dIaqP1ARpwCvUxPMfsqn9q7l9MXjFmc02l0qBUy5V3I/edit?usp=sharing) and also [complete last week's worksheet](https://docs.google.com/document/d/1NisDcJnKGH0L3rs3_ATCPeUoEheLI2N_NWGr8bzm9ag/edit?usp=sharing) if you haven't already.

#### ASK
   * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

#### Questions ([example questions](Example-Questions))
   - Your questions here
   - Addison: Can you clarify the difference of "for (X of Y)" Vs the standard "for (let x = 0; x<= etc; x++)". I have been struggling with loops and getting weird results. 



### READ / WATCH
   - [Videos: Images/Video 11.1-11.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig) - Focus on videos 11.1 and 11.3
   - Chapter 7 in Getting Started with P5.js through Ex 7-9 | [Code](https://github.com/lmccart/gswp5.js-code/tree/master/07_Media)
   - [Full Resources](https://github.com/ITPNYU/ICM-2020-Media/blob/master/weeks/01_pixels.md)

*****

# Week 6
* RESOURCES FROM CLASS
   * [Week 6 in the Syllabus](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/06_objects.md)
   * [bounce()](https://editor.p5js.org/mimi/sketches/-9HUvVYSc)
   * [2 balls with 1 set of functions](https://editor.p5js.org/mimi/sketches/AkyaMhrJs)
   * [Ball class](https://editor.p5js.org/mimi/sketches/EbnAt__Qu)
   * [Array of balls](https://editor.p5js.org/mimi/sketches/puKxn4zCm)
   * [Different ways to fill an array.](https://editor.p5js.org/mimi/sketches/M5j2eqMs3)

* TEST YOURSELF
   * Optional [Worksheet](https://docs.google.com/document/d/1NisDcJnKGH0L3rs3_ATCPeUoEheLI2N_NWGr8bzm9ag/edit?usp=sharing) - You can complete it for Week 8 if you'd like.

* DO: 
   * Next week you will be presenting your own assignments. Duration: 5 minutes. Focus on what's happening in your sketch computationally. Write out what you're going to say and prepare any diagrams that will help you explain what's going on. [See my demo video](https://drive.google.com/file/d/1AmhHdLk39jlOHPu3ZlvCUivD9soA58tx/view?usp=sharing) (It is much longer than the time you will have!)
      * Give yourself time to properly demo 1 aspect of your sketch. 
      * Explain 1 thing you learned in making your sketch.  Talk about what programming concept(s) you are using (e.g. objects and arrays, nested for loops, toggle logic, portable functions) 
      * Write down what you're going to say ahead of time. Prepare diagrams to help get your point across!
   * OPTIONS FOR WHAT TO DO:
      * Mash up a couple of your past assignments. 
      * Re-factor a past sketch and make it better.
      * Design a sketch that has lots of something (balls, sheep, eyes) using either arrays or arrays and objects.
      * IF you are already working with classes/objects and arrays:
         1. Re-organize / break-down your classes into the "smallest functional units" possible.
         1. Try different ways to have your objects "communicate" with each other in some way.
      * In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

```javascript
function draw() {
  background(0);
  
  // A single object
  apple.chop();
  // Another object
  orange.peel();
  
  // Calling a function on all of the objects in an array
  for (var i = 0; i < grapes.length; i++) {
    grapes[i].pluck();
  }
}
```

* READ / WATCH
   * [Videos 8.1-8.10](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)(~2 hours)
      * There's a lot, so if it's too much new information, just focus on the basics, videos 8.1, 8.2, 8.4 (~30 minute)
   * [More resources from syllabus](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/07_dom.md)
   * p5.dom section of Chapter 13.4-13.6 in Getting Started with P5.js

* Examples
   * [Video Examples](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/08)
   * [Getting Started with p5.js Chapters 13_05 + 13_06](https://github.com/lmccart/gswp5.js-code/tree/master/13_Extend)

* ASK
   * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
 
* Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Persia -- [mideterm](https://editor.p5js.org/1375625397/sketches/gDKO8OdrW)
   * Sammy -- [Walking Through This Thing](https://sammy-ray-blog1.tumblr.com/post/664871246515879936/icm-midterm-week-6-skullduggery), [Skullduggery Midterm](https://editor.p5js.org/swankynels/sketches/oxD8WN9fW) -- Some Code is Beyond me, but I at least know what it is that's beyond me??
   * Tuan -- [icm-w6](https://wp.nyu.edu/tuan/icm-w6/), [6.00](https://editor.p5js.org/tuantinghuang/sketches/GfC41WWgk)
   * Sophia -- [Wk6 Blog](https://virtualsophia.cargo.site/ICM-week-6) , [Wk6 Project](https://editor.p5js.org/sophiambaker/sketches/NZXQsjg5w)
   * Gabe -- [Week 6 Blog](https://wp.nyu.edu/gw_itp/icm-week-6-project-pigs-can-fly/), [Pigs CAN Fly (if abducted by aliens)](https://editor.p5js.org/gwarshaw/sketches/FVj2X0AkX)
   * Yiting -- [Blog](https://yz7720.wixsite.com/website/post/eternity-version-2-0), [ETERNITY Version 2.0](https://editor.p5js.org/yz7720/sketches/CDSXJPtOr)
   * Xuan -- [Blog](https://jh7679.wixsite.com/my-site/mid-term), [midterm project](https://editor.p5js.org/jh7679/sketches/VVRoKsRA4)
   * Erin -- [Week 6 zooming faces](https://editor.p5js.org/Erintao/sketches/b63bi8tld),[Week 6 zooming faces ver.1](https://editor.p5js.org/Erintao/sketches/PINrCWmoy)
   * Chengbo -- [Week 6 Blog](https://github.com/Cb2116/Fall-2021-ICM-Sec.4/wiki/Week-6-Blog), [Week 6 Design](https://editor.p5js.org/chengboxing/sketches/2bMUJ09q4)
   * Lynn -- [Blog](https://siyangbai.wixsite.com/website/icm-week-1-copy), [WEEK 6](https://editor.p5js.org/siyangBai/sketches/ti-5nGgDcu)
   * Sarah - [Week 6 blog post](https://wp.nyu.edu/tischschoolofthearts-sarahelix/week-6-icm-present-your-work/),[disco party](https://editor.p5js.org/sarahelix/sketches/KrzzfD1Yq)
   * Lifei -- [Blog](https://lifeiwang.com/introduction-to-computational-media/blog-post-week6), [WEEK 6](https://editor.p5js.org/lifeiwww/sketches/2n_kQUguC)
   * Sharan -- [Week 6 Blog](https://sharanmohanadoss.wordpress.com/blog/) [Collect the Ball Game](https://editor.p5js.org/sharandoss/sketches/OQ2Rc58hH)
   * Addison Worthington -- [DVD bounce](https://editor.p5js.org/AddisonWorthington/sketches/zp6FvJLsK) 
   * Dorris -- [icm-w6](https://editor.p5js.org/ddong819/sketches/qmZfiqUHB)

***
 


## Week 5
* RESOURCES FROM CLASS:
   * [Functions](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/05_functions.md)
   * [Count columns](https://editor.p5js.org/mimi/sketches/hEOA0dHnG)
   * [Grid with hover effect](https://editor.p5js.org/mimi/sketches/TkLE0omxU)
   * [Every x-frames](https://editor.p5js.org/mimi/sketches/3jvjBDw6mi)
   * [Checkerboard](https://editor.p5js.org/mimi/sketches/DluD3ax6t)
   * [Bouncing ball with functions](https://editor.p5js.org/mimi/sketches/qDIt3CWyq)
   * [Portable sayHiTo() function](https://editor.p5js.org/mimi/sketches/FHa4MeH3y)

* TEST YOURSELF
   - Complete the [Worksheet](https://docs.google.com/document/d/1Ei1s9d5-E2JYA_g7UPI1nKOunNglqp1vxWUy9MpsrMc/edit?usp=sharing)

* DO: The idea this week is to explore re-organizing your code.  It is 100% legitimate to turn in a version of a previous assignment where nothing changes for the end user, but the code has been restructured.  You may, however, choose to try a new experiment from scratch. Aim to keep `setup()` and `draw()` as clean as possible, and do everything (all calculations, drawing, etc.) in functions that you create yourself. Possibilities (choose one or more): 
     - Reorganize "groups of variables" into objects. | [How to do this.](https://www.youtube.com/watch?v=-e5h4IGKZRY)
     - Break code out of `setup()` and `draw()` into functions.
     - Use a function to draw a complex design multiple times with different arguments.
     - If you are feeling ambitious, try embedding a function into an object.

* READ / WATCH
   - [Videos 2.3, 6.1-6.3, 7.1-7.7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~2h 15m)
   - [More resources and code examples](https://github.com/ITPNYU/ICM-2019-Code/blob/master/weeks/06_objects.md)
   - Getting Started with p5.js chapters 10-11

* Examples
   - [Week 4 Examples](https://github.com/ITPNYU/ICM-2021/blob/master/weeks/04_functions.md)
   - [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
   - Video Examples for [Objects](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/06) and [Arrays](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/07)
   - [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

* ASK
      * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2021-Code/wiki/Example-Questions)
   - Lifei: In the last question of the worksheet, I try to use the function I created (assigned with variable coordination multiple times) in draw(), but they always overlapped no matter how I change the location or the size of the ball. I wonder why that is keep happening.
   - Sarah: The syntax for defining a constructor a different in the videos and the books. I assume this is just a preference, but can you share if there are any pros and cons for using class Bubble () {} vs function Bubble () {} ?
   - Addison: Not a question, more a request to explain scope, specifically within objects. Ran into multiple issues with it. I understand it conceptually, but in practice I struggle with it.
   

#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other
   * Persia -- [10/06/2021 ICM](https://peixian-wu.com/10-06-2021-ICM), [week5](https://editor.p5js.org/1375625397/sketches/DhtimKU7w)
   * Sarah -- [Refactoring code into functions](https://wp.nyu.edu/tischschoolofthearts-sarahelix/week-5-icm-functions/), [bubbles to backgammon and back 2.0](https://editor.p5js.org/sarahelix/sketches/gWDtnUxKx) 
   * Doris -- [This week blog](https://yunqidong819.cargo.site/09-30-ICM),[week 5](https://editor.p5js.org/ddong819/sketches/4Q81jxcn8)
   * Gabe -- [Blog](https://wp.nyu.edu/gw_itp/icm-week-5-hw-functions/), [Week 5 Sketch](https://editor.p5js.org/gwarshaw/sketches/cOOonSFWL)
   * Erin -- [Week 5 Blog](https://erintao.com/Week5), [Week 5 re-design](https://editor.p5js.org/Erintao/sketches/ZFq5A-dkQ)
   * Yiting -- [Blog](https://yz7720.wixsite.com/website/post/using-functions-to-create-eternity), [Week 5 Design](https://editor.p5js.org/yz7720/sketches/ocgygsw5q)
   * Chengbo -- [Week 5 Blog](https://github.com/Cb2116/Fall-2021-ICM-Sec.4/wiki/Week-5-Blog), [Week 5 Design](https://editor.p5js.org/chengboxing/sketches/3ivZbixpr)
   * Lifei -- [Blog](https://lifeiwang.com/introduction-to-computational-media/blog-post-week5), [Re-design](https://editor.p5js.org/lifeiwww/sketches/k51Mbw_Mw)
   * Xuan -- [week 5](https://editor.p5js.org/jh7679/sketches/itTiYdTBP)
   * Sophia -- [Week 5 Blog](https://virtualsophia.cargo.site/ICM-Week-5) , [Week 5 sketch](https://editor.p5js.org/sophiambaker/sketches/fuzcXXH0o)
   * Sammy -- [Week 5](https://sammy-ray-blog1.tumblr.com/post/664396192795508736/week-5-icm) , [Sketchidy](https://editor.p5js.org/swankynels/sketches/1zS30z1sC)
   * Sharan -- Blog 5([Blog 5](https://wordpress.com/page/sharanmohanadoss.wordpress.com/6)), (W.I.P) [Sketch](https://editor.p5js.org/sharandoss/sketches/vN9nwEDvm)  
   * Tuan -- [icm-w5](https://wp.nyu.edu/tuan/icm-w5/), [blue-polygons](https://editor.p5js.org/tuantinghuang/sketches/siuDGX99d) 
   * Lynn -- [icm-w5](https://editor.p5js.org/siyangBai/sketches/ptibaNzj4)
   * Addison -- [Scary Scopes and Objectionable Objects](https://itpandmeaddisonworthington.wordpress.com/2021/10/07/icm-week-5-scary-scopes-and-objectionable-objects/), [Bouncing DVD class](https://editor.p5js.org/AddisonWorthington/sketches/bi5V6yYhg)
  

## Week 4
* RESOURCES FROM CLASS:
   * [Loops](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/04_loops.md)
   * [Light Switch](https://editor.p5js.org/icm4.0/sketches/WyD-qPN7S)
   * [Bouncing Ball](https://editor.p5js.org/icm4.0/sketches/UHM6hESnV)
   * [10 columns](https://editor.p5js.org/icm4.0/sketches/x77gs0Mvq)
   * [Miro](https://miro.com/app/board/o9J_lvdg6JA=/)
     
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1dRY3xa6PH6dAcuzMqGCohKeCwzrGNoPBJ8KjcTdFJoM/edit?usp=sharing)

* DO: Make something with a lot of repetition, more than you want to hand-code. You could take something you've already done where there was a lot of repetition in the code and see if you can re-write it using a loop so that instead of 28 lines of code that call rect(), you have 1 line of code calls rect() inside of a loop that goes around 28 times. How do you need to rework the way you position that rect() in order to make it work in a loop? Try creating an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), [example code](https://gist.github.com/shiffman/e683b93f5600dbb7495f)). 

* READ / WATCH
   * [Videos 5.1-5.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~40min) in the learning p5.js series.
   * Getting Started with p5.js chapters 9-10

* RUN CODE
   - [Examples for Videos 5.1-5.3](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

* ASK
      * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
      * Name (optional): Question
      * Persia: 1. what is the maximum workload of p5 editor? It seems that when the for() loop becomes larger the process can be real slow or crash. down. If I download the p5 package to create a html myself will it be faster and process more?
      * Sophia: how to use scale() in Push()/Pop() situation?
      * Addison: What exactly causes a loop crash, and is there a failsafe way to prevent them (outside of not creating loops without escapes?).
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Persia -- [09-27-2021 ICM](https://peixian-wu.com/09-27-2021-ICM), [week4-repetition](https://editor.p5js.org/1375625397/sketches/WhYjvC6gT)
   * Sammy -- [Week 4, had some trouble](https://sammy-ray-blog1.tumblr.com/post/663684994279030784/icm-week-4-had-some-trouble), [Dan's code with some more](https://editor.p5js.org/swankynels/sketches/ELT8FsZ7ps)
   * Sarah - [Week 4 blog post](https://wp.nyu.edu/tischschoolofthearts-sarahelix/week-4-icm-loops-and-lots-of-fun-patterns/), [bubbles to backgammon and back ](https://editor.p5js.org/sarahelix/sketches/3bLu7zp6V)
   * Tuan -- [ICM -W4](https://wp.nyu.edu/tuan/icm-w4/)  , [04.01](https://editor.p5js.org/tuantinghuang/sketches/LJ1ySszsi), [04.02](https://editor.p5js.org/tuantinghuang/sketches/4xkS4CvFy), [04.03](https://editor.p5js.org/tuantinghuang/sketches/hB2IoDOQq), [04.04](https://editor.p5js.org/tuantinghuang/sketches/8iUVjX4BS)
   * Lifei -- [Week 4](https://lifeiwang.com/introduction-to-computational-media/blog-post-title4-4l6df-akea8-yb874)  , [SmileyFace](https://editor.p5js.org/lifeiwww/sketches/XBFlzeVbZ)
   * Xuan -- [week 4 blog](https://jh7679.wixsite.com/my-site/week-4-blog), [week 4 design](https://editor.p5js.org/jh7679/sketches/z3FpQ8-_r)
   * Gabe -- [Week 4 Blog Post](https://wp.nyu.edu/gw_itp/icm-week-4-project-l00ps/), [Made a bunch of different versions - here's one of them](https://editor.p5js.org/gwarshaw/sketches/oFzEtu8c-)
   * Doris -- [week 4 blog](https://yunqidong819.cargo.site/09-23-ICM), [week 4 design](https://editor.p5js.org/ddong819/sketches/PeWlluNad)
   * Chengbo -- [Week 4 Blog](https://github.com/Cb2116/Fall-2021-ICM-Sec.4/wiki/Week-4-Blog), [Week 4 design](https://editor.p5js.org/chengboxing/sketches/psSMB0nGY)
   * Sophia -- [Week 4 Blog Post](https://virtualsophia.cargo.site/ICM-Week-4), [Valiant Effort](https://editor.p5js.org/sophiambaker/sketches/k5PaMqbaf)
   * Yiting -- [Week 4 Blog Post](https://yz7720.wixsite.com/website/post/play-the-record-player), [Record Player](https://editor.p5js.org/yz7720/sketches/14dWhXl_c)
   *  Sharan - [Week 4 Blog ](https://sharanmohanadoss.wordpress.com/blog/) [Random Ball Colors ](https://editor.p5js.org/sharandoss/sketches/uuuToLRuM) 
   * Erin -- [Week 4 Blog](https://erintao.com/Week4), [Week 4 Design](https://editor.p5js.org/Erintao/sketches/GoLW-d012)
   * Siyang -- [Week 4 Blog](https://siyangbai.wixsite.com/website/icm-week-1-copy), [Night of Manhattan](https://editor.p5js.org/siyangBai/sketches/8BJ4hG6qQ)
   * Addison -- [Week 4 Blog](https://itpandmeaddisonworthington.wordpress.com/2021/09/30/week-4-icm-checking-in-on-checkers/), -- [Drop Ball game (Sharan/Addison)](https://editor.p5js.org/AddisonWorthington/sketches/CWz5qrgJR)

***

# Week 3
* RESOURCES FROM CLASS:
   * [Conditionals](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/03_interaction.md)
   * [Miro](https://miro.com/app/board/o9J_lwwnLyE=/)
   * [Responsive Rectangle](https://editor.p5js.org/icm4.0/sketches/xNM24kJIw)
   * [3 Columns](https://editor.p5js.org/icm4.0/sketches/gAS0vvJZl)

* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1RRwAqwVYoXv216Dwjat3ahgky2D5RDfvr_kXoNDpZwA/edit?usp=sharing)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs as below.  Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors and the other one codes the output behaviors.) Can you swap sketches and riff off of your partner's work? You can post together or break off and complete the assignment individually. 
   * Can you tie your two ideas together with an interface control element? 
   * Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compares to interface elements we'll get for free from the browser.
   

* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~25min) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
   - Sammy: Is there a way to print something to the viewer window rather than the console? Say a varying number value next to a slider.
   - Sarah: Can we see some more examples of push() and pop() functions? Why doesn't a for loop work in the draw function (or why didn't mine?)? 
   - Addison: Is there a way to work simultaneously when working with partners on P5, or will we have to depend on simply copy pasting work?
   - Tuan - I feel like what while() can do are all included in the for()/if() function. Is there an example when it would be more appropriate to use while() than for()/if()? (or why do we need while()?)
   - Siyang: When I use the function"mouseIsPressed",the system always read several clicks. How can I make the input click only once?

 
#### Homework Links: 1 Sketch Per Pair
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Code) -- any other comments
   * Tuan -- [icm - week 3](https://wp.nyu.edu/tuan/icm-w3/), [crab game](https://editor.p5js.org/tuantinghuang/sketches/OsbVc8vrW) 
   * Persia -- [09-22-2021-ICM](https://peixian-wu.com/09-22-2021-ICM),[Digital Pet](https://editor.p5js.org/1375625397/sketches/HidC5XKbn)
   * Sarah - [blog post](https://wp.nyu.edu/tischschoolofthearts-sarahelix/week-3-icm-rule-based-animation-motion-and-interaction/) - [Erin's portrait 3.0](https://editor.p5js.org/Erintao/sketches/8T5HCXsE_),[Catch the ball](https://editor.p5js.org/Erintao/sketches/6tanTqifr)
   * Chengbo -- [Week 3 Blog](https://github.com/Cb2116/Fall-2021-ICM-Sec.4/wiki/Week-3-Blog), [Digital Pet](https://editor.p5js.org/chengboxing/sketches/wX0JwxCVm)
   * Yiting -- [Crab Game](https://yz7720.wixsite.com/website/post/let-s-play-crab-game), [crab game](https://editor.p5js.org/tuantinghuang/sketches/OsbVc8vrW) 
   * Jiaxuan -- [week 3 blog](https://jh7679.wixsite.com/my-site/week-3-blog), [opposite action](https://editor.p5js.org/jh7679/sketches/0CKFswFvg)
   * Lifei -- [blog post](https://lifeiwang.com/introduction-to-computational-media/blog-post-title-two-4l6df-akea8), [Turn the light on](https://editor.p5js.org/lifeiwww/sketches/ydbMtDfuO) 
   * Doris -- [Blog week 3](https://yunqidong819.cargo.site/09-16-ICM), [catch the ball](https://editor.p5js.org/Erintao/sketches/6tanTqifr), 
 [Erin's portrait 3.0](https://editor.p5js.org/Erintao/sketches/8T5HCXsE_)
   * Erin -- [Week 3 Blog](https://erintao.com/Week3)- [catch the ball](https://editor.p5js.org/Erintao/sketches/6tanTqifr),[Erin's portrait 3.0](https://editor.p5js.org/Erintao/sketches/8T5HCXsE_)
   * Sammy -- [Bloggidy](https://sammy-ray-blog1.tumblr.com/post/663124861354393600/icm-week-3-collab-project-ft-gabe) - [And The Crowd Goes Wild w/ Gabe](https://editor.p5js.org/swankynels/sketches/j-wGjx9bK)
 * Addison -- [Week 3 Blog](https://itpandmeaddisonworthington.wordpress.com/2021/09/23/week-3-icm-no-ifs-nands-or-bools/), - [Drop Ball game (Sharan/Addison)](https://editor.p5js.org/AddisonWorthington/sketches/CWz5qrgJR).
 * Siyang -- [blog haven't finished yet][The Opposite action](https://editor.p5js.org/siyangBai/sketches/11b9T0C7B)
 * Sophia -- [Week 3 Blog](https://virtualsophia.cargo.site/ICM-Week-3) not finished, [Turn the light on](https://editor.p5js.org/lifeiwww/sketches/ydbMtDfuO)
* Sharan -- [Drop Ball game (Sharan/Addison)](https://editor.p5js.org/AddisonWorthington/sketches/CWz5qrgJR).

# Week 2

* RESOURCES FROM CLASS:
   * [Variables](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md)
   * [Miro Board](https://miro.com/app/board/o9J_lyu076Q=/)
   * [bezier()](https://editor.p5js.org/icm4.0/sketches/7a4me3mhA)
   * [Moving to the Corner](https://editor.p5js.org/icm4.0/sketches/337OVug3_)
   * [Responsive Rectangle - Phase 1](https://editor.p5js.org/icm4.0/sketches/lqoOsJwL6)

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1pON1ysYsAR0Nrxt8bn4PkysAt1UqcZ9ibjdSmRsNeio/edit?usp=sharing) Post a url to your answers on the Google Doc.

* DO: 
   * Create a sketch that includes (all of these):
      * 1 element controlled by the mouse.
      * 1 element that changes over time, independent of the mouse.
      * 1 element that is different every time you run the sketch.
   * e.g. Try refactoring your Week 1 HW by removing all the hard-coded numbers except for createCanvas(). Have some of the elements follow the mouse. Have some move independently. Have some move at random. 
   * e.g. Do the above but change color, alpha, and/or strokeWeight instead of position. 
   * Or make something new!

* WATCH, READ, RUN CODE:
   * Watch Conditionals [3.1 - 3.4](https://thecodingtrain.com/beginners/p5js/index.html) ~1hr | [Get Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Getting Started with p5: Chapter 5 (Response). | [Get Code](https://github.com/lmccart/gswp5.js-code)
   * Go further with Transformations (Optional)
      * [Video Tutorials 9.1-9.3](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md#tutorials-transformations)
      * Getting Started with p5: Chapters 6 (Transformations) and 8.10-8.15 (More complex motion)

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
   - Sammy - How would I add a delay to a shapes movement in following the mouse? An attractive drag where it's catching up to the coordinates. Could almost be like drawing? 
   - Sammy again - Is it possible to slow down randomization? Maybe skip frames between each random call?
   - Tuan - Is it possible to group several objects and control the group as a whole? (like controlling a layer in Photoshop, without needing to deal with the objects individually in the layer.)
   - Doris - How to frame the moving elements in a small area? In my self-portrait, the line of the nose always refreshes with the background. I don’t know why?
  - Gabe - I second Tuan's question - being able to group objects would be extremely useful. Also, is there a way to batch an operation? i.e. the same shape being generated repeatedly with one parameter incrementing at x times/frame?
  - Sophia - How can I calculate the center point and assign it to ( x, y ) for each one of the differently placed circles, and use it to have them move in different directions at the same time.
  - Yiting - When I use random(r,g,b), how do I avoid to have flashing color? Give a speed to the random speed? 
  - Chengbo - How to make an arc rotate an angle randomly with a certain vertex as the center?
  - Jiaxuan - How to make the arc move along the edge of the other arc (related to my self portrait)？
  - Erin - How to control the layering position of the elements? (sometimes it does not follow the syntax order, for example, I created the face elements first, and then I create eyes, but the eyes elements are actually in the back of the last elements I just created.)
  - Sharan - I have the same question as Sophia but to add to her question, how do we move the circle within a particular boundary? In the sense, in my portrait, I was trying to bounce the pupil within the eyes boundaries and I was trying to do both the eyes together but just couldn't find a way. 
  - Addison - How can we group multiple values into a variable?
  - Sarah - Why can't I move a rectangle towards a mouse based on the x2,y2 coordinates?

#### Homework Links
   * Boaty McBoatface -- [blog post](url to blog), [zoog]
   * Persia Wu -- [09-13-2021-ICM](https://peixian-wu.com/09-13-2021-ICM), [week2 portrait redesign](https://editor.p5js.org/1375625397/sketches/XKe2Q1g4L)
   * Sammy Ray -- [ICM Week 2](https://sammy-ray-blog1.tumblr.com/post/662339044237295616/icm-week-2), [Animated Borble](https://editor.p5js.org/swankynels/sketches/2Kabt8Wgr)
   * Tuan Huang -- [ICM:W2](https://wp.nyu.edu/tuan/w2-self-portrait/), [Self Portrait W2](https://editor.p5js.org/tuantinghuang/sketches/qoB-eA08p)
   * Lifei Wang -- [Blog post week 2](https://lifeiwang.com/introduction-to-computational-media/blog-post-title-two-4l6df), [Self Portrait move](https://editor.p5js.org/lifeiwww/sketches/g-I7NqZp0)
   * Doris Dong -- [Blog week 2](https://yunqidong819.cargo.site/09-09-ICM), [Self Portrait move](https://editor.p5js.org/ddong819/sketches/tHP3Jw0Pq)
* Gabe Warshaw -- [Blog week 2](https://wp.nyu.edu/gw_itp/icm-week-2-hw/), [Self Portrait v2](https://editor.p5js.org/gwarshaw/sketches/XrngRp_C4)
* Sophia Baker -- [Blog week 2](https://virtualsophia.cargo.site/ICM-Week-2), [Self Portrait v2](https://editor.p5js.org/sophiambaker/sketches/Nq-TB-qL0)
* Yiting Zeng -- [Blog week 2](https://yz7720.wixsite.com/website/post/from-self-portrait-to-interactive-self-portrait), [Self Portrait v2](https://editor.p5js.org/yz7720/sketches/3VyBam5Hc)
* Chengbo Xing -- [Blog week 2](https://github.com/Cb2116/Fall-2021-ICM-Sec.4/wiki/Week-2-Blog), [Self Portrait Week2](https://editor.p5js.org/chengboxing/sketches/AaFpT6QT1)
* Jiaxuan Huang -- [Blog Week 2](https://jh7679.wixsite.com/my-site/week-2-blog), [moving self portrait](https://editor.p5js.org/jh7679/sketches/qm2rJWhvh)
* Erin Tao -- [Blog Week 2](https://wp.nyu.edu/tischschoolofthearts-erintao/icm/2/),[Self-portrait Ver2](https://editor.p5js.org/Erintao/sketches/uLm78jsRu)
* Sharan Mohanadoss - [Blog 2 ](Please scroll down in the blog)(https://sharanmohanadoss.wordpress.com/blog/)                          https://editor.p5js.org/sharandoss/sketches/A9kM-PLFv  
* Addison Worthington --[Blog Week 2](https://itpandmeaddisonworthington.wordpress.com/2021/09/16/variables-week-2-icm/) - [WIP of interactive rainfall thing.](https://editor.p5js.org/AddisonWorthington/sketches/XB0FTidn9)
* Siyang Bai -- [Portrait](https://editor.p5js.org/siyangBai/sketches/6GORex7aY)
* Sarah Elix - https://wp.nyu.edu/tischschoolofthearts-sarahelix/category/icm/
***

# Week 1
* RESOURCES FROM CLASS:
   * [Introduction and Drawing](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/01_intro.md)
   * [One Perfect Cube](http://www.florianjenett.de/one-perfect-cube/)
   * [setup() and draw()](https://editor.p5js.org/mimi/sketches/fgSOs3P49)
   * [Diagram of a function](https://drive.google.com/file/d/1AJ6-gtTGf0iQmlOsEnUruvwo4wcp0rur/view?usp=sharing)

* SET UP:
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.
   - Log into [a p5.js web editor account](http://alpha.editor.p5js.org) with your github account.

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1E71nEoauMOMjbGd6DRgbpebIpihuB1q9Cm7RSPQV1gk/edit?usp=sharing). Our weekly worksheet become the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create a "self" portrait using 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's an example: [Zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (You can review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2020-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - Follow the **TO THE LESSON** Link:
      - Watch *before* HW: [Videos 1.1 - 1.6](https://thecodingtrain.com/beginners/p5js/index.html)(~1h 15m)
      - Watch *after* HW: [Videos 2.1 - 2.3](https://thecodingtrain.com/beginners/p5js/index.html)(~30m) 
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
   - Persia -- Question: How do I efficiently figure out the positions of control points needed for a certain curve? Doesn't it take the direction of control point into consideration?
   - Sammy -- Similar to Persia's question, is coding a "grid" prefab or some kind of axis out of lines to help place commands a convention? Or does it start to click where the axis is for most coders?
   - Sarah -- Can you show an example of using colorMode(HSB) and HSL? 
   - Tuan -- Also following up the curve questions, is bezier() the only way to draw a curve with a fixed start and end point? Because I tried curve() and curveVertex(), which both would be affected by the movement of the other vertexes in the middle.
   - Tuan -- How to draw an ellipse filled with gradient color?
   - Doris --How to flip the pattern according to the axis of symmetry? Similar to flipping a pattern horizontally.
   - Yiting -- * Still for the arc(), if the perimeter of the circle is relevant to the start and stop point for the arc(), then why do we need to use HALF_PI, PI or QUARTER_PI? * stroke() is only for lines? And strokeWeight() is for everything else? *if you do fill(mouseX) or fill(mouseY), can you fill other colors other than black and white? 
   - Lifei -- If you wrote rect(X, A, B, C), is there any rule for the value you put into X? I've tried using a specific number and a variable like "mouseX" or "mouseX + a number", but it comes into a problem when I type in something like "mouseX > 10".
   - Gabe.1: In video 2.1, Dan added an alpha of 50 to the fill() function in order to create a time-dependent variable that decreased the opacity of the drawing the longer the mouse was held in a certain position. Why does the alpha value in the fill() function change opacity over time?
   - Gabe.2: In the self-portrait HW assignment, I tried to create a semi-circle to use as a hat. I had trouble getting it to rotate in the right orientation and locate properly. The reference documentation mentioned that rotation needed to be specified in radians, but I was unable to get it to locate properly. Can we review this?
   - Xuan: How to make the sketch as accurate as expected?
   - Siyang: How to create gradient color?
   - Sharan: Since the X and Y coordinates are based off a graph scale to accurately place an object say a rectangle, how do we accurately place these objects as intended instead of guessing the position of the objects? Is there a reference marker that can use to do this?
   - Addison: How can we create or import assets like text or 3D objects (severely jumping the gun, but interested).
   - Erin: Will the codes perform specific functions when the some numbers in the coordinates are negative?
   - Chengbo: How to set different lines and borders around one shape to different colors?
   - Sophia: How to duplicate shapes in size and location without writing them all out individually?
   - Name (optional) -- Question: Why is it that this is like this and that is like that?

### Add Your Homework
   - Persia Wu -- [09-02-2021-ICM](https://peixian-wu.com/09-02-2021-ICM), [Persia's selfportrait](https://editor.p5js.org/1375625397/sketches/Lew_Bj2Qm)
   - Sammy Ray -- [CompMedia 9/9](https://sammy-ray-blog1.tumblr.com/post/661772264442822656/compmedia-99), [Borble](https://editor.p5js.org/swankynels/sketches/wegn_94VJ) -- let's call this a representational self portrait.
   - Sarah Elix - [Computation and my interests](https://wp.nyu.edu/tischschoolofthearts-sarahelix/icm-week-1-computation-and-my-interests/), [the process of sketching in p5](https://wp.nyu.edu/tischschoolofthearts-sarahelix/icm-week-1-process-of-creating-a-sketch-in-p5/), [picassofaceme](https://editor.p5js.org/sarahelix/sketches/25KovRznA) 
   - Tuan Huang -- [Computation Interests](https://wp.nyu.edu/tuan/kicking-off/), [Self Portrait](https://wp.nyu.edu/tuan/w1-self-protrait/),  [Face in a Sky](https://editor.p5js.org/tuantinghuang/sketches/p8jJfhUwn)
  - Doris Dong-- [Computation Media](https://yunqidong819.cargo.site/09-02-ICM),[Self portrait](https://editor.p5js.org/ddong819/sketches/tHP3Jw0Pq)
  - Yiting Zeng -- [ICM Blog Post](https://yz7720.wixsite.com/website/icm-fall-2021), [Self-Portrait](https://editor.p5js.org/yz7720/sketches/c9CSfq4wI)
   - Lifei Wang -- [Computation Interests & Self-portrait process](https://lifeiwang.com/blog/icm-blog-post-icm20210907), [Self Portrait](https://editor.p5js.org/lifeiwww/sketches/mFY_HUqrH)
  - Jiaxuan Huang -- [ICM BLOG](https://jh7679.wixsite.com/my-site/week-1-blog), [Self Portrait](https://editor.p5js.org/jh7679/sketches/H-te-5wtY) 
  - Gabe: [BLOG] https://wp.nyu.edu/gw_itp/category/fall-21/icm-yin-2233/ [PORTRAIT] https://editor.p5js.org/gwarshaw/sketches/XOoywWS1R
   - Siyang Bai -- [ICM-week1](https://siyangbai.wixsite.com/website/week-1), [Lynn's Portrait](https://editor.p5js.org/siyangBai/sketches/6GORex7aY)
   - Sharan Mohanadoss -- [ICM BLOG 1] https://sharanmohanadoss.wordpress.com/blog/, Sharan https://editor.p5js.org/sharandoss/sketches/guFaggVEg
   - Erin Tao -- [ICM Week 1 Post](https://wp.nyu.edu/tischschoolofthearts-erintao/icm-week1-post/), [Erin's Self-portrait](https://editor.p5js.org/Erintao/sketches/lBJrUW3Or)
   - Addison Worthington -- [ICM week 1 post Addison W.](https://itpandmeaddisonworthington.wordpress.com/2021/09/09/icm-week-one-in-review/) [Addison's Self Portrait](https://editor.p5js.org/AddisonWorthington/sketches/-M1MGcksV)
   - Boaty McBoatface -- [blog post](url to blog), [zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS) -- any other comments
   - Chengbo Xing -- [Week 1 Blog](https://github.com/Cb2116/Fall-2021-ICM-Sec.4/wiki/Week-1-Blog), [Self Portrait](https://editor.p5js.org/chengboxing/sketches/oy-JAFS2O)
   - Sophia -- https://virtualsophia.cargo.site/ICM-Week-1 , https://editor.p5js.org/sophiambaker/sketches/fuzcXXH0o
   

*****

## Week 2

* RESOURCES FROM CLASS:
   * [Variables](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md)
   * [Miro Board](https://miro.com/app/board/o9J_lyu076Q=/)
   * [Moving to the Corner](https://editor.p5js.org/icm4.0/sketches/337OVug3_)
   * [Responsive Rectangle - Phase 1](https://editor.p5js.org/icm4.0/sketches/lqoOsJwL6)

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1pON1ysYsAR0Nrxt8bn4PkysAt1UqcZ9ibjdSmRsNeio/edit?usp=sharing) Post a url to your answers on the Google Doc.

* DO: 
   * Create a sketch that includes (all of these):
      * 1 element controlled by the mouse.
      * 1 element that changes over time, independent of the mouse.
      * 1 element that is different every time you run the sketch.
   * e.g. Try refactoring your Week 1 HW by removing all the hard-coded numbers except for createCanvas(). Have some of the elements follow the mouse. Have some move independently. Have some move at random. 
   * e.g. Do the above but change color, alpha, and/or strokeWeight instead of position. 
   * Or make something new!

* WATCH, READ, RUN CODE:
   * Watch Conditionals [3.1 - 3.4](https://thecodingtrain.com/beginners/p5js/index.html) ~1hr | [Get Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Getting Started with p5: Chapter 5 (Response). | [Get Code](https://github.com/lmccart/gswp5.js-code)
   * Go further with Transformations (Optional)
      * [Video Tutorials 9.1-9.3](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md#tutorials-transformations)
      * Getting Started with p5: Chapters 6 (Transformations) and 8.10-8.15 (More complex motion)

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
   - Sarah - Why can't I move a rectangle towards a mouse based on the x2,y2 coordinates?

#### Homework Links
   * Boaty McBoatface -- [blog post](url to blog), [zoog]
   * Sarah - https://wp.nyu.edu/tischschoolofthearts-sarahelix/category/icm/

*****



 

