# Images
## Add new image
Right now a new image is added by clicking on the photo button in the bottom left and adding images with comma separated tags. You can upload multiple images at once, but they will all have the same tags. You then click save, and it will send the images to the backend and it will upload any slideshow widgets.

## Deleting images
Currently, we don't have the functionality to delete images. This will need to be handled on the backend first and then would need a frontend implementation for doing this.

## Changing Tags
Currently, you can't change the tags of existing images. This functionality is yet to be built out.

# Vue implementation
## Slideshow Interval
Currently an interval is created based off the speed specified in the settings. Each time the interval is called, we rotate to the next image, handled in the method `changePhoto` in the file `src/components/widget_types/slideshow.vue`. This will either go to the next image in the array or it will go back to the first image in the slideshow.

## Changing the interval
If you change the interval speed at any point, it will delete the existing interval and create a new one with the new speed.

## Changing the tags or adding new photos
The widget will receive additional information from the socket connection and it will update the array that the interval is rotating through. Therefore, we don't need to reload, it should continue seamlessly. 