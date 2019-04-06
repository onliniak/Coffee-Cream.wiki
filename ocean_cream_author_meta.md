TLDR: Custom wrapper for author_meta
```
// Destination: author.php
// Arguments: $ocean_cream_author_field = $field from https://codex.wordpress.org/Template_Tags/the_author_meta
// 			  $ocean_cream_author_localization = name of field in ocean_cream.pot file.
// 			  https://stackoverflow.com/questions/18860870/translation-function-calls-must-not-contain-php-variables
// 			  $ocean_cream_author_hide_me = practically nothing. This function show field only, when field with this same name in profile.php is not empty.
// 			  $ocean_cream_author_class_start = for example <span class="abc"> or <dd class "abc">
// 			  $ocean_cream_author_class_end   = for example </span> or </dd>
// 			  $ocean_cream_author_class_title_start = for example <dt> (green titles like From/Biography etc)
// 			  $ocean_cream_author_class_title_end   = for example </dt>
// I create this function, for easier use the_author_meta function.
// REMEMBER about ''.
function ocean_cream_author_meta(
    $ocean_cream_author_field = 'description',
    $ocean_cream_author_localization = 'Biography',
    $ocean_cream_author_class_body_start = '<dd class="note">',
    $ocean_cream_author_class_body_end = "</dd>",
    $ocean_cream_author_class_head_start = "<dt>",
    $ocean_cream_author_class_head_end = "</dt>"
) { //I escape only user input (translations). I don't want brake content.  
    $ocean_cream_author_hide_me = get_the_author_meta($ocean_cream_author_field, $post->post_author);
    if (!empty($ocean_cream_author_hide_me)) {
        echo $ocean_cream_author_class_head_start;
        esc_attr( $options[$ocean_cream_author_localization]);
        echo $ocean_cream_author_class_head_end;
        echo $ocean_cream_author_class_body_start;
        the_author_meta($ocean_cream_author_field);
        echo $ocean_cream_author_class_body_end;
    };
};
```