# Droop Project Proposal
### Team Members: Daniel Ochoa, Steven Roach
### Team Name: Droop 
### Website Name: Droop 

### Description: 

The goal of this web application is to provide a fun and entertaining means for users to collaboratively create art. Users will navigate to the webpage and will be prompted with a canvas and a few words describing what they should draw. The canvas may be initially blank, or contain drawings created by other users. When finished, the user will submit their work. Later on, a new user may be prompted with the drawing recently submitted by a previous user. This new user will be asked to add another element to the canvas and submit their work when they are done. After a series of contributions have been made to this drawing, it will be submitted into a gallery for all users of this web application to view. The basic idea for the collaborative drawing is that each drawing will have a theme. For example "summer day at the beach". Then each prompt will encourage the user to draw a specific element or collection of elements to the screen until a predetermined point when the drawing will be considered finished and added to the gallery. As an example, the prompts for the beach drawing (in this order) could be water, sand, sunshine, surfer, palm tree, lifeguard, and sunbathers. 

This functionality lends itself to a certain structure for this web application. The website will have two pages, one consisting mainly of a canvas for the users to draw on and another consisting of completed pieces of artwork by others in the community. The completed works of art will be separated by the "prompt" or "scene" that they are depicting, allowing users to compare pieces of artwork that are on the same subject. 

Should we have time to go beyond the features described above we would like to add accounts for user and some metrics to each of the completed works of art in the gallery (number of views, contributors, etc). Additional features include personal metrics (number of pieces of artwork contributed to, total number of views, etc) and a personal gallery for each user. 

### Project Requirements:
The most central part of our project will be the dynamically edited HTML5 canvas where the users will create their works of art. This canvas will have to allow the users a host of drawing features including but not limited to: varying color options, varying pen thickness options, and an eraser. When the user finally submits their work of art, we will have to save it either as an image or in some other format to a database or file system. When other users are asked to contribute to working pieces of art, this image will have to be pulled from the database, hosted on the HTML5 canvas, and saved once again once completed. 

In regards to the gallery, all of the images will be pulled from the database and displayed according to the prompt that guided their creation. AJAX may be used when users filter the gallery for images of a certain prompt or to view a larger version of a drawing. 

### Team Roles and Responsibilities: 

Both members of the team will be expected to contribute to all aspects of the web application from design to front-end to backend. However in terms of areas of focus, Danny will lead the front-end aspects of the web application, while Steven will lead the backend architecture. Both members will make design decisions across all aspects of the application.

### Development Plan:

##### 4/3
Preliminary stories and wireframes completed individually and brought together as a group for discussion
##### 4/6
Layout finalized and digital markup created for the web application. The name for the website will be finalized.
##### 4/10
Basic Drawing prompts are created using paintings and pictures as inspiration. 
##### 4/13
Basic Drawing tools are created using the HTML5 canvas. Basic HTML templates and routes are created.  
##### 4/20
The client-side implementation is completed. Meaning the HTML5 canvas and drawing tools are functioning and the canvas is submittable. A page dedicated to the gallery is available and able to pull images from a database if one exists. 
##### 4/27
The server-side implementation is completed. Users are prompted with an item to draw. Users can submit their drawings. Users can view completed drawings in the gallery. 
##### 5/4
Final bugs have been ironed out and quality of life features have been added.

### Requested Support:

This team would like some advice regarding how best to store images completed by the users. Is their a specific database system that does this better than others? Is their a specific form of data compression that might be best for this type of editing and re-saving?