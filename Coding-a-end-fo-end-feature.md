# Coding a end to end feature

Example: Comics list page (based on Wouter's example for journeys, UX & user stories).

## Starting points

### Let's look at the figma:

![image](https://github.com/user-attachments/assets/1aa9758d-f6d9-4a4c-b7c5-d77a5e4a3383)

### Let's check the user stories 

https://github.com/orgs/hedgefoxes/projects/7/views/1?pane=issue&itemId=76547352 

- navigate to the overview of comics
- see all comics in the collection with for each comic
  - the name
  - the series (if available)
  - the publisher

- [x] UI Create overview in figma
- [] FE create the overview page
- [] FE show a table with the comics on
- [] FE fetch data from API
- [] BE model the comics API endpoint
- [] BE fetch data from database to API endpoint
- [] BE model the comics table
- [] BE load test data in database

So: we’re not implementing the full screen - only a specific part (the list mainly).
I’m not even doing the navigation yet (it’s my first page, I don’t really “need it”

### Technical setup

Create both repos, clone them
Get a database from freesqlhosting

## Step by step

A note: front end libraries
A note: I'm going front end first - this is not the only way

### Navigate and show the page

- A route (/mycomics)
- A page with at least a title
- CSS link
- Check everything is going ok

> I'm testing every few lines of code - you should too!
> - Is my css working? (put all titles in red)
> - Is my route working (get it to output a single line)
