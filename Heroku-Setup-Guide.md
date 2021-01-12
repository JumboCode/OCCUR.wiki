This guide should set up Heroku. But first, what is Heroku. Heroku is a cloud platform as a service. It enables us to host our application on the cloud so that we can make requests to our application on the cloud rather than locally. An example of this is that so far we have been using localhost to access endpoints on the backend, but with Heroku we will be able to make requests to our application using the URI: https://occur-backend.herokuapp.com/

1. Create a heroku account if you do not already have one on the [Heroku sign up page](https://signup.heroku.com/t/platform?c=70130000001xDpdAAE&gclid=Cj0KCQiArvX_BRCyARIsAKsnTxNDM_efG9PiRE8YvFPyQd4cBqCeSTKIWMyYBkplhCAl7vp0eyF-zTsaAi5wEALw_wcB)

2. Have Luke or Keisha add you as a collaborator to our heroku team.

3. Open terminal window at the backend folder of the project: `cd backend`

4. Install the correct dependencies from requirements.txt: `pip3 install -r requirements.txt`

5. Login to Heroku on the command line: `heroku login` (this will open a web browser window for you to login)

6. Lastly, you need to make a remote to our Heroku account: `heroku git:remote -a occur-backend`

7. **Sanity Check:** to ensure that you are set up correctly run `heroku logs`. If you receive an error message, then you are not set up correctly. If you receive a long stream of heroku messages (these are logs, we will explain what they actually are for later) then you are all set up.

