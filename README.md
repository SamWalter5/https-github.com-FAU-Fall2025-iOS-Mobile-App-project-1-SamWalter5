Samantha Walter 
Z23720185

Lab 1 Preview
![Task Squirrels Demo](Lab1_Video.gif)

Task Squirrels

Unit 1 Lab – iOS Development

Overview

Task Squirrels is an iOS application designed to help parents assign tasks to their children and verify their completion. Users can view a list of tasks, attach photos as proof of completion, and view the location where the photo was taken on a map.

This project demonstrates working with PhotosUI, MapKit, and data modeling to build an interactive, location-aware task management app.

Features
Required Features

Task List View

Displays a list of tasks with titles and completion indicators.

Uses a Task data model with properties:

title

description

image (optional, UIImage?)

isComplete (computed property returning true if an image exists)

Task Detail View

Displays task title, description, and completion status.

Allows users to attach a photo to mark a task as complete.

Shows the photo's location on an interactive map when available.

Hides the map if no photo is attached.

Photo Attachment

Uses PHPickerViewController to select photos from the library.

Requests user authorization for photo library access.

Extracts photo metadata to retrieve the location where the photo was taken.

Map Integration

Displays the location where the task photo was taken using MapKit.

Zooms into the photo’s location and drops a custom annotation.

Uses a custom annotation view (TaskAnnotationView) to display the attached photo instead of a standard pin.

Photo Viewer

Includes a “View Photo” button in the detail view once a task is complete.

Opens a separate PhotoViewController to display the attached image in full size.

Technologies Used

Swift

UIKit

PhotosUI – For selecting and retrieving images from the photo library.

MapKit – For displaying and annotating photo locations.

Auto Layout – For adaptive UI design.

How It Works

View Tasks

The main screen shows a list of tasks.

Completed tasks are indicated visually with an icon.

Attach a Photo

Tap into a task detail view and select Attach Photo.

Choose a photo from the photo library.

The app retrieves the photo’s location metadata and updates the task status.

View Photo Location

Once a photo is attached, the map view is revealed.

The app zooms into the photo’s location and displays a custom annotation showing the attached image.

View Photo in Full Screen

Tap the View Photo button to open a dedicated view showing the attached image.

Setup Instructions

Clone or download the project.

Open the .xcodeproj file in Xcode.

Run the app on a physical iOS device for full functionality:

Photo location metadata may not be available on the simulator.

When prompted, allow photo library access to enable attaching images.

Learning Outcomes

By completing this lab, you will:

Use PHPickerViewController to select and process photos.

Work with PHAsset to extract photo metadata, including location.

Implement MapKit to display and annotate locations on a map.

Customize annotation views for a better user experience.

Pass data between view controllers using segues.

Author

Developed as part of Unit 1 iOS Development Lab for CodePath.
