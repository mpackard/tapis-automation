# get jwt (token)
# (or just visit $BASEURL TapisUI, login, and click the name at bottom to get your jwt) 

curl -H "Content-type: application/json" -d '{"username": "your_username", "password": "your_password", "grant_type": "password" }' $BASEURL/v3/oauth2/tokens
 
# list jobs
curl -H "X-Tapis-Token:$JWT" "$BASEURL/v3/jobs/list?limit=2&orderBy=lastUpdated(desc),name(asc)&computeTotal=true"

# job status
curl -H "X-Tapis-Token:$JWT" $BASEURL/v3/jobs/$JOBID/status

# download job out
curl -H "X-Tapis-Token:$JWT" $BASEURL/v3/jobs/$JOBID/output/download/ --output joboutput.zip

# cancel job
curl -X POST -H "X-Tapis-Token:$JWT" $BASEURL/v3/jobs/$JOBID/cancel

# submit job

(create job001.json)

curl -X POST -H "content-type: application/json" -H "X-Tapis-Token:$JWT" $BASEURL/v3/jobs/submit -d @testjob001.json

# get output info (like paths)

curl -X POST -H "content-type: application/json" -H "X-Tapis-Token:$JWT" $BASEURL/v3/jobs/{JobUUID}/output/download/{outputPath}

# list files

curl -s -H "X-Tapis-Token: $JWT" $BASEURL/v3/files/ops/$SYS

# list systems

curl -s -H "X-Tapis-Token: $JWT" $BASEURL/v3/systems/





