Set up proxy on TeamCity server;

Add to $TEAMCITY_HOME/conf/catalina.properties the following:

`http.proxyHost=<IP>`  
`http.proxyPort=<PORT>`  
`http.proxyUser=<USER>`  
`http.proxyPass=<PASSWORD>`  

Set up proxy on TeamCity agent:

Edit `$TEAMCITY_AGENT_HOME/bin/agent.sh`  
Find `$TEAMCITY_AGENT_OPTS_ACTUAL` and change it to the following:  
`TEAMCITY_AGENT_PROXY_OPTS="-Dhttp.proxyHost=<IP> -Dhttp.proxyPort=<PORT> -Dhttp.proxyUser=<USER> -Dhttp.proxyPass=<PASSWORD>"
TEAMCITY_AGENT_OPTS_ACTUAL="$TEAMCITY_AGENT_OPTS -ea $TEAMCITY_AGENT_MEM_OPTS_ACTUAL -Dteamcity_logs=$LOG_DIR/ $TEAMCITY_AGENT_PROXY_OPTS"`