## Installation
* installing without sample content - java -jar <cq>.jar -r nosamplecontent


## Start & Stop
### In window
* go to installation directory
* go to crx-ruickstart/bin
* double click on quickstart.bat / in cmd - quickstart.bat

### In Mac
* go to installation directory
* go to crx-ruickstart/bin
* in Terminal - ./start //runs in background
* in Terminal - ./quickstart 

### Change Port
* By changing file name
* By changing CQ_PORT=4503 in quicksrat file inside bin

### Status
* Check weather AEM running or not
* ./status or status.bat

## Run Mode
* Tune your AEM Instance for specific purpose - author or publish, Test, Development, intranet others
* Author / Publish and samplecontent / nosamplecontent

 

# 
* Projects - All existing Projects
* Sites - Sample sites that are referencing to your project
* Apps - Apps related to your sites
* Forms - Lifecycle forms
* Assets - digital assets - images, videos, docs etc
* Communities - 
* Too

## Different Console
* projects.html or siteadmin


CRXDE
* In AEM data is saved in tar files
* Data has nodes and properties
* CRXDE lite provide interface where you can see these data and properties
* It allows you to create and updates the nodes and properties

* In AEM 6+ Templating language - Slightly
* Component Folder - All user generated page
* Apps folder - all components and templates created associated with your projects
* cq:template is property associated with all template
* sling:resourceType property points the script that used to render the layout


