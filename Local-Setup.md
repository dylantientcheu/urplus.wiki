### Requirements
* [Python 3](https://www.python.org/downloads/)
* [Pipenv](https://github.com/pypa/pipenv) installed globally

### 1. Setup the Backend
Run the following from a terminal:
``` bash
# clone the repo
git clone git@github.com:blurdylan/urplus.git

# change directory
cd urplus

# install Python dependencies (this creates a virtual environment for the project, which is a good thing)
pipenv install --dev

# change directory
cd backend

# migrate local database (this creates a urplus.sqlite3 file in the backend directory, which stores your remarks)
pipenv run python manage.py migrate
```

### 2. Install the Chrome Extension locally
Open `chrome://extensions` in a Chrome browser window. Click the "Load unpacked extension..." button at the top left corner of the page, then navigate to the `urplus/extension` directory. Select the `dist` folder and submit.

>You'll need to set a Chrome flag in order for localhost to serve over HTTPS without a valid SSL certificate. Go to `chrome://flags`, search for "localhost", and set **Allow invalid certificates for resources loaded from localhost** to **Enabled**. Relaunch Chrome to make the changes take effect.

### 3. Run the Backend
Whenever you are reviewing projects, keep this running from a terminal:
``` bash
# run the Django development server
pipenv run python manage.py runserver_plus --cert /tmp/cert
```

If you need more help configuring [Message us](https://udacitymentors.slack.com/) on Slack