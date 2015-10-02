h3. Developers

!http://isa-group.github.io/aml/images/develpolicy-dev.png!

# Local test: Run mvn test command with the "core-tests" profile
<pre>mvn test -Pcore-tests</pre>
# Create file _#featureName.testresult_ under QA directory with the results of the tests

h3. Release Manager

!http://isa-group.github.io/aml/images/develpolicy-rm.png!

# Verify all QA tests submitted by developers
# Update version in AgreementManagementLibrary/pom.xml
# Update CHANGELOG.txt with the latest features/bugfixes
# Resolve possible conflicts
# Local test of the new AML version: Run mvn test command with the "full-tests" profile
# Add test results to QA directory
# Upload version to Nexus (develop)
# Test canonical project compiled with AML version from Nexus#develop
# if OK:
## Upload version to Nexus (release)
## Test canonical project compiled with AML version from Nexus#release
## if OK:
### Generate JAVADOC
### Add release details in "News":http://clinker.isagroup.es/redmine/projects/aml/news
### Inform developers about a new version of AML was released



Diagram files:
"Developers diagram details":https://github.com/isa-group/aml/wiki/Developers-diagram-details
"Release Manager diagram details":https://github.com/isa-group/aml/wiki/Release-Manager-diagram-details