## starting a plugin development ##

t this point, it's time to introduce our Post Notice Editor into the post editor dashboard.

We'll be using some of WordPress’s native APIs in order to introduce a meta box that others will use to define their post notice.

We won't complete the editor within the context of this particular lesson. Instead, we'll start off by building it and then we'll move into more advanced topics in future lessons.

Note

In this lesson, you’ll see that a filename changes from class-tutsplus-post-editor.php to class-tutsplus-post-notice-editor.php. The name of the class changes similarly and a add_meta_box method has been added to it. The add_meta_box method simply calls the wordpress add_meta_box function to add a meta box to the post edit form. The functionality of the course has not changed and the final working version of the code uses the correct file names and demonstrates the plugin as expected.

check the following link:
https://codex.wordpress.org/Function_Reference/add_meta_box