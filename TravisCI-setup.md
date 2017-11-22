## Setting up TravisCI Deployment

The main travis config (including which branch it runs against) is in `.travis.yml`.  This also runs the script `deploy.sh` to get things working.

### Travis Repo Settings

View the Repository settings page (e.g. https://travis-ci.org/ibm-watson-data-lab/sodashboard/settings) and configure the Environment Variables section:

<image src="travis-env-vars.png" />

**APP_NAME** The Cloud Foundry application name to use (it's also used in the route for this app)

**BXIAM** This is access token for the `bx` command line tool.  Generate it with this command (check that you have the expected values for `bx target`, this will log you in to the exact same account/region/org/space):

  `bx iam api-key-create [give the key a name]`

This is used in the `deploy.sh` script to log us in.

**CF_ORGANIZATION** The Cloud Foundry organization to target e.g. "Watson-Data-Lab"

**CF_SPACE** The Cloud Foundry space to target e.g. "stack-overflow"

**CLOUDANT_DB** Expected by the sodashboard app, usually "questions"

**CLOUDANT_URL** The database location, including username and password details (find this in the "Manage Credentials" section of the Cloudant page on IBM Cloud)

**SLACK_TOKEN** Expected by the sodashboard app, get this from the slack integration settings for the `/sodashboard` command.

