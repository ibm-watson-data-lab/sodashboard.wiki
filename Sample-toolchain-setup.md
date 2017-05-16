
## Pipeline configuration (Deploy > Configure stage)

### Deploy > Jobs

* Deployer Type: `Cloud Foundry`
* Target: Desired Bluemix Region, e.g. `US-South`
* Organization: Desired Bluemix organization, e.g. `Dev-Advocates`
* Space: Desired Bluemix space in organization, e.g. `wdp-infrastructure`
* Application name: desired Cloud Foundry application name, e.g. `sodashboard-wdp`
* Deploy script:
```
#!/bin/bash
echo "CF_APP: " + ${CF_APP}
# Push app
if ! cf app ${CF_APP}; then  
  cf push ${CF_APP} -n ${HOSTNAME} --no-start
  cf set-env ${CF_APP} CLOUDANT_URL ${CLOUDANT_URL}
  cf set-env ${CF_APP} SLACK_TOKEN ${SLACK_TOKEN}
  cf set-env ${CF_APP} CLOUDANT_DB ${CLOUDANT_DB}
  cf start ${CF_APP}
else
  OLD_CF_APP=${CF_APP}-OLD-$(date +"%s")
  rollback() {
    set +e  
    if cf app $OLD_CF_APP; then
      cf logs $CF_APP --recent
      cf delete $CF_APP -f
      cf rename $OLD_CF_APP $CF_APP
    fi
    exit 1
  }
  set -e
  trap rollback ERR
  cf rename ${CF_APP} $OLD_CF_APP
  cf push ${CF_APP} -n $HOSTNAME --no-start
  cf set-env ${CF_APP} CLOUDANT_URL $CLOUDANT_URL
  cf set-env ${CF_APP} SLACK_TOKEN $SLACK_TOKEN
  cf set-env ${CF_APP} CLOUDANT_DB $CLOUDANT_DB
  cf start ${CF_APP}
  cf delete $OLD_CF_APP -f
fi
# Export app name and URL for use in later Pipeline jobs
export CF_APP_NAME="$CF_APP"
export APP_URL=http://$(cf app $CF_APP_NAME | grep urls: | awk '{print $2}')
# View logs
#cf logs "${CF_APP}" --recent
```


### Deploy > Environment Properties
* `HOSTNAME`  Hostname of the application, e.g. `sodashboard` will be resolved to `https://sodashboard.mybluemix.net`
* `SLACK_TOKEN` Assigned Slack token
* `CLOUDANT_URL` Cloudant repository URL, e.g. `https://user:pass@host`
* `CLOUDANT_DB` Cloudant repository database, e.g. `questions`


### Expected results

* Application name: `$CF_APP`
* Route: `https://$HOSTNAME.mybluemix.net`
* Instances: 1
