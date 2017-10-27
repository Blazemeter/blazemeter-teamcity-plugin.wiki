There are two different variants of TeamCity `Cancel build` button behavior:

- if build was cancelled while test was not in `DATA_RECEIVED[100]` state(progress bar on UI, which shows that test is launching,statuses:CREATE (5),INIT_SCRIPT (50),BOOT_STARTING (25)), than test will be terminated. Test engine won't be able to prepare test data.
- if build was cancelled after test received `DATA_RECEIVED[100]` state, than test will be gracefully shutdown.Test data will be prepared for downloading.