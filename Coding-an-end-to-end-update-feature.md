# Coding an End to End update feature

We've seen how to work with a list/select feature last week. While editing and creating things are similar, there are some specific topics here.
Let's try that by coding our "Add a new comic" page.

## Check the figma

![image](https://github.com/user-attachments/assets/7eebe1cb-901e-4cce-98c8-ef4618d1286b)

## Check the stories

I'll purposedly leave most of the CSS and the validation outside of my scope for today. 

- [] FE Add a button on the main list "Register new comic"
- [] FE Create a new route and page "RegisterComicPage"
  - Add fields for name, series, publisher (select box), date
  - Add a button to save
    - Send data to the server
    - Redirect to comics list
- [] BE Create an end point that receive the data
- [] BE Create a controller
- [] BE Save the database and return
  - Update the database if needed (ex: date)

## Step by step

> Note: I'm going front end first again - this is not the only way. I like it as it can helps figuring out what we really need from the API and even the database - also to *only* create what we need

### Navigate and the register page

> Q: Remember what routing is?

- A route (/registercomics or /comics/new)
- A page with at least a title
- Check everything is going ok

> I'm testing every few lines of code - you should too!
> - Is my css working? (put all titles in red)
> - Is my route working (get it to output a single line)

### Register comics

> console.log is your friend (or just put stuff on the screen to look at)

Get your structure correctly

- What HTML elements do we need?
- JSX Fun

Then make it better with some CSS

- Inputs
- Form

### Logic

- useState for each field
- button with onClick when done
- Api call to the server

> What HTML method should this be?
> Assuming everything works, what should we do after?

Redirect (following the figma, on a show page. I don't have that, so I'll just redirect to the list)

### Get an endpoint working

Use the proper structure:

- route for the api: /api/comics/new
- a controller to do the work

> We want to test already, but we're not doing anything yet!
> - Fake it again - let's return a message and console.log

Can we test using the browser? (alternative: PostMan or ThunderClient)

### Save the data

> How do you save data in SQL (let's go back to the course)

INSERT INTO comics (title, series, publisher) VALUES (?,?,?)

### Use the API

Let's check that everything is working.