# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

Currently there's no client for the API, so first step would be to develop a client. And of course, the hypermedia part should also be implemented. Apart from that, the current API is quite restricted in terms of what information it accepts. This was done to keep the project simply enough, so the first thing would be to add some more information the API access, ex. more type of measurements, more precise location information etc. But this also depends on the use of API: would it be a general API or ex. part of a closed infrastructure with specific sensors. Also, some form of search option should be implemented, as there could be lots of measurements over the time.


---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

Would have made a continuous integration pipeline to github, so it wouldn't allow to merge any branch if test coverage and pylint score wouldn't be high enough. :smirk: That would have made us to write better code (and tests) from the beginning, but of course this kind of action could have some social impact.

Also, the communication could have been better, as now there was some situations that two people worked in the same area without knowing and thus there was some work done twice, which isn't very efficient. So the task management could have been better, and that also caused the total workload to not get distributed evenly.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

We think that the hardest part was to design the API, as it's a non-trivial task and there's lots of different ways to implement things. When the design itself is clear, the coding part is just to make things work as the design describes. We ran into some discussions that we had couple of ideas how to implement a feature, but we didn't know what the best/most right way would be to do it. We ran to these situations mostly when we were planning the API or when we were doing the ORM mappings. For example: the SensorConf model was one of these, because it doesn't have its own resource, but it's part of the sensor model. We decided to split the configuration to a different model in case the amount of configurations would grow in future.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

The course in whole is really well organized and the materials are spot-on. However, sometimes the materials were published quite late regarding to the project deadlines and that caused some gray hair, as ex. I (Risto) work in a work, where the work piles up over certain periods and some periods are more loose. And correspondingly the other way around: there were times that I wasn't able to take the course forward as all the published work was done while there would be a drive (and time) to make the course. This was even more remarkable when the 4th period started with a new set of courses and some of the team members had less time to work on this course due that. So it would be profitable to some students to have all materials and exercises available from the beginning of the course so it could be possible to do things in advance.

Also the course is very laborious compared to other courses, especially if a better grade (4 or 5) is desired.

About the project meetings: I think students should be informed via an e-mail (as it's the university's official information channel, and not every student uses the course discord or has muted the notifications) when the meetings times becomes bookable. There were sometimes we would have missed that information if we wouldn't have checked the page and noticed that the times are available. Especially as there wasn't a regular schedule when the times become bookable, as sometimes it was two weeks after the initial deadline and sometimes it was almost instantly. 

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Write the analysis and reflection | Risto Korhonen | 1,5h |
| Minor additions and changes in analysis and reflection | Veli-Matti Veijola | 0,5h |
||||
||||
||||
