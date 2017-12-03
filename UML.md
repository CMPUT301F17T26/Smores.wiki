Red boxes denote Boundary classes  
Green boxes denote Controller classes  
Blue boxes denote Model classes

### Design Patterns Used  
1. Singleton Pattern for all Controller classes except ElasticSearchController
2. Observer Pattern for Detecting changes in Online/Offline behavior
3. Command Pattern for storing offline changes that happened with Habits and Habit Events (Add/Edit/Delete)
4. Model-View-Controller pattern for the design of the entire application at large  



Note: This UML is the 4th and final revision of it. Only Important classes and Relationships are shown. Therefore, this is not a raw dump of the code. For example, some utility classes (e.g. getting a string format of the date, or image pickers) are not shown here. 
[[/UML_v4.png|UML Diagram]]