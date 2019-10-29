Prior to any documented work here, I developed a command-line workflow for creating schedules and over the years it evolved to the present form.  Over the last week or so, some thought about adding a shell to guide the workflow has occurred.

**20181114** On a plane ride to Vancouver, I sketched the initial GUI concept on my iPad using GoodNotes.  I was hopeful that a base implementation would be done on 20181118 but other priorities won out.

![Initial GUI Concept](https://raw.githubusercontent.com/wiki/dgreen/ScheduleBuilder/InitialGUIConcept.png)

**20181117** On the plane ride home, I decided to implement the first version in JavaFX using the code approach.  I decided that a BorderPane would gain in the top portion, the three configuration items, the center would be a grid with the process, and the bottom section would contain Version and author information.

![Layout Managers](https://raw.githubusercontent.com/wiki/dgreen/ScheduleBuilder/LayoutManagerUsage.PNG)

**20181118** Incrementally, created the GUI in NetBeans 9 JavaFX code resulting in the following. No event code, no error correction code,
no prevention of resizing.

![Initial GUI coded in NetBeans when running](https://raw.githubusercontent.com/wiki/dgreen/ScheduleBuilder/InitialCodedGUI.png)

**20181119** Created code to link to the various actions.  Presently, they are tied to where they happened
to be deployed on my test system.  They should become standardized or become part of the package.

**20181119** Completed the present MUST from the MOSCOW list as well as one SHOULD.

**20181119** Prevent resizing window

Initial version of a set of rules to control which buttons are enabled.  There should probably be more
indication of what steps have been done.

![Button Enabled Rules](https://raw.githubusercontent.com/wiki/dgreen/ScheduleBuilder/ButtonEnabledRules.png)

**20190301** Converted to work in CoolBeans with JDK10 and OpenJFX.  Not pretty but a start.

Followed ideas from [Geertjan Wielenga's Youtube Video](https://www.youtube.com/watch?v=l9aoicDiQ_A).  Basically, the Netbeans project builder as well as the migrator are broke and one must do some manual operations to allow building the code.  Presently, it will launch from the command line or from the IDE but not from Finder in macOS.  It looks like things might improve in future releases as the open-source world recovers from the transient introduced by Oracle's turning things over to different groups.  This code is presently in the v1.2 branch <del>and not in master but eventually...</del>

**20190321** Added additional "Should" items to MoSCoW list

**20191009** Convert build system to Maven including j-link which allows a standalone program. See [gist](https://gist.github.com/dgreen/e1ae4636f311d38758dafdd7b0decf0f). The active code is back in the master branch.

**20191024** There is a companion project similar to the same basic design but using [SceneBuilder/FXML](https://github.com/dgreen/ScheduleBuilder-FXML).