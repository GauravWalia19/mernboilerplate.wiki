A best option for the beginner for deployment of MERN stack app

* [Normal Deployment (For Beginners)](#normal-deployment)
  * [Local Development and Production Deployment](#rocket-local-development-and-production-deployment)
  * [Branching, CI & CD](#rocket-branching-ci--cd)
* [Using Containerisation with Docker](#using-containerisation-with-docker)
  * [Docker Compose in Development and Production Deployment](#rocket-docker-compose-in-development-and-production-deployment)

## Normal Deployment

### :rocket: Local Development and Production Deployment

If you are following this project from a long time, then you know that by default we were having this template in the project.

- Mostly used by beginners
- for **`development`** we have the script `yarn run dev:mern` to develop and run the whole MERN stack application locally
- for **`testing`** we support script `yarn run test:mern` to test the MERN stack application
- for **`deployment`** we have `ProcFile` that will be used for deployment in `production` with the help of Heroku CLI  
- Doesn't support `automation` as you have to deploy with Heroku CLI every time
- Used mostly when we only have `master/main` branch
- You can use this approach with branching as well

### :rocket: Branching, CI & CD

## Using Containerisation with Docker

### :rocket: Docker Compose in Development and Production Deployment

Use of heroku.yml