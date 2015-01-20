## Extension of Project class
If you want to create a new project in project explorer or package explorer you can use default project located in the RedDeer eclipse plugin _org.jboss.reddeer.eclipse.core.resources.Project_, which does not check project natures. But there is also a possibility to create your own specific project with added functionality upon the Project class. To successfully implement such class, you have to do 2 steps:

1. Extend Project class.
2. Override method _getNatureIds()_ returning your specific project nature.

If you don't know the nature of a project you can easily find it out by calling static method _getProjectNatureIds(projectName)_ of _org.jboss.reddeer.direct.project.Project_ class located in RedDeer direct plugin.

Beware: There is no mechanism to ensure that getNatureIds is implemented in specific project class. Be sure your class really implement this method otherwise you will notice it in runtime once any method for a specific project would be run.