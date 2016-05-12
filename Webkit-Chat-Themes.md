# Internals
## Terms
* Helper scripts

  Communication with loaded WebKit themes occurs through bridge Qt object JavaScript scripts in theme.
  There are few of such scripts in Psi. Some of them are loaded globally. Others loaded with certain theme or theme adapter.
* Theme adapter

  Currently Psi supports two types of themes:

    1. Its own themes / Psi themes

       These replicates classic Pi behaviour. They may look complicated since all initialization is done in JavaScript and present in each theme but this makes them more flexible.

    2. Adium themes
  
       Just popular themes for any messenger originally born for Adium.

  Each type of theme has helper script - adapter.js. This script is responsible for theme loading, and initialization of new chats with certain theme.

* Bridge object
 
  On C++ side we have standard QObjects. These QObjects can be embedded to WebView and look like JavaScript objects.
  Psi has two of such objects.
    1. Theme bridge - It's general purpose bridge
    2. Session bridge - Chat window specific bridge create for each instance of WebView

  Both of them have some API useful for themes code.

## Theme loading

1. Find util.js
2. Find adapter.js
3. Find theme path