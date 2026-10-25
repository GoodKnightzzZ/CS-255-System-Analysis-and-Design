# CS-255-System-Analysis-and-Design

**Southern New Hampshire University**

**Project Portfolio**

This repository contains two projects I completed for CS-255: Business Requirements and System Design. Both focus on the same client, DriverPass, but approach the project from different sides. The first involved figuring out what the client actually needed, while the second was about turning those requirements into a design that developers could eventually build.

Looking back, the biggest thing I took away from this course is that designing software involves a lot more than deciding what features to include. You have to think about how everything connects, what happens when something goes wrong, and whether the people using the system will actually find it useful.

**Project Reflection**

🔹 What was the DriverPass project, and what did the client need?

DriverPass was a company that wanted to make preparing for a driver's license a little easier. They offered driving lessons, practice exams, and different training packages, but needed a system that could bring those services together in one place. Customers would be able to purchase packages, schedule lessons, and track their progress, while employees could manage appointments, instructors, vehicles, and student information.

What made it interesting was realizing how many things needed to happen behind the scenes for those features to work. Something as simple as booking a driving lesson involves checking several different pieces of information before the appointment can actually be confirmed.

🔹 What did I do particularly well?

I think one of my stronger areas was looking at how the different parts of DriverPass would affect each other. I didn't want to design a scheduling feature that only worked under perfect circumstances. What if a vehicle was already booked? What if an instructor wasn't available? What if a student had used all their driving hours but tried to schedule another lesson?

Those kinds of questions helped me think through the requirements more carefully. I also tried to consider the different people using the system. A student checking their test scores, a secretary managing appointments, and an administrator handling accounts all need different things from the same software. Getting those differences into the design was something I paid quite a bit of attention to.

🔹 What would I change if I could revisit part of my work?

I'd go back and spend more time on the layout of my UML diagrams. Not necessarily because the information was wrong, but because I learned that including everything and making everything understandable aren't always the same thing.

Some of the diagrams became pretty crowded once I started connecting all the different processes and classes. I found myself moving things around repeatedly, trying to make the relationships easier to follow without leaving anything important out. If I were starting again, I'd sketch out a simpler layout first and build on it gradually. I'd also ask someone unfamiliar with the project to look at the diagrams before calling them finished. If they can't figure out what's happening without me explaining it, there's probably still room to improve.

🔹 How did I turn the client's needs into a system design?

I tried to look past the individual requests and figure out what would actually need to happen for each one to work. The DriverPass interview gave us a starting point, but saying that customers should be able to schedule lessons doesn't explain everything the system needs to check.

For example, a reservation needs an available instructor, an available vehicle, a time slot, and a student with enough driving hours remaining in their package. If any of those pieces are missing, the system shouldn't just accept the appointment and leave someone to sort it out later. Thinking through situations like that helped me decide what information the system needed to store and how the different parts should communicate.

I think understanding the user's needs is probably one of the most important parts of designing software. You could build something that works exactly as programmed and still end up with a system nobody enjoys using. If the design doesn't account for how people actually work, all that technical effort can end up solving the wrong problem.

🔹 How will I approach software design in the future?

I'm finding that I prefer starting with questions rather than jumping straight into a solution. Who's going to use this? What are they trying to accomplish? What happens when they make a mistake, change their mind, or do something the system wasn't expecting?

From there, breaking the requirements into smaller pieces makes the whole project easier to understand. The UML diagrams helped with that, even when creating them got frustrating. They forced me to think about connections I might have overlooked if I had gone straight into writing code.

Going forward, I'd also want to review my designs more often while I'm working on them instead of waiting until everything is put together. It's a lot easier to adjust a diagram than to discover halfway through development that two important features don't work together the way you expected.

**Portfolio Documents**

Project One — Business Requirements Document: Identifies DriverPass's business needs, system requirements, and expectations based on the client interview.

Project Two — System Design Document: Translates those requirements into UML diagrams and technical considerations for developing the system.
