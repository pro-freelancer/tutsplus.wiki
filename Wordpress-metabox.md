there is a meta box api that allow to create a metabox on the post, or page.

we can put features such set feature image, or upload an mp3 button.

we can do this in function.php by requiring a php file in inc folder . 
or we can create a plugin to do this.

this is how we set a metabox.

```
	add_meta_box(
		'cpmb_audio',             // The ID for the meta box
		'Add MP3',                // The title of the meta box
		'cpmb_display_meta_box',  // The function for rendering the markup
		'post',                   // We'll only be displaying this on post pages
		'side',                   // Where the meta box should appear
		'core'                    // The priority of where the meta box should be displayed
	);
	
}
add_action( 'add_meta_boxes', 'cpmb_add_meta_box' );

```