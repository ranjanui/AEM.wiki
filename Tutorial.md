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

## Creating Template
####Creating Template
* Create a folder inside app - aem-company
* inside aem-company - create two folder - components and templates
* create new template inside template folder - 
```
Label: homepage
Title: AEM Company Home Page
Description: AEM Company's Homepage //optional
ResourceType:aem-company/components/homepage //sling resource type(render script)
Ranking: 100 //order in which template should appear
```
* Next
* Allowed path -> /content(/.*)? //template will appear in content folder where all pages are.
* Next -> next -> Save
* Render Script: Created as a part of component(not a simple component that can be drag & drop), it is a component that provides layout of the page.

#### Creating Rendering Script/Page Component
* Right click on component -> create new Component
* Fill the below details:
```
Label: homepage
Title: AEM Company Home page Component
Description: AEM Company's Homepage Components
Super Type: wcm/foundation/components/page //behavior of the page to be inherited
Group: AEM Company
```
* next -> next -> next -> ok
* Homepage component is created now, and when you go inside this component you can see the homepage.jsp while where default rendering script is there.


 