+++
date = '2026-04-03T04:03:17-05:00'
draft = false
title = 'The Cse 250 Search Algorithms Video'
tags = ["CSE250", "Data Structures","Video", "Search Algorithms"]
categories = ["CSE250", "Gina's Declassified"]
weight = 10
+++
![Gina's Declassified: CS Survival Guide](../images/ginas-declassified-assets/CS-survival-guide.png)
This all started because I wanted to rip a phone book in half.

About a year ago, I was brainstorming different ideas to demonstrate search algorithms to my recitation section. I had done some of my own research on different videos to play in class [^1] [^2] [^3] [^4], but I hadn’t come across anything specific to my needs in the classroom.

So, when you can’t find a resource that you’re looking for, just make your own!

I was inspired by the CS50 “Behind the Pedagogy” video [^5] where David Malan mentioned that he used to rip phone books in half to visualize the concept of Binary Search. I though that would be a great idea to do this in recitation, but it was immediately questioned due to the lack of phone books in circulation and for the expense of having to obtain phone books every single semester. So, I thought the next best thing would be to record myself ripping a phone book in half, that way we would only need to rip a phone book in half once, thus decreasing our expense of the demonstration. I was successfully able to convince my professor to do this [^6].

So, I enlisted the help of two other [^7] TA’s (Jonathan and Ronan) and the other [^7] CSE250 professor, Oliver, with help for the project. I got to work, writing the script and setting aside time to record. It was genuinely difficult to set aside time to do all of this work while in the midst of my Electrical Engineering curriculum (and the others’ CS curriculum) [^8], but, we all made it work.

Coincidentally, the algorithms review at the end of CSE250 was removed that same semester, and I was never able to show this video during recitation. I was able to get this video finished to premiere it during a final exam review session, so there are students who did get to see it, which is a win in my book. Also, the video is in 4k because I forgot to turn off the 4k setting on the camcorder, mainly because I didn’t realize that I rented a 4k camcorder in the first place. Using the school computers to edit and render the video was incredibly time consuming because it was shot in 4k, which added to the frustration of video editing. There were supposed to be fancy effects in the video, but I decided against including them, mainly due to time constraints and the frustration of every video editing software I used constantly crashing due to the excessive file size.

So, since I didn’t add the effects in the video, I’ll give a short summary of the search algorithms here.

******
## Search Algorithms Performance Test:

Oliver, the professor, asks three students to perform a search in a phone book. Whoever finishes the query first gets an A in the “class” and everyone else still searching instantly fails.

1. Jonathan [sic], the first student, uses a method with hashing and chaining to find the requested information in O(1) time [^9].
2. Gina (me), the second student, uses Binary Search to find the requested information in O(log n) time. This is still longer than Jonathan’s method, so Gina (me) still fails the query.
3. Ronan, the last student, uses Linear Search, which runs in O(n) time, and is still searching for the requested information up until the end of the video. 

Different search algorithms have different uses though, so just because a search algorithm doesn’t perform in O(1) time doesn’t make it completely useless. Some tradeoff speed for physical space, as hash tables can get pretty large on a physical storage device and can remove the ordering of data, but have a much “faster” search time. Or binary search, which really only works if your data is sorted. Hence why Binary Search (me), still fights for a B [^10]. Linear Search is easiest to implement, and can get slow when dealing with larger datasets, but is always guaranteed to work. But since this particular “test” is only measuring speed, it gets an F in this case.[^11]

[Watch The CSE250 Algorithms Video here!](https://youtu.be/oUC1vVUmTF8)

Honestly, I’m glad we went through with the video, we all had a lot of fun making it, and I know that someone might be able to look past the silliness and find something useful.

Now, before you ask, yes we have a bunch of bad takes, “bloopers”, and general shenanigans. That’s a separate video, [which I’ve also included here](https://youtu.be/Uh-qC2c6L0g)!

Go forth and be educated, I guess. Until next time!

******
### Sources & Side Notes:

[^1]: [CS50 2019 - Lecture 0 - Binary Search](https://www.youtube.com/watch?v=YzT8zDPihmc)

[^2]: [Linear Search vs. Binary Search](https://www.youtube.com/watch?v=sSYQ1H9-Vks)

[^3]: There are plenty more resources on youtube w.r.t. data structures, so I’m not going to include them all. I encourage you to look into some of these videos yourself.

[^4]: Unrelated, but I still wanted to share Nic Barker’s [Data Structures Video](https://youtu.be/KwBuV7YZido). He also has a side-project called Clay, which is a [high-performance UI layout programmed in C](https://youtu.be/DYWTw19_8r4). I recommend checking out the project.

[^5]: [The CS50 Behind the Pedagogy Video](https://youtu.be/AUnpZXaHYLo)

[^6]: He didn’t want to appear in the video because he’s camera shy, so I had to get Oliver to help me instead.

[^7]: former

[^8]: EE311 was an absolute monster of a course. That was easily the most difficult and time consuming course from my entire semester.

[^9]: In the general sense, just using a hash table with chaining would result in the bounds being O(n) and Ω(1). For the purposes of this algorithm and this video, the algorithm was able to find the query “Mike” in constant time because it happened to be the only name in that section of the phone book, which reduces the amount of material that the algorithm has to search through for that entry.

[^10]: Yes, a “B” for Binary Search.

[^11]: (Edit 4/16/26) This paragraph has been edited, because it incorrectly implied that other search methods are not actually “thorough” and might not be able to find what the user is looking for, which is an incorrect assumption to make. The original paragraph read: Different search algorithms have different uses though, so just because a search algorithm doesn’t perform in O(1) time doesn’t make it completely useless. Some trade off speed for thoroughness, or work better when adding or removing information much more frequently on top of searching for the material. Hence why Binary Search (me), still fights for a B [10]. Linear Search is easiest to implement, but can get slow when dealing with larger datasets, hence why it gets an F in this case.