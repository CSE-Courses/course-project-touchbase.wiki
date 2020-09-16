# High-level Organization
_Jonathan's synthesized proposal_
## Collections
* All content is contained in a _collection_, which is basically just a folder.
* Each user has a _root collection_. This will contain all their top-level resources. It _cannot be shared_ (if you want everything shared, create a single top-level collection and no other resources).
* When a collection is shared with you, you can choose at what level of your collections you want to put it (it should be denoted that it is a shared collection somehow in the UI). If you put it inside a shared collection, or share a collection with it inside it, you will get a warning noting the shared collections that are going to be shared more widely, and with whom. Other members of the shared collection will either see the user who it is shared with, or a substitute name provided by you (eg, instead of linking to your personal account, you can just have it display "Susan's personal account"). It will note, however, that you are the one who is the reason it was shared so that it is able to be audited.
* You can create a _pseudo-collection_, which can contain filtered (or unfiltered) resources from one or more collections on the _same level_ as the pseudo collection. Eg, given the following collection structure:
    ```
    user/
        personal1/
        personal2/
        work/
    ```
    you could create an additional pseudo-collection "personal-public" which contains all resources in personal1 and personal2 tagged with "public". There should probably be a visual identifier that it is a pseudo-collection (similar to shared collections)
## Navigation Views
Within a collection or pseudo-collection, you can view the contents in various ways, such as:
* File list
* File tiles
* Large cards
* Calendar

### Dashboards
There is a special type of navigation view called a "dashboard". You can create as many dashboards as you want (or none), stored within a given collection. A dashboard is shared in the collection just like any other resource. The idea of a dashboard is that you can create a custom "splash page" laid out however you want. For example:
* A textual description and some basic links
* Various headers with tiles under them linking to specific resources
* Something akin to Sharepoint, where it kinda looks like a pretty webpage with a header, a couple columns, a column labeled "news" with dynamic links to a pseudo-collection, etc.
* A splitscreen view of multiple resources, such as a grid of DnD sheets

It's possible this could be provided by our builtin "notes" tool. However, the key thing here is that all dashboards within a given collection will be promoted in the UI to the same location as other navigation views

# Navigation:

### TouchBase Logo button

_Lana's idea_

Upper left corner

Creates popout allowing user to switch "workspaces" (i.e. personal, business, etc)
> Possibly have different theme color for each workspace to help with mental compartmentalization?

### Settings button

_Lana's idea_

Upper right corner

Creates popout with links to separate pages:
- Account (plugin management?)
- Settings
- Log out

# Possible default (framework) views:

### Tile view

_Rin's idea_

Inspiration: https://5e.tools/dmscreen.html

User can:
- Specify amount of horizontal and vertical divisions to create boxes
- Scale up and down along said divisions (i.e. no custom or half/quarter/etc scaling)
- Drag and drop to rearrange (given a certain "moving" mode?)
- Open and hopefully even edit from within boxes

### Trifold view

_Lana's idea_

Three main (vertical) views

Two divisions between the views can be dragged left and right for custom sizing

### Tab view 

_Quinn's idea_

IDK, Quinn mentioned this but didn't get a chance to elaborate