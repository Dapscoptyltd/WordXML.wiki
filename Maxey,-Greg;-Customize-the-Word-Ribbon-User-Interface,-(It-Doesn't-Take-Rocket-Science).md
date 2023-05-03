## Title
<p>[Customize the Word Ribbon User Interface, (It Doesn't Take Rocket Science)](https://gregmaxey.com/word_tip_pages/customize_ribbon_main.html)</p>
### Notes
<p>XML scripts are used to customise the Ribbon. Maxey uses the Customise the Ribbon functions in MS Word and the then Custom UI editor - now available at this [GitHub repository](https://github.com/fernandreu/office-ribbonx-editor/releases). Custom XML in Word requires Open Office XML file relationships. 
Important piece is this:</p>
<ul>
<li>After creating and saving the RibbonXML script using the Custom UI Editor, the template's Open Office XML format file will contain a new CustomUI folder with a CustomUI.xml file that is used to define the custom ribbon.</li>
<li>As I stated earlier, this example employs a Word template add-in. When the add-in is loaded Word will look inside the zip-format XML file structure for a folder called _rels, and then looks inside that folder for a file called .rels, Word then reads that file to find out where any customizations are stored and executes customization instructions accordingly.</li>
<li>The beauty of the Office 2007 Custom UI Editor is the relationships with other parts of the Open Office XML file container are created for you automatically. If you are interested in exploring and creating the relationships manually then read those articles linked above.</li>
</ul>
<p></p>