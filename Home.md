# OreToParts Wiki

In construction...

## Add personal parts to craft

Create a .cfg file containing the following code:

    @PART[*]:HAS[@MODULE[OreToParts]]:AFTER[OreToParts]
    {
    	@MODULE[OreToParts] {
    		@partList = #$partList$,myawesomepart
    	}
    }

## Manage specific resources

Apply patches to add resources to your containers, add the OreToParts module to the container, and specify the receipe:

    @PART[*]:HAS[@MODULE[OreToParts]]:NEEDS[CommunityResourcePack]:AFTER[OreToParts]
    {
    	@MODULE[OreToParts] {
		    @resources = Ore|0.5,Hydrogen|1
	    }
    }