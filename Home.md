Welcome to the GroupManagementAppServer wiki!

Current prototype of this project can be accessed at https://mikewarren.me/YALApp/test.html

**Table of contents**
* [How this got started](#markdown-header-how-this-got-started)
* [Technologies used](#markdown-header-technologies-used)
* [High-level requirements](#markdown-header-high-level-requirements)

### How this got started

This project started yesteryear, when I was in charge of a group on campus. I was in charge of practically everything. Documents for the group were all over the place, and any communications with any fellow group members were done primarily in-person, or in Facebook group chat. I typed up summary of topics before, and for, every in-person meeting, and relevant links were posted to the Facebook group chat. Included in the links was a link to a spreadsheet for the inventory. I practically obsessed over tracking group supplies, so much that I became more of a bookkeeper than a leader. I also wanted to be able to update group supplies when they went out. There was also the issue that, since the spreadsheet was such that anyone who had the link to it could edit it, that anyone could corrupt the contents (be it someone accidentally pressing a few keys on it, or it being corrupted by malicious users or disgruntled group members). General availability, which I used to plan out in-person meetings or for group events, was also persisted via Google spreadsheet (and subject to the same problems). Something had to change. 

During the finals week, I got the chance to realize my vision for a new group/inventory management system. In my client-side web development class, I made this my final project (and of course, making up an entity and data to use for it). I kinda had late start on it, as I was busy thinking of how I would go about implementing this, as well as fabricating scenario for which to do this and all the requirements of that class project, but I, within the week I had, got a good portion of the client-side part of it up. 

Afterwards, I would, slowly but surely, go on to work more on it, with the knowledge from the courses I took (including software engineering). 

### Technologies used

This project uses the following technologies:
* **Server** - AWS EC2 server
* **Database** - AWS RDS database (MySQL database)
* **Domain** - Google domains
* **Certificate** - StartCom
* **Server-side language** - Node.js

### High-level requirements

High-level requirements for this project can be accessed [here](../blob/master/home/ec2-user/GroupManagementAppServer/documentation/requirements(high_level).docx). The link should take you to a Microsoft Word document with the requirements.