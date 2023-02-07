Ashanyah Israel 2/7/23 class 02 notes

DEVELOPEMENT MEANS:
WRITING (usually not in scratch) AND 
MAINTAINING CODE (fixing bugs)


Dev (develop) Env (environ) " it worked on my machine" - is not a valid excuse
- personalized systems
- customized systems

solution to this is to create>>
STANDARD ENVIRONMENTS--> code makes $ = creating a product for a customer

or this is were the code has to work = that's the $ part

We create Dev environments that as much as possible immulate the environment that its going to eventually run on:

Scenrio:
you are a new company and has only one server somewhere that runs the software and they want to expand to the east coast and now you need to replicate your production environment to do the same business in another place ... this is were the VM (virtual machine) comes into play. the VM will work the same way because its the exact copy of the production ENV.

ISOLATION
Another reason it to do a VM because there are codes that will break your machine so it isolates the code to that VM

BREAKING THE COMPUTER (DONT ACUTALLY RUN THIS CODE WITHOUT A VM)
rm-fr/ remove 
-f=force
-r= in folder
/= root 
this will force your computer to delete itself until it can't delete anymore this will break your machine
so we do this in a VM because the VM can die and not effect anything outside the SHELL or outside of itself

