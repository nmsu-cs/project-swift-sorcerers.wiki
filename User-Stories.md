## User Stories for ChordCraft

## 1. Keeping Track
**As a** music producer/writer/engineer, **I want** a place where I can easily keep track of my song projects. **So that** I can manage my music more efficiently.

Effort Estimation: 2 points

Acceptance test:

* **Given** the user is logged into the system,

* **When** the user creates a new song project and fills in the details,

* **Then** the project is added to the dashboard.

Elaboration: Chord Craft provides users with a centralized platform to manage their song projects efficiently. Users can create new projects directly from the dashboard, providing essential project details such as project name, description, and desired characteristics. Once created, the project is seamlessly integrated into the user's dashboard for easy access and management.

## 2. Organize by Stages
**As a** music producer/writer/engineer, **I want** to organize my projects by different stages **so that**, it would help my productivity by figuring out what is close to being done and what isn’t.

Effort Estimation: 1 point

Acceptance test:

* **Given** a song project that is marked as “Arranging”,

* **When** the user is finished and updates the status to “Mixing”,

* **Then** the project is moved to the “Mixing” section.

Elaboration: Chord Craft allows users to organize their projects by different stages of completion, enhancing productivity and workflow management. Users can easily update the status of each project, moving it from one stage to another as progress is made. This functionality provides users with a clear overview of their project pipeline, allowing them to prioritize tasks effectively and identify projects that require attention.

## 3. Individual Projects
**As a** music producer/writer/engineer, **I want** a place that easily organizes all the
information about each individual project **so that** I can easily look at the information.

Effort Estimation: 2 points

Acceptance test:

* **Given** the user is logged into the system,

* **When** the user clicks on a project,

* **Then** a project view appears with the information such a song name, stage, bpm, 
song key, rating, etc.

Elaboration: Chord Craft offers users a comprehensive project view, providing all relevant information about each individual project in one place. Users can access detailed project information including song name, current stage of completion, BPM, song key, rating, and other relevant details. This centralized view enables users to quickly reference project details and track progress without the need to navigate through multiple screens.

## 4. Song View
**As a** music producer/writer/engineer, **I want** a place that easily organizes all the
information about each individual project **so that** I can easily see information about a song

Effort Estimation: 2 points

Acceptance test:

* **Given** the user is logged into the system

* **When** the user clicks on a project,

* **Then** a project view appears with the information such a song name, stage, bpm, 
song key, rating, etc.

Elaboration: Chord Craft provides users with a detailed song view, allowing them to access comprehensive information about each song within a project. When a user clicks on a song within a project, a song view is displayed, presenting essential details such as song name, current stage of completion, BPM (beats per minute), song key, rating, and any other relevant metadata. This organized presentation of song information enables users to quickly assess the status and characteristics of each song within their projects.



## 5. Multiplatform Collaboration (not yet implemented)
**As a** music producer/writer/engineer,**I want** to be able to access my projects on all my devices on the go so **then** I can easily add an idea and/or share a project with a collaborator. 

Effort Estimation: 6 points

Acceptance test:

* **Given** the user wants to access their projects on all their devices, 

* **when** they add an idea or share a project with a collaborator, 

* **then** the projects should sync across all their devices.

Elaboration: Chord Craft offers seamless synchronization of projects across all devices, ensuring users have access to their music projects wherever they are. Whether on a computer, tablet, or smartphone, users can access and manage their projects with ease. This functionality allows users to add ideas, make updates, and share projects with collaborators regardless of the device they are using. The synchronization feature ensures that changes made on one device are instantly reflected on all other connected devices, providing users with uninterrupted access to their music projects on the go.

## 6. Custom Cover (not yet implemented)
**As a** music producer **I want** to be able to make custom album covers and set them as the face for my project **so that** I can have a visual of what the song is gonna look like.

Effort Estimation: 3 points

Acceptance test:

* **Given** an image .jpg,

* **when** when image is dropped into cover box, 

* **then** display the image in the folder containing that project.

Elaboration: Chord Craft allows users to customize the visual representation of their projects by adding custom album covers. Users can upload images in .jpg format and set them as the cover image for their projects. When an image is dropped into the cover box, Chord Craft automatically displays the image as the cover for the project folder. This feature provides users with a visual representation of their projects, allowing them to personalize and identify projects easily.

## 7. Sending Files (not yet implemented)
**As a** music producer/writer/musician, **I want** a way to upload and send audio/midi files to a collaborator **so that** they can receive and use them on their project.

Effort Estimation: 4 points

Acceptance test:

* **Given** an audio/midi file,

* **when** uploads/sends the file,

* **then** then another user can access them and download them.

Elaboration: Chord Craft facilitates seamless collaboration by allowing users to upload and send audio/midi files to collaborators. Users can easily upload files from their local storage and share them with collaborators within the Chord Craft platform. Once uploaded, the files are accessible to collaborators, who can download and use them for their projects. This functionality streamlines the exchange of music files between collaborators, enhancing productivity and collaboration efficiency.

## 8. Color Themes (partially implemented based on systems setting has light/dark themes)
**As a** music producer/writer/musician, **I want** a way to change the color themes while looking at my projects **so that** it could be visually pleasing.

Effort Estimation: 2 points

Acceptance test:

* **Given** The platform,

* **when** I want to change the colors,

* **then** I can click buttons to choose between different themes.

Elaboration: Chord Craft offers users the flexibility to customize their visual experience by providing options to change color themes. Users can easily switch between different color themes by clicking buttons within the platform. This functionality allows users to personalize their workspace according to their preferences, creating a visually pleasing environment for managing their music projects. Whether users prefer light or dark themes or have specific color preferences, Chord Craft provides options to accommodate diverse user preferences.


[Home](https://github.com/nmsu-cs/project-swift-sorcerers/wiki)








