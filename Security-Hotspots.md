A security hotspot highlights a security-sensitive piece of code that the developer needs to review. Upon review, you'll either find there is no threat or you need to apply a fix to secure the code. For more information about Security Hotspots, take a look at the [SonarQube](https://docs.sonarqube.org/latest/user-guide/security-hotspots/) and [SonarCloud](https://docs.sonarcloud.io/digging-deeper/security-hotspots/) documentation.

In SonarLint for IntelliJ, local detection of Security Hotspots is enabled if you are using [Connected Mode](/Bind-to-SonarQube-or-SonarCloud.md) with a project on SonarQube 9.7+ or SonarCloud.​ Security hotspots are shown under the Security Hotspots tab located in the SonarLint view window.

## Reviewing hotspots

First, open a file while your project is running in Connected Mode with SonarQube 9.7+ or SonarCloud. SonarLint will automatically run an analysis to look for Security hotspots, then compare local results against those on the SonarQube server.

All security hotspot results are presented in the **Security Hotspots** tab of the SonarLint view window. Detected hotspots will be categorized by High, Medium, or Low review priority as noted by their icon. Hotspots found both locally and on the SonarQube or SonarCloud server. Hotspots found locally that are matched to those found on the server are identified by an additional SonarQube or SonarCloud icon. There is a filter in the left sidebar to **Show All**, show **Local Only**, or filter the list to show only hotspots **Existing on SonarQube** or **SonarCloud**.

As with all issues found by SonarLint, double-clicking an issue in the SonarLint view window highlights the code in the code editor. Selecting a hotspot will automatically open the rule description where you have a chance to investigate further.

## Ways to find hotspots

With SonarLint for IntelliJ, it is possible to analyze and detect security hotspots in all project files:

- Select the **Analyze All Project Files** icon in the **Report** tab.
- Select the **Analyze VCS Changed Files** icon to analyze files changed since the last commit.
- Right-click on a selection of files in the explorer window and select **SonarLint** > **Analyze with SonarLint** to populate issues in the **Report** tab for review. In the **Report** tab, security hotspots are displayed separately from regular issues and are grouped by file.

<img src='images/security-hotspots/intellij-security-hotspots-report-tab.png' alt='Hotspots in the Reports tab' width='500'/>


## Investigating hotspots

<img src='images/security-hotspots/intellij-new-and-matching-security-hotspots.png' alt='New and matching hotspots' width='500'/>

### New hotspots 
New security hotspots are those not yet detected by a SonarQube or SonarCloud analysis and have only one hotspot icon that identifies its review priority. These hotspots can be fixed by modifying the code or submitting your code to trigger a new analysis on the server-side, after which you can mark it as **Safe** or **Fixed** in the IDE. In addition, the status of matched hotspots can updated from the IDE.
### Matching hotspots in SonarQube

Once the local analysis is complete, SonarLint will compare the local results against those found on the SonarQube or SonarCloud server; hotspots found in both places will have an additional SonarQube or In addition, the status of matched hotspots can updated from the IDE; see [Fixing hotspots](#Fixing-hotspots) for more detail.

If you prefer to manage the security hotspot on the server, right-click on the hotspot and select **Open in SonarQube** or **SonarCloud**. Don’t forget that there’s a filter in the left sidebar of the **Security Hotspots** view to help you sort hotspots found on the server.

## Fixing hotspots

How you fix a security hotspot depends on your assessment of the risk. Check the Rule description and the **How can I fix it?** tab to find recommended secure coding practices and compliant solutions (when available). More information can be found in the [SonarQube](https://docs.sonarqube.org/latest/user-guide/security-hotspots/) and [SonarCloud](https://docs.sonarcloud.io/digging-deeper/security-hotspots/) documentation. 

Once you determine the risk, you can either update your code locally, or if the hotspot matches one found on the server, change the hotspot’s review status in the IDE from **To Review** to **Fixed**, or **Safe**. Prerequisites to change the review status in the IDE are:

- The security hotspot detected locally is already known by SonarQube or SonarCloud.
- You are granted the _Administer Security Hotspot_ permission level by a project administrator. 

Simply select the hotspot in either the **Report** or **Security Hotspots** view window to open its **Rule Description**. In the **Rule** tab, click the **Change Status** button to open a dialog box where you can mark it **To review**, **Fixed**, or **Safe** from the IDE. 

  
As mentioned above, if your hotspot matches on the server and you prefer to manage it there, right-click on the hotspot and select **Open in SonarQube** or **SonarCloud**; the hotspot will open in your default browser.