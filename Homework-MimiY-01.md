## Week 7
### RESOURCES FROM CLASS
   - [The DOM](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/07_dom.md)
   - [createInput() and createButton()](https://editor.p5js.org/icm4.0/sketches/sYwIMMJmP)

#### TEST YOURSELF
   * [Complete worksheet](https://docs.google.com/document/d/1OEA4wfko5IXrecVuMgFVR0BKr60YxnYEnVxiez3yzqo/edit?usp=sharing) and also [complete last week's worksheet](https://docs.google.com/document/d/1QcIhn1lzpGmAFhhjooJe9jRak8FEnBBdaR7oRccUUpA/edit?usp=sharing) if you haven't already.

#### ASK
   * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)

#### Questions ([example questions](Example-Questions))
   - Josephine: (From Week 6) When using for (let each of array) or for (let other of array), how can we identify an item's index number? Do we have to use for (let i = 0; i < array.length; i++) to do so?
   - Cat: I am not sure why my first question code (grid that changes colors when clicked on) is not working properly 
   - Vesper: how to manipulate the .js file on a webpage console? 

### READ / WATCH
   - [Videos: Images/Video 11.1-11.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig) - Focus on videos 11.1 and 11.3
   - Chapter 7 in Getting Started with P5.js through Ex 7-9 | [Code](https://github.com/lmccart/gswp5.js-code/tree/master/07_Media)
   - [Full Resources](https://github.com/ITPNYU/ICM-2020-Media/blob/master/weeks/01_pixels.md)

***

# Week 6
* RESOURCES FROM CLASS
   * [Week 6 in the Syllabus](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/06_objects.md)
   * [bounce()](https://editor.p5js.org/mimi/sketches/-9HUvVYSc)
   * [2 balls with 1 set of functions](https://editor.p5js.org/mimi/sketches/Df3zuXYhw)
   * [Ball class](https://editor.p5js.org/mimi/sketches/EbnAt__Qu)
   * [Array of balls](https://editor.p5js.org/mimi/sketches/puKxn4zCm)
   * [Different ways to fill an array.](https://editor.p5js.org/mimi/sketches/M5j2eqMs3)

* TEST YOURSELF
   * Optional [Worksheet](https://docs.google.com/document/d/1QcIhn1lzpGmAFhhjooJe9jRak8FEnBBdaR7oRccUUpA/edit?usp=sharing) - You can complete it for Week 8 if you'd like.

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
   * Josephine Wang -- [ICM Midterm Assignment Week 6](https://pw2257.wixsite.com/website/post/icm-midterm-assignment-week-6), [Trees](https://editor.p5js.org/josephinewang/sketches/QEVQYrPZK)
   * Cat Dinh - [Blog](https://necessary-bedbug-b49.notion.site/Midterm-7f165a6105a44763b897f6930dad1e1c),[Midterm](https://editor.p5js.org/cdd8545/sketches/BWu9lFGBu)
   * vesper guo - [midterm](https://editor.p5js.org/vesperguo/sketches/ky5cjjPBr), [blog](http://vesper-guo.com/2021/10/12/icm-week6/)
   * Oscar Durand [[Midterm]](https://editor.p5js.org/odurand13/sketches/bdKbxkZXD)[[Blog]](https://amazing-marimba-d5b.notion.site/Midterm-Watchful-Eye-b601c0facba248ae8e55597896168c8d)
   * Yang Xu (Nunu) - [Midterm](https://editor.p5js.org/nunuyangxu/sketches/Fx3oK3xqV), [blog](https://www.nunuxu.com/post/icm-midterm)
   * Ruoxiao Sun - [Midterm Ink Painting](https://editor.p5js.org/Mollysun99/sketches/ZcdNjBa2T), [Midterm Blog](https://mangrove-ptarmigan-adb.notion.site/Week-6-Midterm-Presentation-6061b227884f45888bb9c5241afd45ac)
   * Honglin Cai- [midterm](https://editor.p5js.org/HonglinCai/sketches/Zwen44GzY), [test1](https://editor.p5js.org/HonglinCai/sketches/HndZk_BM2), [test2](https://editor.p5js.org/HonglinCai/sketches/Zwen44GzY)[Blog](https://honglincaiicm.blogspot.com/2021/10/week-6-presentation.html)
   * Angel Mai -- [Week 6 - ICM](https://angel-mai.com/2021/10/18/week-6-icm-midterm/), [Midterm Sketch](https://editor.p5js.org/angelmai301/sketches/KyRMhUnoB)
   * Shuchen Xu -- [Wk6_Blog](https://confused-bronze-9f9.notion.site/Week-6-Project-5131bd7f5f4340ed82d724e1bbf28c32) , [Wk6_Project](https://editor.p5js.org/sh00chen/sketches/OXez_77GM)
   * Shanshan Bai --[cubelife](https://editor.p5js.org/baiss33/sketches/gLh5HklrY)
   * Coco Ma -- [Week 6 - ICM](https://editor.p5js.org/MidnightCo1/sketches/B98Kth8qs)
   * Nana Liao -- [ICM_Week_6](https://editor.p5js.org/cl4304/sketches/DHoKsafWR)
   * Tony Li -- [WK 6 - ICM](https://editor.p5js.org/tonyli/sketches/rYe3rni-g)

***

## Week 5
* RESOURCES FROM CLASS:
   * [Functions](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/05_functions.md)
   * [Count columns](https://editor.p5js.org/mimi/sketches/hEOA0dHnG)
   * [Grid with hover effect](https://editor.p5js.org/mimi/sketches/TkLE0omxU)
   * [Every x-frames](https://editor.p5js.org/mimi/sketches/3jvjBDw6mi)
   * [Checkerboard](https://editor.p5js.org/mimi/sketches/DluD3ax6t) | [MouseOver Checkerboard](https://editor.p5js.org/mimi/sketches/PqFUQxMZG)
   * [Bouncing ball with functions](https://editor.p5js.org/mimi/sketches/qDIt3CWyq)
   * [add) function](https://editor.p5js.org/mimi/sketches/a9ADDQ8U4)

* TEST YOURSELF
   - Complete the [Worksheet](https://docs.google.com/document/d/1h4Xr-jijVjpXGwaEBtMF2M7OWULLKAd9iT_9Knn5dD0/edit?usp=sharing)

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
   - [New object syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
   - Video Examples for [Objects](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/06) and [Arrays](https://github.com/CodingTrain/website/tree/master/Tutorials/P5JS/p5.js/07)
   - [Getting Started with p5.js Chapters 10-11](https://github.com/lmccart/gswp5.js-code)
   - [Learning Processing examples Chapters 8-9](https://github.com/shiffman/LearningProcessing-p5.js)

* ASK
      * Post at least 1 question here. [Need help on asking a question?](https://github.com/ITPNYU/ICM-2021-Code/wiki/Example-Questions)
   - Lifei: In the last question of the worksheet, I try to use the function I created (assigned with variable coordination multiple times) in draw(), but they always overlapped no matter how I change the location or the size of the ball. I wonder why that is keep happeing.
   - Sarah: The syntax for defining a constructor a different in the videos and the books. I assume this is just a preference, but can you share if there are any pros and cons for using class Bubble () {} vs function Bubble () {} ?

#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other
   * vesper guo -- [vesper's blog](http://vesper-guo.com/2021/10/05/icm-week5/), [sketch](https://editor.p5js.org/vesperguo/sketches/Fz-6U0qQC) 
   * Josephine Wang -- [Cook,Eat,Repeat](https://editor.p5js.org/josephinewang/sketches/xCZR45xAz)
   * Cat Dinh -- [sketch](https://editor.p5js.org/cdd8545/sketches/3JBVC1NH1)
   * Ruoxiao Sun -- [Week 5 HW sketch](https://editor.p5js.org/Mollysun99/sketches/8xbXCiV21), [Week 5 Blog](https://mangrove-ptarmigan-adb.notion.site/Week-5-Function-c096c591c6bf4b9e9ad87372907f4d2d)
   * Oscar Durand -- [[Sketch]](https://editor.p5js.org/odurand13/sketches/zpf5KWSvJ) 
[[Blog]](https://amazing-marimba-d5b.notion.site/Reorganizing-code-5a4b050f577345d0a618d1e4eeeca7c0)
   * Honglin Cai -- [sketch](https://editor.p5js.org/HonglinCai/sketches/CyvrGk4XK) [blog](https://honglincaiicm.blogspot.com/2021/10/week-5.html)
   * Angel Mai -- [Week 5 - ICM](Link to Blog Post), [Sketch](https://editor.p5js.org/angelmai301/sketches/p4XhlfqmJ)
   * Yang Xu (Nunu) -- [Sketch](https://editor.p5js.org/nunuyangxu/sketches/abhuTpaOC), [blog](https://www.nunuxu.com/post/week-icm)
   * Shuchen Xu -- [Sketch](https://editor.p5js.org/sh00chen/sketches/vdK4wRmoY), [Blog](https://confused-bronze-9f9.notion.site/Week-5-Group-3f9a0113f87548698bc6c2aaa17aff5b)
   * Coco Ma -- [Week 4 Sketch - My Ripped Jeans](https://editor.p5js.org/MidnightCo1/sketches/QMJDpGOxY),[Blog](https://wp.nyu.edu/tischschoolofthearts-cocom/2021/10/11/function/)
   * Tony Li -- [Week 5 Assignment](https://editor.p5js.org/tonyli/sketches/gWRkouNK1)
   * Nana Liao -- [ICM_Week_5](https://editor.p5js.org/cl4304/sketches/pN_4X5hHd)

***

## Week 4
* RESOURCES FROM CLASS:
   * [Loops](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/04_loops.md)
   * [Miro](https://miro.com/app/board/o9J_luay4kE=/)
   * [Toggle Light Switch](https://editor.p5js.org/icm4.0/sketches/WyD-qPN7S)
   * [Slider Logic in English](https://editor.p5js.org/mimi/sketches/GwIVZ02XW)
   * [Bouncing Ball](https://editor.p5js.org/mimi/sketches/4a1tJbYk6)
   * [Loopy Columns](https://editor.p5js.org/mimi/sketches/Wl3hY4SQI)
     
* TEST YOURSELF: Complete [Worksheet 4](https://docs.google.com/document/d/1y3Ojzy4PVklj9-SYHyIJdQD7RI-HL-mmAHg1QgPUH6U/edit?usp=sharing)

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
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * vesper guo -- [vesper's blog](http://vesper-guo.com/2021/09/28/icm-week4/), [sketch](https://editor.p5js.org/vesperguo/sketches/Fz-6U0qQC)    
   * Shanshan Bai -- [ICM blog](https://bedecked-hisser-73a.notion.site/05c6b4d1148c4e03a7720163182b0b31?v=699f1a6c866f48fead252c42b4bb4345), [Shanshan Bai sketch](https://editor.p5js.org/baiss33/sketches/X5eH3rYHM)
   * Ruoxiao Sun -- [Week 4 Blog](https://mangrove-ptarmigan-adb.notion.site/Week-4-Repetition-cd9ee5a8a34e4a4db60647a1f3c8dd39), [Week 4 Sketch](https://editor.p5js.org/Mollysun99/sketches/ng1eqOFNf)
   * Josephine Wang -- [ICM_Week4_Loops](https://editor.p5js.org/josephinewang/sketches/lqsb3s_JQ)
   * Honglin Cai -- [blog](https://honglincaiicm.blogspot.com/2021/10/week4.html) [assignment](https://editor.p5js.org/HonglinCai/sketches/MzB39Vznx)
   * Yang Xu (Nunu) -- [blog](https://www.nunuxu.com/post/for-loop),[ICM_Week4_HM](https://editor.p5js.org/nunuyangxu/sketches/qaqkHTgAy)
   * Oscar Durand -- [[Assignment]](https://editor.p5js.org/odurand13/sketches/xuP7xoP5M) [[Blog post]](https://www.notion.so/For-Loop-69a72ab512d74f409b916bbd399f9462)
   * Coco Ma -- [Coco's Blog Post](https://wp.nyu.edu/tischschoolofthearts-cocom/2021/10/04/icm-week-4/), [Sketch:Growing wild in Romanticism](https://editor.p5js.org/MidnightCo1/sketches/AdEuRNkng)
   * Nana Liao -- [ICM_Week_4](https://editor.p5js.org/cl4304/sketches/OdN-ZMYN8)
   * Angel Mai -- [Week 4 - ICM](https://wordpress.com/post/angel-mai.com/217), [Sketch](https://editor.p5js.org/angelmai301/sketches/p4XhlfqmJ)
   * Cat Dinh -- [sketch](https://editor.p5js.org/cdd8545/sketches/3JBVC1NH1)
   * Shuchen Xu -- [Week_4](https://editor.p5js.org/sh00chen/sketches/pCDv2FZYP),[Blog](https://confused-bronze-9f9.notion.site/Week-4-Repetition-c7c54b4af4694fa29105dd09a4337c1c)
   * Tony Li -- [Week_4_Assignment](https://editor.p5js.org/tonyli/sketches/zoFGeK9Uo)


  
***

# Week 3

* RESOURCES FROM CLASS:
   * [Conditionals](https://github.com/ITPNYU/ICM-2021-Code/blob/master/weeks/03_interaction.md)
   * [Miro](https://miro.com/app/board/o9J_lv7vsvw=/)
   * [Responsive Rectangle](https://editor.p5js.org/icm4.0/sketches/5jSDYr95w)
   * [Moving Towards The Mouse](https://editor.p5js.org/icm4.0/sketches/OXS8qp3s2)
   * [3 Columns](https://editor.p5js.org/icm4.0/sketches/gAS0vvJZl)
   * [Boolean Variables](https://editor.p5js.org/icm4.0/sketches/1kEviRwhT)
   * [Diagrams from Class](https://drive.google.com/drive/folders/1kD4onMYdWOqCmBV1fP4P3Lwm-h-U4XWa?usp=sharing)

* TEST YOURSELF: Complete [Worksheet 3](https://docs.google.com/document/d/1kL4Ew2H7jvOgOS4hnuA7eZ1sOTrkSGdCAbYMgg-zau4/edit?usp=sharing)

* DO: In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs as below.  Can you divide an idea into two parts and combine those parts?  (e.g. One of you codes the input behaviors and the other one codes the output behaviors.) Can you swap sketches and riff off of your partner's work? You can post together or break off and complete the assignment individually. 
   * Can you tie your two ideas together with an interface control element? 
   * Try making a rollover, button, or slider from scratch.  Compare your code to the [examples on github](https://github.com/ITPNYU/ICM-2015/tree/master/03_interaction/GUI).  Later we'll look at how this compares to interface elements we'll get for free from the browser.
   

* READ / WATCH
   * [Videos 4.1-4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)(~25min) in the learning p5.js series. | [Code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   * Chapter 4.5-4.13 of [Getting Started with p5.js book](http://amzn.to/2ckixCW) | [Ebook (free with NYU Library login)](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728) | [Code](https://github.com/lmccart/gswp5.js-code)

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
 
#### Homework Links: 1 Sketch Per Pair
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Code) -- any other comments
   * Vesper & Angel -- [Week 3 - ICM (Angel)](https://angel-mai.com/2021/09/24/week-3-icm/), [vesper blog](http://vesper-guo.com/2021/09/24/icm-week3/), [Group Project 1](https://editor.p5js.org/angelmai301/sketches/oS49ygfJ3)
   * Ruoxiao Sun & Yang Xu -- [Week 3 Blog (Ruoxiao)](https://mangrove-ptarmigan-adb.notion.site/Week-3-Process-of-Group-Work-03365760e3524d2cbb360889b70a9d63), [Week 3 Blog (Yang)](https://fluttering-crane-aad.notion.site/ICM-Week3-1d4f450681d444e0ac6620e12ff7b36c), [Group Project 1](https://editor.p5js.org/Mollysun99/sketches/NL4yqHXYG)
   * Cat & Tony -- [Group Project](https://editor.p5js.org/tonyli/sketches/aEakJIC19), [Blog(Tony)](https://clumsy-denim-c5f.notion.site/WK3-Dog-in-Space-311a6f41656443f7a2b7a7d252b8a654)
   * Honglin Cai & Shanshan Bai -- [Group Project](https://editor.p5js.org/baiss33/sketches/ZYF46u37i)
     [Blog Honglin](https://honglincaiicm.blogspot.com/2021/09/week3.html)
   * Oscar & Coco -- [Group Project](https://wp.nyu.edu/tischschoolofthearts-cocom/2021/09/27/icm-week-3/) ,[Blog Post (Coco)](https://editor.p5js.org/MidnightCo1/sketches/5iRVZBfmS), [[blog post Oscar]](https://amazing-marimba-d5b.notion.site/Rule-Based-Animation-Motion-and-Interaction-acfc32b7695b4993b6b88cae141fe726)
   * Josephine & Shuchen & Nana -- [Group Project - RBG Sliders](https://editor.p5js.org/josephinewang/sketches/hhsZZ6YkH), [Blog](https://confused-bronze-9f9.notion.site/Week-3-Team-Project-Slider-ecd4b17ac14f4df7a9d9c5ff8c624b6e)


***

# Week 2

* RESOURCES FROM CLASS:
   * [Variables](https://github.com/ITPNYU/ICM-2020-Code/blob/master/weeks/02_animation.md)
   * [Miro Board](hello-namespaces.glitch.me/input)
   * [curve()](https://editor.p5js.org/icm4.0/sketches/r-J9BmWIi)
   * [Moving to the Corner](https://editor.p5js.org/icm4.0/sketches/337OVug3_)
   * [Responsive Rectangle](https://editor.p5js.org/mimi/sketches/MWSZ8xqOm)

* TEST YOURSELF: 
[Worksheet](https://docs.google.com/document/d/1Ze1zJiJYuuUyCR8e7wO2ifBN2LoMyQpnA81rJICxhCY/edit?usp=sharing) Post a url to your answers on the Google Doc.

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
   - How to use conditionals to see if my mouse is off canvas?
   - How to change the refresh rate of draw()?
   - How to fix the quivering circle that follows my cursor...? (question by vesper and here is the [p5js link]( https://editor.p5js.org/vesperguo/sketches/qNLT7Khl2))
   - Do lines such as noStroke() apply to only the first shape underneath it or all shapes written underneath it?
   - Is it possible to slow down the circles (using random();)?


#### Homework Links
   * Boaty McBoatface -- [blog post](url to blog), [zoog]
   * Josephine Wang -- [Morning Meeting, a self portrait_v2.0](https://editor.p5js.org/josephinewang/sketches/MipFu1WVR)
   * Vesper Guo -- [blog](http://vesper-guo.com/2021/09/18/icm-week2/),[selfportrait](https://editor.p5js.org/vesperguo/sketches/LiDiQLQ7x)
   * Cat Dinh -- [[new art piece](https://editor.p5js.org/cdd8545/sketches/vdSHl6tw7)] [[blog](https://necessary-bedbug-b49.notion.site/Week-2-3c55d8a9f6c84a58a700701b6337edab)]
   * Honglin Cai -- [blog](https://honglincaiicm.blogspot.com/2021/09/icm-week-2.html), [self portrait](https://editor.p5js.org/HonglinCai/sketches/UW_x3JxlU)
   * Yang Xu (Nunu) -- [blog](https://fluttering-crane-aad.notion.site/ICM-Week2-3a90081203d244ccae2f812efbdfc2d9), [self portrait02](https://editor.p5js.org/nunuyangxu/sketches/L2M7l6_fd)
   * Ruoxiao Sun -- [Process of Improving Self Portrait](https://mangrove-ptarmigan-adb.notion.site/Week-2-Progress-of-Improving-Self-Portrait-0ec14d547b5543d38f5f72f723875553), [Improving Self Portrait](https://editor.p5js.org/Mollysun99/sketches/tzjB5tRBND)
   * Rongyu Li(Tony) --[improved self-portrait](https://editor.p5js.org/tonyli/sketches/px3fmYict), [blog](https://clumsy-denim-c5f.notion.site/WK2-afed0df719894cbda8980194df1cd08e)
   * Shanshan Bai--[animated self-portrait](https://editor.p5js.org/baiss33/sketches/HtkudA2z5)
   * Angel Mai -- [ICM - Week 2](https://angel-mai.com/2021/09/20/icm-week-2/), [tyra](https://editor.p5js.org/angelmai301/sketches/qXZEdteo3)
   * Oscar Durand -- [[new sketch]](https://editor.p5js.org/odurand13/sketches/rhpAZCS_O) [[blog]](https://amazing-marimba-d5b.notion.site/Week-2-bc0be5f857e94f5c808da91d60f79f9e)
   * Coco Ma --- [ICM - Week 2](https://editor.p5js.org/MidnightCo1/sketches/Xld6Pa9Ea),[Blog](https://wp.nyu.edu/tischschoolofthearts-cocom/2021/09/20/icm-week-2/)
   * Shuchen Xu --- [Wk2_Blog](https://confused-bronze-9f9.notion.site/Week2_Animate_Self-portrait-bfd3be5643274569ab48fe4aa6f04d57), [New_Self_Portrait](https://editor.p5js.org/sh00chen/sketches/2JENxWblH)
   * Nana Liao --- [ICM_Week2_new_sketch](https://editor.p5js.org/cl4304/sketches/EvBHjwz0n)

***
# Week 1
* RESOURCES FROM CLASS:

* SET UP:
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.
   - Log into [a p5.js web editor account](http://alpha.editor.p5js.org) with your github account.

* DO:
   - [Complete this worksheet](https://docs.google.com/document/d/1dpQvozQqGMOzmP2dGeI5TdbxmkXrswI5QHIWxsAYdJE/edit?usp=sharing). Our weekly worksheet become the basis for the next class. You must be logged in with your NYU account to access the worksheet.
   - Create a "self" portrait using 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's an example: [Zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (You can review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2020-Code/wiki/Inspiration)). In the same post (or a new one), document the process of creating your sketch. What pitfalls did you run into? What could you not figure out how to do? How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - Follow the **TO THE LESSON** Link:
      - Watch *before* HW: [Videos 1.1 - 1.6](https://thecodingtrain.com/beginners/p5js/index.html)(~1h 15m)
      - Watch *after* HW: [Videos 2.1 - 2.3](https://thecodingtrain.com/beginners/p5js/index.html)(~30m) 
   - If you prefer books, Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW) cover the same material. Log into the NYU network [to read it for free](https://ebookcentral.proquest.com/lib/nyulibrary-ebooks/detail.action?docID=4333728).

* ASK
   - Post at least 1 question below. [Examples of good questions...](https://github.com/ITPNYU/ICM-2019-Code/wiki/Example-Questions)
   - Name (optional) -- Question: Why is it that this is like this and that is like that?
   - In what situations do you initialize a variable as you are declaring it, i.e., let circleX = 0; function setup() {?
   - How to see my curser's real-time coordinates on my canvas?

### Add Your Homework
   - Boaty McBoatface -- [blog post](url to blog), [zoog](https://editor.p5js.org/mimiyin/sketches/SiMFwzSGS) -- any other comments
   - Angel Mai -- [ICM - Week 1](https://angel-mai.com/2021/09/12/icm-week-1/), [tyra](https://editor.p5js.org/angelmai301/sketches/_1BDgyyJ0)
   - Oscar Durand –– [[blog post](https://amazing-marimba-d5b.notion.site/Week-1-2cee599826e54ad7b93354b79553096b)] ([url to blog](https://amazing-marimba-d5b.notion.site/ICM-33ce37c3356842f2978a3f57d2f8788c)), [[oscar](https://editor.p5js.org/odurand13/sketches/tku9ADDZY)]
   - Josephine Wang -- [ICM Assignment Week 1](https://pw2257.wixsite.com/website/post/icm-assignment-week-1), [Morning Meeting, a self portrait](https://editor.p5js.org/josephinewang/sketches/ayTt16wjK)
   - vesper guo [ICM blog](http://vesper-guo.com/category/icm/), [self portrait](https://editor.p5js.org/vesperguo/sketches/LiDiQLQ7x) -- Q: When I created the same function twice (both are draw) with different arguments within, it only shows commands from the second function draw(), why not both?
   - Ruoxiao Sun -- [ICM Wk1 HW](https://mangrove-ptarmigan-adb.notion.site/Week-1-How-computation-applies-to-my-interests-903a6421f385439e9eb2f60ab5ea3f0e), [Process of Self Portrait](https://mangrove-ptarmigan-adb.notion.site/Week-1-Progress-of-Self-Portrait-c6c082e003f54c10a5b4133a4343904f), [Self Portrait](https://editor.p5js.org/Mollysun99/sketches/S0qPn43Ma) -- Q: how do I know the accurate position of control points for curve()? How can I show different thicknesses in one line？
   - Cat Dinh -- [Week 1](https://necessary-bedbug-b49.notion.site/Week-1-b66028aca45249a88f3c0bd147feadb9), [Self Portrait](https://editor.p5js.org/cdd8545/sketches/fhAz51Q2r)
   - Honglin Cai -- [ICM-Week 1]( https://honglincaiicm.blogspot.com/2021/09/week-1-blog.html), [Self Portrait](https://editor.p5js.org/HonglinCai/sketches/UW_x3JxlU)
   - Coco Ma ---[Blog Post Week 1](https://wp.nyu.edu/tischschoolofthearts-cocom/2021/09/13/icm-week-1/), [Self Portrait](https://editor.p5js.org/MidnightCo1/sketches/Xld6Pa9Ea)
   - Shuchen Xu ---[Blog Wk 1](https://confused-bronze-9f9.notion.site/Wk-1-9d4d137482944ae8858ee7b7ff9e1cdb), [Self Portrait](https://editor.p5js.org/sh00chen/sketches/vJ0f_LHE7) Q:What is the order of the points for curve()? What is the logic behind curve()?
   - Yang Xu (Nunu) ---[ICM-Week1]( https://fluttering-crane-aad.notion.site/ICM-Week1-39957ea4828f4a6bacb9434de4c8c737), [Self Portrait](https://editor.p5js.org/nunuyangxu/sketches/7oqE83IzA)
   - Chensu(Nana) Liao - [blog](https://wp.nyu.edu/tischschoolofthearts-itp_nanaliao/2021/09/13/icm_hw_1/), [portrait](https://editor.p5js.org/cl4304/sketches/kmugDCG_b)
   - Shanshan Bai ---[[self-portrait]](https://editor.p5js.org/baiss33/sketches/X9bXbKchN)，[Blog](https://baishanshan.blogspot.com)
   - Tony Li ---[Self-Portrait](https://editor.p5js.org/tonyli/sketches/px3fmYict), [Blog](https://www.notion.so/WK1-Self-Portrait-585b1afb0bf84b06b5ff7598900b2ca6)

***

