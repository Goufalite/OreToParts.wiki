# OreToParts Wiki

In construction...

To add personal parts to craft, create a .cfg file containing the following code:

    @PART[*]:HAS[@MODULE[OreToParts]]:AFTER[OreToParts]
    {
    	@MODULE[OreToParts] {
    		@partList = #$partList$,myawesomepart
    	}
    }
