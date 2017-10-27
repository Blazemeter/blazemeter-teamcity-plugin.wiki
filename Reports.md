Plugin downloads two kind of reports after test session was over: `junit` & `jtl`.  
`junit` report contains data which is compatible with [any junit parser](http://www.junit.org/)  
`jtl` report contains data in [Apache Jmeter jtl format](https://wiki.apache.org/jmeter/JtlFiles)
`Download JTL report`&`Download Junit report` check-boxes are used for configuring whether or not reports 
should be downloaded.  
By default, reports are downloaded to `${TEAMCITY_AGENT_HOME}/work/<unique-build-id-assigned-by-teamcity>`  
User can override this path in task configuration(`Path to JTL report`&`Path to Junit report` fields) both with absolute and relative paths.  
Also [TeamCity variables](https://confluence.jetbrains.com/display/TCD10/Predefined+Build+Parameters) can be used in paths.
