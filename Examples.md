Here we will consider some examples of getting the field values of menu items.


**Getting field value in Walker_Nav_Menu**

In this example we're getting the value of field called "link_css_class" to set it for <a> tag as class attribute.


    class Custom_Walker_Nav_Menu extends Walker_Nav_Menu {
        function start_lvl( &$output, $depth = 0, $args = array() ) {
            $indent = str_repeat( "\t", $depth );
            $output .= "\n$indent<ul class=\"sub-menu\">\n";
        }
        
        function end_lvl( &$output, $depth = 0, $args = array() ) {
            $indent = str_repeat( "\t", $depth );
            $output .= "$indent</ul>\n";
        }
        
        function start_el( &$output, $item, $depth = 0, $args = array(), $id = 0 ) {
            global $wp_query;
            $indent = ( $depth ) ? str_repeat( "\t", $depth ) : '';
        
            $class_names = $value = '';
        
            $classes = empty( $item->classes ) ? array() : (array) $item->classes;
            $classes[] = 'menu-item-' . $item->ID;
        
            $class_names = join( ' ', apply_filters( 'nav_menu_css_class', array_filter( $classes ), $item, $args ) );
            $class_names = ' class="' . esc_attr( $class_names ) . '"';
        
            $id = apply_filters( 'nav_menu_item_id', 'menu-item-'. $item->ID, $item, $args );
            $id = strlen( $id ) ? ' id="' . esc_attr( $id ) . '"' : '';
        
            $output .= $indent . '<li' . $id . $value . $class_names . '>';
        
            $attributes  = ! empty( $item->attr_title ) ? ' title="'  . esc_attr( $item->attr_title ) . '"' : '';
            $attributes .= ! empty( $item->target )     ? ' target="' . esc_attr( $item->target     ) . '"' : '';
            $attributes .= ! empty( $item->xfn )        ? ' rel="'    . esc_attr( $item->xfn        ) . '"' : '';
            $attributes .= ! empty( $item->url )        ? ' href="'   . esc_attr( $item->url        ) . '"' : '';
            //HERE IT IS
            $link_css_class = get_field( 'link_css_class', $item->ID );
            $attributes .= ! empty( $link_css_class )   ? ' class="'  . esc_attr( $link_css_class   ) . '"' : '';
        
            $item_output = $args->before;
            $item_output .= '<a' . $attributes . '>';
            $item_output .= $args->link_before . apply_filters( 'the_title', $item->title, $item->ID ) . $args->link_after;
            $item_output .= '</a>';
            $item_output .= $args->after;
        
            $output .= apply_filters( 'walker_nav_menu_start_el', $item_output, $item, $depth, $args );
        }
        
        function end_el( &$output, $item, $depth = 0, $args = array() ) {
            $output .= "</li>\n";
        }
    }



**Get fields value using menu object in page template**

	$menu = wp_get_nav_menu_object ( 'main-menu' );

	$menu_items = wp_get_nav_menu_items( $menu->term_id );
	
	foreach( $menu_items as $menu_item ) {
                // getting id of image from the acf field
		$menu_item_featured_image = get_field( 'featured_image', $menu_item->ID );
                // displaying the image
                echo wp_get_attachment_image( $menu_item_featured_image, 'thumbnail' );
	}