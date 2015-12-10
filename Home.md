# Welcome to Reserver!

A CS1300 Final Project by Arjun Narayen, Marley Rafson, and Cody Yu

## Description
Reserver is a web application which makes it easy to book spaces for any kind of academic event. See "Visual Representations" section for a description of each screen.

## Reasoning
We began by sending out a survey asking people questions about their needs, thoughts, and frustrations when planning events. The results can be seen below:

![image](https://cloud.githubusercontent.com/assets/11489442/11704769/bb5974d8-9eb8-11e5-93d6-eafcfaec6b82.png)
![image](https://cloud.githubusercontent.com/assets/11489442/11704783/de264982-9eb8-11e5-838a-f08349b3a6a5.png)
![image](https://cloud.githubusercontent.com/assets/11489442/11704731/474d26b6-9eb8-11e5-9118-d72f5c2cb628.png)

We then used the results of this survey to create two personas:

Persona 1:

	Name: Meticulous Mary 
	Observations: Mary is given a couple of months notice to plan the events. She plans the events with a group of other people. She spends hours getting the details right and conferring with the people she’s planning with. Due to amount of time she’s given, she feels relaxed and not rushed by the process.
		
	Thinks: 
	1. I want to do a great job with this event.
	2. I wonder what my friends would think of this idea. 
	3. I’m glad we have so much time to plan this.

	Feels:
	1. Relaxed because of the time they have to plan this event.
	2. Excited to work with friends on this event.
	3. Some pressure to make this event great because they’re given so much time.

	Says:
	1. Hey guys, what do you think of this idea?
	2. Are we sure we want to go with fried appetizers?
	3. I can’t wait for the event!

	Does:
	1. Calls vendors unhurriedly.
	2. Takes frequent breaks from planning to socialize with friends.
	3. Makes many revisions to the event’s description.

Persona 2:

	Name: Routine Ryan 
	Observations: A portion of Ryan’s job is scheduling academic events, so it’s become a pretty mundane chore for him that he performs alone. He’s often asked to schedule these events only a couple of days in advance, but is familiar with the process so it usually only takes a couple of minutes to finish the bulk of the arrangements. However, there can be parts of the process that prevent him from being completely done, which sometimes frustrates him as his timeline is short.

	Thinks:
	1. Man, I really wish Kabob would get their act together.
	2. I’m so bored.
	3. I just want to be done organizing this thing. 

	Feels:
	1. Frustrated when he can’t finish organizing the event due to slow request approval for 		the space/facility or inefficiencies from food vendors.
	2. Rushed because he’s given short notice.
	3. Disinterested because he makes these events so often and it’s part of his job. 

	Says:
	1. Hey Kabob, can you call me back as soon as possible?
	2. Yes sir, I’ll get right on it.
	3. Thank goodness that’s done.

	Does:
	1. Calls vendors aggressively.
	2. Starts preparations immediately after given task.
	3. Shows little interest/enjoyment while organizing the events.

After the user study, we decided to take the broad event creation application idea and focus on the process of booking the event's location for a specific date and time. Our reasoning for this was that the only three tasks that 100% of users said they performed when creating an event were creating the event name, reserving a location, and specifying a date and time.

A big design decision was whether or not to make our browse functionality. In theory, you could look for locations and see their available times through the event creation workflow. However, the browse page allows you to conveniently search for and compare multiple locations. Our second persona, Routine Ryan, would probably just find a room that meets the requirements and be done with it, but our first persona, Meticulous Mary, would definitely take more time to compare different options and make a better-informed decision because she has a longer timeline and wants to do a great job with the event. To satisfy the needs of both these personas, we allow users like Routine Ryan to just go straight to "My Events" to book a location without looking around at other options, and allow users like Meticulous Mary to go to "Browse" first and make a well-informed decision about her event's venue before creating her event.

In addition to creating personas, we looked at the feedback one of our group members got from their Sitemap assignment in which they examined Brown's website, 25live. After taking user's feedback into consideration, Marley created a new sitemap for 25live that consolidated much of its functionality into a fewer number of pages: 

![image](https://cloud.githubusercontent.com/assets/11489442/11726928/ee6cc780-9f4e-11e5-86d2-003b17dfe4a3.png)

We informed our design decision by the general user flow she identified, but then took it a step further and identified that the most important pieces of functionality were Your Events, Create, and Browse:

![image](https://cloud.githubusercontent.com/assets/11489442/11726941/fc056b72-9f4e-11e5-8492-491450a188ce.png)

We streamlined and simplified the event reservation process with our site design and looked at other academic pages for inspiration and understanding of what a well designed academia-targeted webpage might look like (for example, www.yale.edu).

After deciding on what we wanted to include in our application and what aspects we wanted to focus on, we began making wireframes such as:

![image](https://cloud.githubusercontent.com/assets/11489442/11727318/3cd80202-9f51-11e5-8262-1e28c834a97c.png)
<img src="https://cloud.githubusercontent.com/assets/11489442/11727318/3cd80202-9f51-11e5-8262-1e28c834a97c.png" height="50%" width="50%">

![image](https://cloud.githubusercontent.com/assets/11489442/11727321/3f0efd96-9f51-11e5-820c-5d921481158c.png)
![image](https://cloud.githubusercontent.com/assets/11489442/11727323/420f0c34-9f51-11e5-9d97-9eecb309fe17.png)

As we built out our wireframes into high fidelity prototypes, we realized some design flaws of our site and amended them. We also thought about the topics in _The Vignelli Canon_, choosing colors that seemed trust worthy and reliable (which is how we focused on a blue/green color scheme), choosing a seriffed font because we found that it was very common amongst academic sites, and employing white space to induce a low-stress experience.

## Visual Representations
The following youtube video shows what our interface looked like when we presented on 12/08 and is what we shared in our reddit post.

https://www.youtube.com/watch?v=pGAUEkgDyqs

------

### Iterating on Feedback

We boiled down the [stranger feedback](https://github.com/codyyu45/CS1300_Final_Project/issues/1) that we received to two main points. The first was that there wasn't a help button to give struggling users more detailed instructions, and the second was an inability to share events with other people. We took the version we presented on 12/08 and iterated on it to include a help button on the "Browse" and "My Events" pages, as well as a "Share" button on the event details page. **The most recent version of our interface can be found below:**

Screen 1: Login by entering your username and password.

![image](https://cloud.githubusercontent.com/assets/11489442/11706020/017045d2-9ec3-11e5-93f6-717867d26515.png)

Screen 2: Hover over the top right icon to view whose profile this is or to logout.

![image](https://cloud.githubusercontent.com/assets/11489442/11706028/1b187db0-9ec3-11e5-94f3-634f3b6a90cb.png)

Screen 3: Search for locations by name, capacity, or other features to compare their availabilities. (see 0:21 in youtube video)

![image](https://cloud.githubusercontent.com/assets/11489442/11706129/ee3fb4b0-9ec3-11e5-8380-cfa8e0893efb.png)

Screen 4: View your upcoming events via the calendar and side panel.

![image](https://cloud.githubusercontent.com/assets/11489442/11706038/339cc1f2-9ec3-11e5-88f5-1a37a9a3f97b.png)

Screen 5: When making new events, filled out fields will automatically be reflected such that other fields only display compatible availabilities. (see 1:10 in youtube video)

![image](https://cloud.githubusercontent.com/assets/11489442/11706044/42402bb8-9ec3-11e5-8952-526554c07356.png)

Screen 6: After the fields have been filled out, clicking submit will create the new event.

![image](https://cloud.githubusercontent.com/assets/11489442/11706048/522b14ac-9ec3-11e5-8996-4439b8426ec3.png)

Screen 7: From the event details page, you may delete, edit, or share the event.

![image](https://cloud.githubusercontent.com/assets/11489442/11706072/8d6d3c48-9ec3-11e5-9745-1c40d72678da.png)
