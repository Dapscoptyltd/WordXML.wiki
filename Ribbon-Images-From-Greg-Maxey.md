Part 1 located here: https://gregmaxey.com/word_tip_pages/ribbon_images_labels_part_I.html (4 May 2023).
Part 2 located here: https://gregmaxey.com/word_tip_pages/ribbon_images_labels_part_II.html (4 May 2023).

"imageMso" corresponds with the fixed "idMso" for all office built-in controls. You can determine the idMso of most Word built-in controls using the Quick Access Tab customization dialog and pausing your mouse over a built-in in command list in the "Choose command from" listing. The idMso appears in screen tip in parenthesis e.g., Popular Commands | File (FileSave). 

I have downloaded the CustomUI msoimage browser from GReg Maxey. It is in the Code repository. Below is a sample of code with some discussion points listed underneath.

<group id="Grp2" label="Group 2" >
  <button idMso="FileNew" size="normal" showLabel="false" />
  <separator id="Grp2Sep1" /:gt;
  <button idMso="FileSaveAs" size="large" label="Save Me As" showLabel="false" />
  <separator id="Grp2Sep2" /:gt;
  <menu idMso="MenuPublish" size="large" showLabel="false" label=" " screentip="Publish" />
  <button idMso="FileSave" size="large" label="Save Me" showImage="false" imageMso="About" />
</group >
<ul>
  <li>The showLabel attribute is optional and "true" by default.</li>
  <li>Notice the "Save Me As" label is still displayed despite setting the showLabel attribute to false.</li>
  <li>By fault or by design, the "size" attribute set to "large" negates the showLabel attribute.</li>
  <li>To work around this issue you can set the label attribute to a single space as illustrated with the large "MenuPublish" control.</li>
  <li>Since built-in controls use the control's default label as the screen tip, you can add a custom screen tip to prevent a blank tip appearing on mouse over.</li>
  <li>As a crude work around you can set the imageMso attribute equal to a control idMso that does not include an image as illustrated with the large "Save Me" control.</li>
</ul>

The image attribute points and looks to the document's Office OpenXML Format file data store for image files to apply to custom controls. In the data store, image files are stored in a folder named customUI\images. I think it's more than possible to create my own icon images and insert them into the directory, rather than use the CustomUI Editor method below. There are several graphic file types that can be applied as images to custom controls. The type recommended is Portable Network Graphic (PNG). 
The Office Custom UI Editor can be used to place image files in the data store. For this article I loaded an assortment of image files of different types that I have stored on my hard drive. To load images in the data store follow these simple steps:
<ol>
   <li>Open the Custom UI Editor and open the document containing the Ribbon XML.</li>
   <li>Click on the "Insert Icons" toolbar command.</li>
   <li>Use the Insert Custom Icon dialog to browse to the place you have stored your image file and click "Open."</li>
   <li>Repeat steps 2 and 3 to insert additional image files in the data store.</li>
   <li>When images are loaded into the data store the Custom UI Editor displays pane like shown below indicating the images that are loaded.</li>
</ol>

You cannot apply a custom image to a built in control. That remains true, but you can create a custom control with a custom image that mimics a built-in control. You can however use the "visible" attribute to hide (for example) the built-in "FileSave" and add a new custom control with a custom image immediately after the hidden control using the insertAfterMso attribute. The VBA callback executes "FileSave."
