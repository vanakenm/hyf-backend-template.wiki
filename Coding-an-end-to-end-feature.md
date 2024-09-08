# Coding a end to end feature

Example: Comics list page (based on Wouter's example for journeys, UX & user stories).

## Starting points

### Let's look at the figma:

![image](https://github.com/user-attachments/assets/1aa9758d-f6d9-4a4c-b7c5-d77a5e4a3383)

> Design for mobile vs desktop
> - pick one, stick to it
> - your browser can simulate a phone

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

> Note: front end libraries
> Note: I'm going front end first - this is not the only way. I like it as it can helps figuring out what we really need from the API and even the database - also to *only* create what we need


### Navigate and show the page

> Q: Remember what routing is?

- A route (/mycomics)
- A page with at least a title
- CSS link
- Check everything is going ok

> I'm testing every few lines of code - you should too!
> - Is my css working? (put all titles in red)
> - Is my route working (get it to output a single line)

### A list of comics

- Use a dedicated Api class (re: separation of concerns, even on the front)
- Fake it till you make it - Api can be a simple fixed array

> console.log is your friend (or just put stuff on the screen to look at)

### Work on the page

Get your structure correctly

- What HTML elements do we need?
- JSX Fun
- Extract components when needed ("ComicsItem")

Then make it better with some CSS

- "container" with basic margins
- li with border, flex, column, ...

### Get an endpoint working

Use the proper structure:

- route for the api: /api/comics
- a controller to do the work

> We want to test already, but we don't even have a DB yet!
> - Fake it again - let's reuse our list

Test using the browser

### Use the API

Let's replace our fixed array by a call to the API
Not working anymore - why?

- Server does not answer “instantly” → asynchronous work
- We want to make sure to load once, show the comics only when loaded
- useEffect & useState “combo”
- We can know when not loaded yet & show a panel if needed

### Use a database

- You’ll need a database - go get one (one for the team) at freemysqlhosting
- Create a table (check https://github.com/HackYourFutureBelgium/sql-database/blob/main/week2/databases/books.sql or your own examples for that)
- Insert records
  - Just cheat via DBeaver or other
  - or use SQL insert statements (that works too)
- Set your database info in the backend (.env)

> the .env is in .gitignore - why?

- Replace hard coded array by simple query
- Check using the browser
- Check from the front end

### Common elements

Navbar, etc

- Design from in to out
- Adding container around is quite easy
- Example with Navbar
- Where to place elements you want on each page

## Concluding remarks

It's a lot of tasks - but it's not a lot of *code* (let's check)

- Prioritize your User Stories 
  - leave supporting use case for later
  - publishers can be a fixed list (just an array)
  - login/logout screen can be ignored for now (we'll see how to fake this next week)
- Test, test, test, test. Don't write 50 lines of code in one shot
- Stay on track - don't get distracted. New idea? Put it in a story, but don't implement it before being done with whatever you are doing
- Communicate with your team on what you do (and don't)

