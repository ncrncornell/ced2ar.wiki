# Purpose

CED2AR is a metadata repository to document datasets in the social science domain.

- [Searching and Browsing](#user-content-searching-and-browsing) 
- [Viewing Titlepage Information](#user-content-viewing-titlepage-information) 
- [Editing](#user-content-editing) 
- [Searching by Study](#user-content-searching-by-study) 
- [Manage codebooks](#user-content-manage-codebooks)
- [Videos](#user-content-videos)  

# Searching and Browsing

## Viewing Variables
The search box allows for variable level search
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/1.png)


The browse variable drop down allows you to view all variables, view variables starting with a certain letter, and sort variables by group.
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/2.png)


Checking the checkboxes will filter your results to certain codebooks
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/3.png)



Since some datasets have multiple versions, some codebooks may be grouped together, as shown here:
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/4.png)



Variables matching your search or browse query will be shown in a table
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/5.png)



Clicking on a variable name shows that variable's details
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/6.png)



### Viewing Titlepage Information
Study and document level details, or Titlepage information can be viewed by clicking any codebook name that is a hyperlink, or by clicking browse by codebook.
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/7.png)
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/8.png)



The titlepage view gives in depth information on the data and metadata such as an abstract, citation, and URL's for data download. More details can be viewed by expanding the hidden sections marked by arrows.
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/9.png)



## Editing
When viewing a titlepage or variable details page, editing mode can be enabled by clicking the pencil icon:
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/10.png)



Depending on the configuration of an instance, CED2AR will ask you to login with some form of authentication. 
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/11.png)



After authenticating, individual fields will have the pencil icon next to them. Click the icon to edit that field.
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/12.png)



Some fields only support plain text
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/13.png)



Other more detailed fields support hyperlinks, lists and more
![](https://www.ncrn.cornell.edu/wp-content/uploads/2015/09/14.png)

### Searching by Study

Another browse option displays a list of study titles.  The same codebook data is displayed, but the layout is slightly different. 

_Browse by Study_ displays a list of Study Titles (stdyDscr/citation/titlStmt/titl).  Clicking on a study title displays the codebook in a _tabbed horizontal_ layout.  The tabs are the DDI codebook complex types (Doc, Study, File, Data and Other Material).  The _Study_ tab is displayed first.  A user can click on any of the subtabs and display that section of the codebook.

The Study page sub tabs are:

* _Doc_ – Displays the exposed elements in the /docDscr section of the codebook. 
* _Study_ – Displays the exposed elements in the /stdyDscr section of the codebook.  The Study tab is displayed first.  
* _File_ – Displays the exposed elements in the /fileDscr section of the codebook. 
* _Data_ – Displays the View Variables link to the Search Variables page.  Same behavior as Browse by Codebook.
* _Other Material_ – The tab is in place, but turned off by default. (Currently, CED2AR does not expose any /otherMat elements.)  Content could be added by following instructions in the “Adding content via XSL” below.

**Note**: A site administrator can enable one or both Browse by tabs.  The site admin can also change the name of the browse tabs to suite the site’s needs.  The Browse by Study subtabs can also be turned on/off and the tab names can be changed.  

#### Browse by Study Screenshots
If the _Browse by Study_ tab is enabled for the site, it will be displayed on the main tab.

[[images/CDR-157-Main.png]]

##### List of Codebook Studies

[[images/CDR-157-Studies.png]]

##### Study Tab

[[images/CDR-157-Tab Study.png]]

##### Doc Tab
[[images/CDR-157-Tab Doc.png]]

##### File Tab

[[images/CDR-157-Tab File.png]]

##### Data Tab

[[images/CDR-157-Tab Data.png]]

Clicking on the "View Variables" link displays the Variables page.

[[images/CDR-157-View Variables page.png]]


#### Adding content via XSL
Some site specific customization can also be done to the data displayed in the Study subtabs.  An experienced developer could add additional codebook content by using XSL (Extensible Stylesheet Language) on an existing XSL style sheet.  The style sheets used on the tabbed study page (/study) are:
* doc.xsl
* study.xsl
* file.xsl
* otherMat.xsl

It is highly recommended that you keep a backup copy of your changes to any modified files.  A future release may replace these stylesheets.

## Manage codebooks
Clicking on the _gear_ icon, in the _Browse by Codebook_ page, displays the _Manage codebooks_ page.  Depending on the configuration of the instance, CED2AR will ask you to login with some form of authentication. 

The _Manage codebooks_ page provides multiple management functions.  Each function is on a separate tab.  The tabs are:

* _Upload_ - Upload a DDI-C codebook.
* _Update_ - Update an existing codebook.
* _Delete_ - Delete an existing codebook.
* _Settings_ - Set the default version for a codebook.
* _git Versions_ - Version Control Functions: Status page, Merge Crowdsourced Edits
* _Create_ - Create a DDI-C codebook from an existing dataset (Stata or SPSS) and automatically load it into the CED2AR database.

The following screenshot shows the _Manage codebooks_ page and the six tabs.  The new _+Create_ tab is displayed.

[[images/edit-codebooks-create-tab-v2900.png]]


## Videos

### Video: Editing a variable description
[![Editing variable descriptions](http://img.youtube.com/vi/ru1YCAbYhqY/0.jpg)](http://www.youtube.com/watch?v=ru1YCAbYhqY)

### Video: Creating and populating a variable group
[![Creating and populating a variable group](http://img.youtube.com/vi/97VVLPQSDkg/0.jpg)](http://www.youtube.com/watch?v=97VVLPQSDkg)

### Video: Adding a new codebook or updating an existing codebook
[![Adding a new codebook or updating an existing codebook](http://img.youtube.com/vi/3vyHWl9slMM/0.jpg)](http://www.youtube.com/watch?v=3vyHWl9slMM)

### Video: Merging crowdsourced changes to a codebook 
CED2AR has the ability to combine crowdsourced edits with official edits. Here's a brief demo. Note that it requires a particular setup for at least two servers, not described in this video.

[![Merging crowdsourced changes to a codebook ](http://img.youtube.com/vi/kNcMHTXZgyk/0.jpg)](http://www.youtube.com/watch?v=kNcMHTXZgyk)

# Workflow Documentation
Coming soon!