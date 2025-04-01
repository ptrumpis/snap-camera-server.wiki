## Why an unoffical update
Since Snap Camera was retired on January 25, 2023, we have to manually update it to use the latest Snap Lenses.  
Otherwise new Snap Lenses created with the latest Lens Studio application will not work.

About Lens Studio

* Lens Studio will continue to be updated and will contain all the files we need.
* Lens Studio and Snap Camera are similar and share a large codebase.

So let's just borrow some files from Lens Studio to do our unofficial update.

## How to update
### Download Lens Studio 4.xx
* Start by downloading the latest 4.xx Lens Studio application: https://ar.snap.com/download

![01-lensstudio](https://user-images.githubusercontent.com/116500225/223887720-8bb4565f-754e-41ae-8275-bc5116909433.png)

### Copying Files
#### Snap Inc Directory
* Go to your installation directory, Snap Camera and Lens Studio are installed in the same parent directory by default.

On Windows the location is:
```
%PROGRAMFILES%\Snap Inc
```

![02-application-folder](https://user-images.githubusercontent.com/116500225/223888110-35808933-7ac7-4c36-ab0c-4f1cd18d30c7.PNG)

#### Lens Studio Directory
* Now select and copy the `CoreResources.bundle` folder from your Lens Studio installation

![03-CoreResources bundle](https://user-images.githubusercontent.com/116500225/223888611-91081150-717d-48f5-ae0d-742a8c1b8973.png)

#### Snap Camera Directory
* And paste the folder inside your Snap Camera installation.
* Overwrite any existing files if necessary. Lens Studio files take precedence.

You can back up the original folder by creating a copy with an underscore.

You should end up with both the Snap Camera files and the Lens Studio files inside your `CoreResources.bundle` folder. 

![04-copy-files](https://user-images.githubusercontent.com/116500225/223888801-c70497b0-c3a2-40a0-a34b-8ad83f3d3564.PNG)

## Download Assets
If some AR filters do not display correctly or load infinitely, you may need to download additional assets.

This wiki article will explain what assets are and how to download them.

[Snap Camera Assets](https://github.com/ptrumpis/snap-camera-server/wiki/Snap-Camera-Assets)