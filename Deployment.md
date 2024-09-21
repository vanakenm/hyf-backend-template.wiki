## Why

> I don't care that it works on your machine - we are not shipping your machine

We have a software we can run locally - but that does not help anyone. We need to get it to a place where everyone can see/test it. In real life, users. Here Jury members.

## Current situation:

- Database is online
- Backend is local
- Frontend is local

The same way we need two servers locally, we'll need two remotely.

## Step by step

### Create an account on Vercel

One person (ideally the team member that created the repositories - if not, they'll need to have admin access to them) need to create a (free) account on vercel.com. Vercel is what we call a "hosting provider" - a company where you can rent space to deploy an application.

### Back End configuration

In order for our project to work on Vercel we need to do some updates:

Create a vercel.json files at the root level of the project with this content:


````json
{
  "version": 2,
  "builds": [
    {
      "src": "index.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "index.js"
    }
  ]
}
````

Note that if your code runs from another file than "index.js", you need to update accordingly.