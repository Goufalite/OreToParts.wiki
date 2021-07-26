Create a .cfg file containing the following code:

    @PART[*]:HAS[@MODULE[OreToParts]]:AFTER[OreToParts]
    {
    	@MODULE[OreToParts] {
    		@partList = #$partList$,myawesomepart
    	}
    }