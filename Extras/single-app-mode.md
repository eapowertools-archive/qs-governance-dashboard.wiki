## Enable metadata collection on a single application through the webapp

Sometimes it's helpful to run metadata collection for a single app in a qsgc deployment.  While it's possible to run the metadata collection through a command line, with a minor tweak to the webapp it's possible to perform metadata collection for a selected app on a server.

1. Navigate to the path where the qsgc is installed (default c:\program files\qlik\sense\eapowertools\governancecollector).

2. Open the webapp folder.  Now open the app folder.

3. Inside the app folder is a file named governancecollector.component.js.  Open this file in your favorite text editor.

4. In the file search for the function named `governanceCollectorBodyController`.  Listed in this function is a property named `model.singleApp`.

5. Set `model.singleApp` from *false* to *true*.

6. Save the file.

7. Open the Services snap-in and restart the Qlik EAPowertools Service Dispatcher. 

*Note: If you are not using the EAPowertools Service Dispatcher, then you will need to restart the webapp from a command prompt using the node.exe command.*

8. Launch a web browser and navigate to `http://localhost:8591/governance/ui/`.  Select a server from the first drop down list, and the second drop down list will populate with the apps available on that server.

![singleApp](https://github.com/eapowertools/qs-governance-dashboard/wiki/img/webapp/SingleApp.png)