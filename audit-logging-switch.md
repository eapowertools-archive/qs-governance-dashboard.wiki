## Enable Audit Logging in Qlik Sense

**Be advised, the following requires restarting the Qlik Sense Engine Service.  Stopping and starting the engine service will cause an outage in Qlik Sense availability.  Please plan accordingly.**

In order for the qsgc to capture audit log information, the capability to generate audit logs needs to be turned on.  Presently, no switch exists in the QMC to turn on user activity auditing, but it can be turned on by adding lines to the `settings.ini` file.

The `settings.ini` file is located in `%programdata%\qlik\sense\engine`.  If the file does not exist, this is where the file will need to be created to enable audit logging.

Assuming the `settings.ini` file exists, perform the following operations to enable audit logging.

1. Open the `settings.ini` file in your favorite text editor.  The `settings.ini` may already have entries.  Do not remove the entries.  An empty `settings.ini` file may look like this:
```
[Settings 7]
```

2. Add the following lines to the settings.ini:
```
AuditLogAllSelection=1
AuditLogMessageLimit=10000
```

The contents of the file will look something like this:
```
[Settings 7]
AuditLogAllSelection=1
AuditLogMessageLimit=10000
```

3. Save the `settings.ini` file.  Close the file.

4. Open the Services snap-in on the server.  Restart the Qlik Sense Engine Service.
