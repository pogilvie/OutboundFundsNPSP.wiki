### Requirements
1. At the end of the process we should have a functional NPSP managed package installation.  NPSP opportunity record types should installed.
2. At the end of the installation we should have a functional Outbound funds managed package installation.  Fields and formulas installed by the package should be visible to code on the target code.
3. Source from outbound funds should be installed and ready for managed package development
4. Should have a process to push source from a local git repo to to a target scratch org
5. Should have a process to pull source from a target scratch org to a local git repo

### Assumptions
* Developer is on a unix like environment (Mac or Linux)

### Prerequisites 
1. Working [CCI](https://cumulusci.readthedocs.io/en/latest/tutorial.html) installation
2. Working [git](https://git-scm.com) installation
3. Working Salesforce [cli](https://developer.salesforce.com/tools/sfdxcli) installation

### Steps
1. Source CCI environment (Here cci is install in a directory in the ~/Projects directory
````
pogilvie::~/Projects-> source cci/bin/activate
(cci) pogilvie::~/Projects->
````

2. Clone the OutboundFundsNPSP repo
````
(cci) pogilvie::~/Projects-> git clone https://github.com/pogilvie/OutboundFundsNPSP.git
Cloning into 'OutboundFundsNPSP'...
remote: Enumerating objects: 111, done.
remote: Counting objects: 100% (111/111), done.
remote: Compressing objects: 100% (66/66), done.
remote: Total 290 (delta 73), reused 83 (delta 45), pack-reused 179
Receiving objects: 100% (290/290), 48.70 KiB | 1.19 MiB/s, done.
Resolving deltas: 100% (157/157), done.
````

