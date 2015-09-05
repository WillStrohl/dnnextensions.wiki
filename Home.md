# DNNExtensions

This is a solution that houses most of the DNN extensions that I manage for the community. It also is 
used to display how a DNN solution should be architected as a best practice, which includes several 
very useful MSBuild scripts.  I've presented this as a topic at DNNCon Palm Beach 2014. 

You can [read more about this project and view/download the slide deck from my blog](http://www.willstrohl.com/Blog/PostId/731/DNNCon-Presentation-Flexible-Project-Setup-for-Teams-and-Complicated-Applications).

## Included Projects

This is simply the source code repository for several of the projects I maintain or assist with. The 
distribution for these projects primarily happens at CodePlex.  The installable form of these projects 
can be found at the links below.

### Project Distribution Locations

New releases are going to be posted here, in [the Releases section](https://github.com/hismightiness/dnnextensions/releases). If you don't see a current release, then you'll find it at the old project location below.

* [oEmbed Wrapper for .Net](https://oembed.codeplex.com/)
* [DNN Google Hangout Module](https://dnnhangout.codeplex.com/)
* [DNN Media Module](https://dnnmedia.codeplex.com/)
* [User Group Labs: Meta Data Module](https://dnngroupmetadata.codeplex.com/)
* [User Group Labs: My Groups Module](https://dnnmygroups.codeplex.com/)
* [User Group Labs: Group Data Module](https://usergroupdata.codeplex.com/)
* [Contact Collector Module](https://wnscontact.codeplex.com/)
* [Content Slider Module](https://dnncontentslider.codeplex.com/)
* [Content Injection Module](https://wnsinj.codeplex.com/)
* [Lightbox Gallery Module](https://wnslightbox.codeplex.com/)
* [Open Graph Protocol Module](https://dnnopengraph.codeplex.com/)
* [DNN Demo Skin Objects](https://dnndemoso.codeplex.com/)
* [PrismJS Skin Object](https://dnnprismjs.codeplex.com/)
* [DNN Parallax Skin](https://dnnparallax.codeplex.com/)
* [Future Gravity Skin](https://futuregravity.codeplex.com/)
* [DNN Widget Suite](https://dnnwidgets.codeplex.com/)

---

## How You Can Help

* Create Issues (ideas OR bugs)
* Test Releases
* Create UI/UX
* Write Code
* Debug Code
* Create a Pull Request

---

## Solution Architecture

You'll find a database backup in the Assets folder.  This should be used as your starting point, as defined in 
the Getting Started section above.

### Configuration Files Solution Folder

This solution folder contains the common configuration files for the entire solution, such as the web.config.

### Libraries Solution Folder

This folder should contain all of the class library projects that will be used across the various modules.  
These projects should contain any code that will be common across two or more modules.

### Modules Solution Folder

This contains the various module projects that will be placed onto pages.

### Scheduled Job Folder

In the future, this will contain DNN scheduled jobs along with the appropriate MS Build scripts.

### Skin Objects

If you don't already know, skin objects are very similar to modules, except that a designer uses them 
instead of an administrator by putting them into their skin designs.  Skin objects go here.

### Skins

Skins are the equivalent to "themes" or "templates" in other CMS's.  You'll find skin packages 
here (skins and their respective containers).  

### Widgets

Widgets are the client-side equivalent of a module.  They are mini-JavaScript libraries used for 
a very specific purpose.  

### Website Project

The website project is only used for reference.  We should not be making any core code changes to DNN itself.
