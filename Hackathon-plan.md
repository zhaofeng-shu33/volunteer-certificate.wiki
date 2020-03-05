volunteer certificate

generalize the volunteer digital certificate from a template picture and a list of names
certificate

Generating certificates manually is tedious if the number of volunteers is big. We plan to develop a tool to ease the difficulty of project organizers in such problem. Currently we have specific project targeted at wuhan2020. That is, we can generate the electronic certificate for wuhan2020 volunteers. We plan to generalize this project to support similar cases. Our goal is to deploy a simple system online to support generating certificates given the template image and volunteer information.

existing project link: https://github.com/wuhan2020/volunteer-certificate

Background:
Organizers of large activity need to give many volunteers digital certificates;
Current cases:
1) Write each names manually;
2) Leave empty and let the volunteer to write their name;
3) Use hard-caded desktop script to write the name;

Ideas:
1) A group of programmers in wuhan2020 community has developed a system to handle their case;
2) Based on this existing system, we plan to build an online system, which allows activity organizers to generate hundreds of volunteer certificates on the fly.

Features planned in hackathon:

For organizers:
* Import customized certificate picture template;
* [Direct] Import volunteer real names;
* [Indirect] Import volunteer emails and notify volunteers to provide their real names;
* Download generated certificates or send certificates to volunteers via email;

For volunteers:
* Fill the form to provide their real name;

Technology Stack:
* Frontend
  * React app (Node.js)
  * deployed to GitHub Pages
* backend
  * Flask app (Python)
  * deployed to private server using nginx + wsgi
