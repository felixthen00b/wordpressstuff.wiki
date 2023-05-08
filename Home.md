Welcome to the wordpressstuff wiki!


# Menu stuff:

## Javascript:

<script>
    jQuery(window).on("scroll", function() {
        if(jQuery(window).scrollTop() > 50) {
        jQuery(".sticky-nav").addClass("isScrolledDown")
        }
        else {
            jQuery(".sticky-nav").removeClass("isScrolledDown")
        }
    });
</script>

## CSS

/* change colors if mega menu is open */

selector:has(.e-active) {
    background-color: white;
    color: #1a1c1e;
}

selector:has(.e-active) .e-n-menu-item-title-text, selector:has(.e-active) .e-n-menu-item-title-link, selector:has(.e-active) .e-n-menu-item-icon{
    color: #4c4c47 !important;
}

selector:has(.e-active) #logo-dark {
    visibility: visible
        display: inline-block;

}

selector:has(.e-active) #logo-white {
    visibility: hidden;
        display: none;
}


/* logos */

#logo-dark {
    visibility: hidden;
    display: none;
}
.isScrolledDown #logo-dark {
    visibility: visible;
    display: inline-block;
}

.isScrolledDown #logo-white {
    visibility: hidden;
    display: none;
}


/* bg and text colors */

.isScrolledDown .e-n-menu-item-title, .isScrolledDown .e-n-menu-item-title-text, .isScrolledDown .e-n-menu-item-title-link {
    color: #4c4c47 !important ;
}

.isScrolledDown {
    background-color: white !important;
    color: #4c4c47;
    box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
}

selector .e-n-menu-item-title, selector .e-n-menu-item-title-text, selector .e-n-menu-item-title-link {
    color: white ;
}

/* transition colors */

selector {
    transition: background-color 0.5s ease-in-out, colors 0.5s ease-in-out;
}

.isScrolledDown .jet-mobile-menu__toggle-icon{
    color: #4c4c47 !important ;
}

/* double menu disappears WEIRD */
.elementor-sticky__spacer {
    display:none;
}


Made by Eva!
