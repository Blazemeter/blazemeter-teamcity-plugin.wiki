There is an ability for adding jmeter properties to test session.
- open task configuration;
- enter session properties to `Send jmeter properties to test` field in the following format:`key=value,key1=value1,key2=value2`
Properties will be send to each session of test. E.g. if multi-test contains 10 sessions, all of them will receive the same set of jmeter properties.

Sending properties for test session is currently not supported for [Taurus](https://gettaurus.org/) & multi tests.