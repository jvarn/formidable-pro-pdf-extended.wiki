# Tips and Tricks
## Display Blank Page if Nonce is Deleted
The way the plugin works at the moment is that it will generate a nonce using the built-in Wordpress function. If the nonce is modified or one of the query vars is modified it will block access to the PDF with an error message; however, if the nonce is simply deleted, the PDF will still display.
A quick workaround to this is to include a check for the presence of a nonce in the URL from within your template file:
```
$noncefound = ( array_key_exists("nonce", $_GET) );
if ( $noncefound ) {
    // body of template here
}
```