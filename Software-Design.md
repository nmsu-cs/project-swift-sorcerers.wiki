
<img width="518" alt="Screenshot 2024-05-02 at 12 55 45 PM" src="https://github.com/nmsu-cs/project-swift-sorcerers/assets/122950600/5f39c6ac-7a0d-4c0b-8fad-61bee92533fe">


**Class-Level Design**

The major classes in our project ChordCraft included:
* Song: Represents a music project with attributes such as a title, tempo, genre, key, star rating, notes, and stage. The responsibilities for this class includes storing and managing information about a song.
* Project: This class represents the collection of songs. It contains attributes like the project names and the song itself. The responsibilities include managing a group of songs within the project.
* ListView: Provides a list of options and projects for navigation. This includes displaying options and handling different selections.
* MainView: This class displays the main interface for managing your music projects. This includes displaying project details and managing project data.
* StartUpPage: Displays the startup page with options to create or open projects. Which includes handling user actions to create or open projects.

These classes are not singleton classes, as there can be multiple instances of each, for example, creating multiple songs and projects.

**Control Issues**

* Threading: Our project does not use threading. However, it could be necessary for managing background tasks or operations in the future if it were to become a larger application.
* External Communication: The project itself does not have external communication that affects control. In the future, features such as cloud storage integration would require communication with external services.
* User Interface Control: The project uses SwiftUI for the user interface which provides built-in mechanisms for handling user interactions and UI updates.

[Home](https://github.com/nmsu-cs/project-swift-sorcerers/wiki)