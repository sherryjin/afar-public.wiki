This page will tell you how to tag articles that are posted in Wordpress so that they show up properly on the afar.com site when they are imported from wordpress to afar.com.

The importer will simply suck up the body content of the post, including all HTML styling, so in most cases you can simply edit your article as you wish in wordpress and it will import to the afar.com site exactly as is. 

However, for the following items, you will have to mark up your article with extra fields and attributes in order for them to display properly on afar.com:

* captions on images
* attribution (by-lines) on images
* author (of the article)
* Sharelines (social media teaser)
* Subheader
* Magazine issue (which issue of the magazine the story is from)

## Header Image

The image used for the header on the afar.com magazine page is always the first image in the wordpress article. 

For all stories that we've shot, the first image in the wordpress article should be of width 1040px. 
For all else, the header image should be 642px wide. 

It's best to size the image before you upload it. Images that are too large will not import.

Alternatively, to size in Wordpress, select the desired image after you have uploaded it to the Media Library, and click the link on the right sidebar to "Edit Image." 

![](http://i.imgur.com/NJrVRlo.png)

If you then enter "1040" into the second field (the width), it will automatically scale the first field (the height) to maintain the aspect ratio of the original picture. 

![](http://i.imgur.com/9WQ8S26.png)

Click "Scale" to make it permanent (this will change the actual size of the photo in the media library, so that whenever you use it in an article after this change, it will display at the new size). If the picture then looks weird, you may have to edit the photo to be more appropriate for a 5:3 aspect ratio.  

## Image Caption and Attribution

All images in wordpress, including the header image, can now have individual captions and attributions (by-lines).

Click on the image in the wordpress editor, and hit the pencil button.

![](http://i.imgur.com/FKyId16.png)

The caption goes in the "Alternative Text" field. **IMPORTANT: Most images already have alternative texts, make sure you override this field or make it blank if you don't want it showing up.**

The attribution goes in the "Image Title Attribute" under "Advanced Options."

![](http://i.imgur.com/j95YNK8.jpg)

## Subheader

![](http://i.imgur.com/nwEUpQg.png)

To enter a subheader, go to the "Custom Fields" section at the bottom of the wordpress editor. In the "Add New Custom Fields" section, click on "Enter New" instead of selecting an existing name.

![](http://i.imgur.com/jnxiQ41.png)

Type "Subheader" as the name (case sensitive).
Type whatever you want as the subheader in the value field.

![](http://i.imgur.com/42aCEe0.png)

## Sharelines

This is the text that will be shared via social media outlets in addition to the article link.

![](http://i.imgur.com/KIWUBtS.png)

Similar to subheader, enter a new custom field named "Sharelines" (case sensitive).

## Issue

![](http://i.imgur.com/4MBXnsk.png)

This is the magazine issue that will be shown along with the author and the date that it is published

![](http://i.imgur.com/QghIsj9.png)

Enter this field to get the magazine issue. This is case sensitive too. You can get it from the drop down menu. Use the format: \[\[_full_month_\]\] \[\[_4_digit_year_\]\] (as in: **SEPTEMBER 2025**)

## Author

If you do not enter an author, the article will show up on afar.com with the author as whoever wrote the post in wordpress. If this is not the actual author of the post and you want to give credit to the real author, you must add a Custom Field of Author.

Similar to Subheader and Sharelines, you go to "Custom Fields" and "Add New Custom Fields." Pick "Author" from the drop-down list (do not enter it manually, as you did for Sharelines and Subheader). 

![](http://i.imgur.com/azlKYRu.png)

Give the name of the real author.

![](http://i.imgur.com/SQsAv6s.png)