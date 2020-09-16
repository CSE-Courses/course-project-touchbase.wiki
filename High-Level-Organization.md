_Jonathan's synthesized proposal_

# Resources
TouchBase is all about your _resources_. A resource could be something created in TouchBase - such as a note, a file, or an event - or something that exists outside of TouchBase. Anything outside of TouchBase can at the very least be included in a TouchBase repo as a simple hyperlink. However, the idea is that TouchBase will have _plugins_ for many types of external resources. For example, a Google doc, or GitHub issue, or a forum post. Plugins would provide closer integration with TouchBase, which might include notifications/activity feed integration, previews, editing, and sharing. 

# Collections
* All resources are contained in a _collection_, which is basically just a folder. This is a specialized type of resource.
* Each user has a _root collection_. This will contain all their top-level resources. It _cannot be shared_ (if you want everything shared, create a single top-level collection and no other resources).
* When a collection is shared with you, you can choose at what level of your collections you want to put it (it should be denoted that it is a shared collection somehow in the UI). If you put it inside a shared collection, or share a collection with it inside it, you will get a warning noting the shared collections that are going to be shared more widely, and with whom. Other members of the shared collection will either see the user who it is shared with, or a substitute name provided by you (eg, instead of linking to your personal account, you can just have it display "Susan's personal account"). It will note, however, that you are the one who is the reason it was shared so that it is able to be audited.
* You can create a _pseudo-collection_, which can contain filtered (or unfiltered) resources from one or more collections on the _same level_ as the pseudo collection. Eg, given the following collection structure:
    ```
    user/
        personal1/
        personal2/
        work/
    ```
    you could create an additional pseudo-collection `user/personal-public` which contains all resources in personal1 and personal2 tagged with "public". There should probably be a visual identifier that it is a pseudo-collection (similar to shared collections)

# Navigation Views
Within a collection or pseudo-collection, you can view the contents in various ways, such as:
* File list
* File tiles
* Large cards
* Calendar
* Timeline

A navigation view is also just a special resource, of which is contained in a collection, and you can add as many as you want. You may want to have multiple timeline or calendar views for example, one showing due dates, one showing resource creation dates, one showing last updated, one showing individual update activities as an activity feed (rather than just individual resources), etc. A couple basic navigation views will be provided by default when creating your root collection.

## Dashboards
There is a special type of navigation view called a "dashboard". The idea of a dashboard is that you can create a custom "splash page" laid out however you want. For example:
* A textual description and some basic links
* Various headers with tiles under them linking to specific resources
* Something akin to Sharepoint, where it kinda looks like a pretty webpage with a header, a couple columns, a column labeled "news" with dynamic links to a pseudo-collection, etc.
* A splitscreen view of multiple resources, such as a grid of DnD sheets

It's possible this could be provided by our builtin "notes" tool. However, the key thing here is that all dashboards within a given collection will be promoted in the UI to the same location as other navigation views