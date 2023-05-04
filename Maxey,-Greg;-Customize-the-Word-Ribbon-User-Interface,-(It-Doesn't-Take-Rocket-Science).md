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
<p>The below tips are related to the second Maxey example.</p>
<ol>
<li>There are several unique differences between the RibbonXML script used in the first two example and that used here. Notice the complete absence of "idMso" and the exclusive use of "id" instead."  Remember, idMso" is the fixed internal ID for built-in controls while "id" is a arbitrary user defined unique ID for custom controls.</li>
<li>Also note the addition of the "onLoad="RibbonControl.Onload" in line 2 and the the instructions that I have indexed under the "id" attribute of the controls. These are dynamic attributes or methods of the ribbon and its controls that use callbacks to interface and communicate with a VBA project in the template.</li>
<li>When Word executes this RibbonXML script, it really doesn't know (yet) how many items to put in the dropdown control or which label to apply. It also doesn't know which image or label to to associate with the toggle buttons. When the script is executed Word gets this information form data that you provide in a VBA project associated with the RibbonXML script through VBA callbacks.</li>
</ul)
<p>The second Maxey example also requries a VBA code set to work with it. The example is saved in code and the instructions are below.</p>
<ul>
<li>Rename the modules "RibbonControl" and "Macros."</li>
<li>Notice the Select Case statements in the callback procedures. Get used to using  same callback procedures and appropriate Case statements to process multiple controls.  It will save you countless lines of code in larger projects.</li>
</ul>
