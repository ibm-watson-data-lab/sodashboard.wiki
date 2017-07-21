This document describes how you can get started to work with the `sodashboard` code, create a local deployment and get up and running with some sample data and fake users.

## Installation

You'll need Node.js/npm and git on your machine, and a Cloudant instance on Bluemix (not CouchDB).

Clone the code

```sh
git clone https://github.com/ibm-cds-labs/sodashboard.git
cd sodashboard
```

Then install the dependencies

```sh
npm install
```

## Configuration

In order to run, the `sodashboard` project needs to know how to connect to your Cloudant instance and which database to use. This information is gleaned from environment variables:

- CLOUDANT_URL - the full URL, including admin credentials for your Cloudant instance
- CLOUDANT_DB - the name of the database to use, defaults to "questions"
- SLACK_TOKEN - the token that Slack sends with a login webhook. Set this to "mytoken" if you don't have a slack instance to connect to. Have Slack but don't know what your Slack token is? Type `/sodashboard` into any Slack channel and hit return. From the resulting URL, copy the string of digits that appears after the `?` -- that's your token!

Set the vars like this:

```sh
> export CLOUDANT_URL="https://U:P@hostname.cloudant.com"
> export CLOUDANT_DB="questions"
> export SLACK_TOKEN="mytoken"
```

The app will create the database (and another called "tokens") at startup.

## Starting the app

After using git to create a local replica of the SO Dashboard project, you can start the app by running `npm start` from the command line while in the root directory of the project:

```sh
> npm start
  sodashboard@0.0.0 start /Users/glynnb/projects/sodashboard
  node index.js

  body-parser deprecated undefined extended: provide extended option index.js:31:20
  Example app listening on port  6038
  databases created
```

The URL `http://localhost:6038` (see port number in the output above) should now work.

## Authentication

There are a couple of different ways to authenticate.  For a quick-start, use the curl method below.  If you have a slack instance to work with, the next section has instructions for doing this with ngrok to access your local development setup.

### Authenticate via curl (quickest option)

In production, authentication happens via Slack, but we can simulate a the Slack webhook with `curl`.  Use the command below (corrected for the port your app is running on) and adjust the data here to meet your needs.

```sh
> curl -X POST -d 'token=mytoken&team_id=T1&team_domain=example&channel_id=C1&channel_name=test&user_id=U1&user_name=stevie&command=/sodashboard&text=&response_url=' http://localhost:6038/slack

Welcome to Stack Overflow duty. To login, please visit http://localhost:6038/login.html?cd5d3d41a31557e2ba50bace8f6c2419
```

Follow the URL in the response to login.

You can repeat this exercise with different -d values to create other users - note that you probably want to log these into different browsers.

### Authenticate with Slack and Ngrok

If you want to use Slack to log into your local deployment, you need to

- sign up for your own Slack account - this will allow you to create your own integrations without asking anyone's permission
- Download [ngrok](https://ngrok.com/)
- Run ngrok to allow your local web app to be seen from the outside world e.g.

```sh
> ngrok http 6038
https://d780b950.ngrok.io
```

where 6038 is the port your Node.js application is running.

The URL that `ngrok` gives you can be configured when you create your Slack "slash command":

- Visit https://YOURSLACKINSTANCE.slack.com/apps
- search for "Slash commands"
- click "Add Configuration" and complete the form, using the ngrok URL with `/slack` at the end as the Slash command's URL e.g. https://d780b950.ngrok.io/slack
- use `/sodashboard` as the Slash command's *command*
- use HTTP POST
- make a note of the Slash command's token
- save the Slash command

put the token in the `SLACK_TOKEN` environment variable before you start your app:

```
> export CLOUDANT_URL="https://U:P@hostname.cloudant.com"
> export CLOUDANT_DB="questions"
> export SLACK_TOKEN="MYTOKEN"
> npm start
  sodashboard@0.0.0 start /Users/glynnb/projects/sodashboard
  node index.js

  body-parser deprecated undefined extended: provide extended option index.js:31:20
  Example app listening on port  6038
  databases created
```

In your Slack instance, type `/sodashboard` - this should send a POST request to ngrok which will route it to your web application. Follow the replied link to login.
## Test data

You either replicate the live data to your Cloudant questions database or create your own questions. A new question should look like this:

```js
{
  "_id": "43388438",
  "type": "question",
  "owner": null,
  "status": "new",
  "question": {
     "last_activity_date": 1492075585,
     "view_count": 5,
     "is_answered": false,
     "tags": [ "node.js", "redis", "socket.io" ],
     "score": 0,
     "creation_date": 1492075585,
     "question_id": 43388438,
     "link": "http://stackoverflow.com/questions/43388438/approach-for-building-a-realtime-application-node-js-socket-io-redis",
     "owner":
     {
        "reputation": 33,
        "display_name": "enrichz",
        "user_id": 5961962,
        "user_type": "registered",
        "link": "http://stackoverflow.com/users/5961962/enrichz",
        "profile_image": "https://www.gravatar.com/avatar/9840e58df70f493a36c8554e3cc370d7?s=128&d=identicon&r=PG"
     },
     "title": "Approach for building a realtime application [Node.js Socket.io Redis]",
     "answer_count": 0
   }
}
```

Insert such documents into your Cloudant questions database and they will be replicated to your web-client.

