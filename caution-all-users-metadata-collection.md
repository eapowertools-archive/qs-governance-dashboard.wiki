## Why you may not want to run metadata collection on all the users in the repository

During the development of the qsgc, we performed some boundary tests on the tool to see what would happen if we attempted to collect metadata from a large Qlik Sense deployment.

At first we tested a scenario where we collected metadata from a site with over 11,000 users listed in the repository.  While our test was successful, obtaining access control information for all 11,000 users took what felt like a lifetime.  In addition, we found that the data collected didn't bear any fruit for users that had entries in the repository, but had not been allocated a Qlik Sense access token.

As a result, we decided to perform user access control metadata collection on users who have been allocated a token.  This reduced the overall number of users evaluated during the process and returned relevant results for evaluation.

It is possible to force the Governance Collector to evaluate all users loaded into the repository.  To enable this capability, access the config.js file for the agent (also known as the agent configuration) and change the following property from false to true:

```
accessControlAllUsers: false,
```

Save the config.js file and restart the EAPowertools Service Dispatcher to recycle the agent.

*The eapowertools team and the contributing developers of this solution do not recommend setting the `accessControlAllUsers` property to true.*  ***Doing so is at your own risk.***  *If you run into problems, our recommendation is to switch the property back to false and try again.*