Prior to any documented work here, I developed a command line workflow for creating schedules and over the years it evolved to the present form.  Over the last week or so, some thought about adding a shell to guide the workflow has occurred.

20181114 On a plane ride to Vancouver, I sketched the initial GUI concept on my iPad using GoodNotes.  I was hopeful that a base implementation be on 20181118 but other priorities won out.

![Initial GUI Concept][InitialGUIConcept]

20181117 On the plane ride home, I decided to implement the first version in JavaFX using the code approach.  I decided that a BorderPane would gain in the top portion, the three configuration items, the center would be a grid with the process, and the bottom section would contain Version and author information.

![Layout Managers][]

[InitialGUIConcept]: https://raw.githubusercontent.com/wiki/dgreen/ScheduleBuilder/InitialGUIConcept.png width="50%" style="text-align: center;" 
[Layout Managers]: https://raw.githubusercontent.com/wiki/dgreen/ScheduleBuilder/LayoutManagerUsage.PNG width="50%" style="text-align: center;" 

