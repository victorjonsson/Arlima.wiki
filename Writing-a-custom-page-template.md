There are several php functions that you can use in your theme to write a custom page template.


## Example code
Here is piece of example code for a custom page template that you can use in your theme. Name the file page-arlima.php

```
<?php
/**
 * Template Name: Article List Page
 * -------------------------------------
 */
get_header();
?>
<div id="primary" class="arlima-content">
    <div id="content" role="main">

        <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
        
            <?php if( !has_arlima_list() ): ?>
                <header class="entry-header">
                    <h1 class="entry-title"><?php the_title(); ?></h1>
                </header>
            <?php endif; ?>
        
            <?php if( has_arlima_list() && is_arlima_preview() ): ?>
                <p class="arlima-preview-notice arlima-edit-list">
                    This is a preview of article list 
                    &quot;<?php echo get_the_arlima_list()->getTitle() ?>&quot;
                    <a href="<?php the_permalink() ?>">Click here to reload latest published version</a>
                </p>
            <?php elseif( has_arlima_list() ): ?>
                <?php arlima_edit_link(); ?>
            <?php endif; ?>
                
            <div class="arlima-content">
                <?php the_content(); ?>
            </div>
        
            <footer class="entry-meta">
                <?php edit_post_link( __( 'Edit', 'twentyeleven' ), '<span class="edit-link">', '</span>' ); ?>
            </footer>
        
        </article><!-- #post-<?php the_ID(); ?> -->
    </div>
</div>
<?php 
get_sidebar();
get_footer();
```