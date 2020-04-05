Welcome to the pisign-frontend wiki!

This is where you can read about contributor guidelines, and documentation for the project.

# Contributor Guidelines

All of the code for this project lives in the these two repos:

* [PiSign Frontend](https://github.com/pisign/pisign-frontend)
* [PiSign Backend](https://github.com/pisign/pisign-backend)

Communication for the project mostly takes place on Gitter:

* [PiSign Gitter](https://gitter.im/pisign/community)

Feel free to reach out if you have any questions!

# Types of Widget

* Clock (displays the time and date)
* Slideshow (rotates through photos)
* Text (displays a static text)
* Twitter (displays the most current tweets for a user)
* Weather (displays temperature for a specific zip code)
* SysInfo (displays basic system information such as memory usage)

# Adding a new frontend widget

There are a few changes you need to make to add a new frontend widget.

First, make a new vue file in the `src/components/widget_types` folder. This file will hold most of the code for the widget.

Second, add json configuration for your widget to the `src/components/constants/widget_settings.js` file.
This is where you describe any fields that your widget needs to have before it can be initialized.
A weather widget, for example, needs an API key and a location.

Finally, in `Widget.vue`, import your newly created widget and add it to the components list.

Now when you create a new widget on the homepage you can select your widget type, enter your information and create a new widget!