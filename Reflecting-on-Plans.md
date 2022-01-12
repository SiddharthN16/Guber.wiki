This section will aim to reflect on goals and plans set during the planning phase of the project, discussing how we tackled our objectives, deliverables, assumptions and wish list.

# Objectives
This aims to reflect on the objectives set in the Software Scope Document.
## Create a **0$** web app to help cleanup our community
### Original Plan:
"Create a web app to help cleanup our community, and host it for $0, and try to finish all the key components by the deadline"
### Outcome:
We were able to create a functional web app, completed with styling, connection to a database, login features, the ability to report garbage and attain volunteering hours by submitting a proof of volunteering.<br/><br />
This was all done without having to pay any fee for hosting or storage, but it did come with limitations we addressed before, mainly lack of access to storage. Since we are using the firebase database and storage services, we are limited to 1GB of uploads a day (for storage), which should effectively withstand the daily usage of the webapp at a normal rate.<br/><br />
Moreover, we used ReactJs paired with a few packages that allowed us access to crucial APIs (which allowed access to: Firebase, Google Maps, Google Auth, Reverse Geolocation [by google], etc.)
## Store data regarding volunteers and clean up events
### Original Plan:
"Store data regarding volunteers and clean up events, to keep track of the different volunteers and the clean up events they attend in this area. Being able to store and use this information on the web, integrating it with the webapp by the deadline."
### Outcome:
Using the firebase real time database and storage services, and interacting with these resources through the firebase package allowed us to store such data, including volunteer accounts, and clean up events (including: the name of the park, location based on the latitude and longitude of the location geographically, estimate number of volunteers needed, link to image of the location).
## Provide volunteers with corresponding volunteering hours
### Original Plan:
"Provide volunteers with corresponding volunteering hours, as the web app provides them with clean up opportunities in their area."
### Outcome:
By attending events and posting the proof of attending on the web app, under the volunteer dashboard, admins are able to verify that a volunteer did in fact help with a posted report. This allows them to award the volunteers their hours based on the size of the location and the volunteers estimate listing made on an event. <br/><br />
Paired with that we created a sample hours document, referencing the overall layout of the documents that would be sent to volunteers through their emails (ones used to sign up).<br />
![Volunteer Proof of Hours](https://media.discordapp.net/attachments/885601497134534696/930834977556406292/unknown.png?width=690&height=671)
## Perform quality assurance checks
### Original Plan:
"Perform quality assurance checks upon the development of every new key feature, ensuring functionality and progressive flow of the web app, and offer a seamless user experience to the end user."
### Outcome:
Through outsourcing testing different features of the application to different students across John Fraser online, we were able to get accurate feedback on how an actual user would react to certain visual or functional features through a [a feedback form](https://forms.gle/A6ew96GvPqZ42drH9) that was also passed around. Where these features were actively considered and implemented actively over the process of receiving feedback.<br/><br />
Aside from that, by splitting up the tasks among us, we were able to do more tests to each feature on its own, such that we were able to work on a given feature until it reached a certain quality level that it was merged with the rest of the code. After testing them separately, we also tested their functionalities working together and debugged any issues that were raised.<br/><br />
Furthermore, reflecting on the SQA Process, we found it efficient to document bugs or findings from tests in google docs to quickly access the information, which allowed us to refer to them while fixing up issues or facing similar bugs. Adding on, to insure the code was understood by every member of the team, we had walk throughs of the code, where we would essentially share what we worked on describing what each script does, and its function in the program. This allowed us to spot bugs or mistakes collectively, and sped up the development process. Besides that, using react we were able to keep our code organized, separating the webpage into different pages and components with clear titles, making it easy for someone reading a script to understand what a script is for. Additionally, since we used React we were able to test each component or page separately and adding them together became very easy, and came down to importing the different components used. This played out well during testing, as we were able to formulate a better understanding of how each component could be causing bugs overall, and allowed us to have concise information on what each component does. Lastly, we implemented formal testing in a way we found useful during development, which was by sending two different versions of the website to outside testers, where some testers (that we didn't have a direct method of contacting) would access a statically hosted website, that allowed them to take their time, and we often retrieved detailed review from them. On the other hand, the other website was sent to another group of testers (those we were able to monitor; for example agreed to join a meeting and share their screen during the process or just family members), which was the actively changing website from repl.it, this allowed us to come up with quick fixes that we would note down to better implement when working on the bugs, but it gave us a sense of how a user might browse through the website by being able to monitor them.
# Deliverables
## Proof of volunteering document
We created a sample [proof of volunteering document](https://cdn.discordapp.com/attachments/885601497134534696/930828816069328966/Sample_Hours_Docuement.pdf) that is awarded by an admin after verifying the image proof a user submits after attending an event, with an admin being one of us. 
## Finished web app
We were able to finish the web app by the deadline and [host it on cloudflare](https://guber.pages.dev/), where it actively gets updated as we commit to the main branch on this git repository. It was completed with login, signup features (with and without google accounts using firebase authentication), a landing page, reporting page and volunteer dashboard, all of which paired with routing to allow for simple navigation through the pages.<br/><br />
It was also completed with a minimalistic and coherent design pallet in mind, which was often appreciated by the testers through the testing phases. These designs where often sketched on figma first, before being implemented (using css) and then adapted as we saw fit during development processes.<br /><br />
Aside from that, we initially set out to use Django or Flask (to mainly use python), but upon reflecting on the initial research and initial designs / implementations of the login, sign up and landing pages, we decided as a team switching to React Js would be our best option. As it allowed us to develop an overall better looking front-end, and gave us access to more current packages to use services we set out to use.
## Quality check reports
Given local testing and outsourced testing, we were able to form reports highlighting what was good about the website, and what needed to change / fixing. Going through this process, we had a better understanding of the limitations of some of the packages we were using, such as the firebase storage, and allowed us to improve some aspects and even make them more efficient. For example, we had two buttons on the report pages, one to upload the image and one to submit the information to the database, as there would often be a delay between when the image is uploaded to when it can be read to retrieve a link to the image in our storage. Using the testing, we were encouraged to make it one button instead for the sake of user experience, where it would wait for the image to be uploaded, then wait 1.2 seconds (tested to be best time out delay) before retrieving link to the image from storage to upload to the database.<br/>
Aside from that, as we went on, we tested the limits of our storage system to better understand it, and formed an important understanding of firebase's 1GB storage limit, which stood for 1GB of uploads per day which resets every day (at 12:00 AM Pacfic Time).<br/>
Example of quality report notes(from outsourced testing):<br />
![Feedback Report](https://media.discordapp.net/attachments/885601497134534696/930848713641951293/unknown.png)
## Design mock-ups/drafts of the web app UI
Working on the web app's UI we were able to use the Figma online tool to create mock ups and design drafts, along with using the photopea and coolors online tools which allowed us to formulate a design pallet and create our personalized logo with different designs.
<br/><img src = "https://cdn.discordapp.com/attachments/885601497134534696/930849603329359892/unknown.png" width = "500px"/>
<br/><img src = "https://media.discordapp.net/attachments/885601497134534696/930849913053544448/unknown.png" width = "500px"/>
<br/><img src = "https://media.discordapp.net/attachments/885601497134534696/930850225793429524/unknown.png" width = "500px"/>
<br/><img src = "https://media.discordapp.net/attachments/885601497134534696/930850072122507354/unknown.png" width = "500px"/>
<br/><img src = "https://media.discordapp.net/attachments/885601497134534696/930850375119032400/unknown.png" width = "500px"/>
<br/><img src = "https://media.discordapp.net/attachments/885601497134534696/930850498100219984/unknown.png" width = "500px"/>
<br/><img src = "https://media.discordapp.net/attachments/885601497134534696/930850618162172015/unknown.png" width = "500px"/>
<br/><img src = "https://cdn.discordapp.com/attachments/885601497134534696/930850780615933982/unknown.png" width = "500px"/>
<br/><img src = "https://media.discordapp.net/attachments/885601497134534696/930851185324326922/unknown.png" width = "500px">
# Assumptions
## Coherent functionality
Through user testing, unit tests, and post merge testing, we were able to ensure that the code ran smoothly when combined, and allowed for ease of access as navigation. This paid off, as scrolling around and going from one place to another was something users enjoyed during the testing. Therefore, we were able to fulfil this assumption as we worked on the project.
## Access to cloud storage services (database, storage, etc.)
Using firebase we were able to access cloud storage services, and even used google maps services free of charge (within the budget) by only using free to use resources.
## Hosting the website
By testing out different deployment methods to have our website online by the submission date, we settled for cloudflare, and were able to deploy our website on [guber.pages.dev](https://guber.pages.dev/), where it updates based on commits done to the main branch on this repository.

