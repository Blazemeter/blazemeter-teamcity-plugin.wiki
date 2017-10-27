Plugin is using `/ci-status` request for setting build result.
Depending on this request, plugin sets one of the available in Bamboo build result: 

`FINISHED_SUCCESS`
This status is set in next cases:
- test has no thresholds;
- test has thresholds and they were not violated;
- there were no errors in `ci-status` response;

`FINISHED_WITH_PROBLEMS`
- test was completed successfully, but there were errors in `/ci-status` response;

`FINISHED_FAILED`
- test has thresholds and they were violated;
- Bamboo job got error on `/test/start` request;
- test has no thresholds, but there were specific errors in `/ci-status` response:
  - `"errors":[{"code": 70404,"message": "Session ended without load report data","details": null}]`    
  - `"errors":[{"code":0,"Message":"Not enough resources"}]`
 
NOTE: 
If you have two BlazeMeter steps in one plan, 1rst was `FINISHED_SUCCESS` and 2nd was `FINISHED_FAILED`, than the whole build will be marked as `FINISHED_FAILED`. If 1st was `FINISHED_FAILED` than 2nd won't be executed by default.