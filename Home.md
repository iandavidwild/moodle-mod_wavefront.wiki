# Welcome to the moodle-mod_wavefront wiki!
mod_wavefront is a Moodle activity that allows learners to upload and view 3D models in a gallery. It supports [Wavefront .OBJ geometry definition file format](https://en.wikipedia.org/wiki/Wavefront_.obj_file) models, which can be uploaded together with .MTL material textures. The excellent [three.js](https://threejs.org/) library is used to render models. For anyone interested in 3D rendering, including AR and VR, please do check out the three.js docs.

By using "embed codes" (a.k.a. "shortcodes") you can render a 3D model anywhere in Moodle that supports filtering. To allow this feature you will need to install and enable the Wavefront filter plugin. See [https://github.com/iandavidwild/moodle-filter_wavefront](https://github.com/iandavidwild/moodle-filter_wavefront) for details.

This module began life as a fork of the [Lightbox Gallery](https://moodle.org/plugins/mod_lightboxgallery) plugin.

## Moodle
Moodle is a virtual learning environment (VLE) or course management system (CMS) - a free open source software package designed to help educators create effective online courses based on sound pedagogical principles. You can read more about Moodle by visiting <a href="https://moodle.org">https://moodle.org</a>

# Installing the plugin
This module can be installed as a ZIP file from the _Install plugins_ page. There are no additional steps required.

Note: if you want to install the plugin as a ZIP file, Moodle expects a single folder in the root named _wavefront_ (i.e. not the repo name moodle-mod_wavefront). If you want to download the source to a Moodle server you should copy it to /path/to/moodle/mod/wavefront.

## Dependences
mod_wavefront does not depend on any other plugins. You will, however, need to be viewing the Wavefront gallery on a device capabable of running [WebGL](https://en.wikipedia.org/wiki/WebGL). WebGL is widely supported by modern browsers. However its availability can be dependent on other factors like the GPU supporting it.

# Site administration settings
This plugin does not require any site level configuration. However, you will need to confirm that your users have the required capabilities in order to interact with the plugin in the desired way.

## Roles and capabilities
The following capabilities are defined:
* **mod/wavefront:addinstance** - Can add a new wavefront activity
* **mod/wavefront:addcomment** - Can add a comment on a gallery
* **mod/wavefront:delete** - Can delete a model
* **mod/wavefront:edit** - Can edit a model
* **mod/wavefront:embed** - Can view a model embed code. See [Using embed codes](https://github.com/iandavidwild/moodle-mod_wavefront/wiki#using-embed-codes).
* **mod/wavefront:submit** - Can submit a model to a gallery
* **mod/wavefront:viewcomments** - Can view the comments added to a gallery

![Screen grab showing filtered activity specific capabilities](https://ianwild.co.uk/wp-content/uploads/2022/06/permissions.jpg)

# Wavefront activity settings
Configuring a Wavefront activity is a two stage process:
1. The course developer adds an instance of the Wavefront activity to the course. Beyond the usual Moodle activity settings (e.g. activity completion requirements or associated competencies), a course developer can choose to allow gallery comments and whether to make a gallery publicly available.
2. Prior to course commencement and/or during learning, models can be uploaded to the gallery for students to view and interact with.

**Note:** a user's interaction with the activity is restricted by the capabilities assigned to their role.

## Configuring a Wavefront Gallery
There is only one plugin-specific activity setting, which is found under the _Advanced_ heading:
1. **Allow comments** - If _Yes_ then comments are allowed. However, note a user's ability to add a comment is dependent on them having the mod/wavefront:addcomment capability.

**Note:** older versions of the plugin also had a second 'Make public' setting, which was inherited from the Lightbox Gallery plugin. This has been removed due to security concerns. Use [guest access](https://docs.moodle.org/400/en/Guest_access) to create public galleries.

![Screen grab showing activity specific settings](https://ianwild.co.uk/wp-content/uploads/2022/07/activity_settings.jpg)

### Activity completion
If comments are enabled, you can specify the number of comments a student must add in order for this activity to be considered complete:

![Screen grab showing gallery specific completion criteria](https://ianwild.co.uk/wp-content/uploads/2022/03/completion_criteria-2.jpg)

## Submitting a 3D model
mod_wavefront comes with three sample models, found in the /samples folder:
1. Human skeleton
2. Greek vase
3. Covid-19 genomic structure

Users with the mod/wavefront:submit capability will see the Add new model button. Click on this to submit a new model:

1. Provide a description for the model. This is required. This text can be used to caption the model (next setting).
2. Specify the model's caption position. Three settings are available: Top, Bottom, and Hide. 
3. Upload the Wavefront files. You can upload the files as a ZIP or individually. If you choose to upload as a ZIP the files are automatically expanded.
4. Configure the model stage settings. Stage settings include width, height, and background color. Background color is specified as a hexadecimal triplet in RRGGBB format.
5. Configure the view camera settings. These settings allow you to manipulate the viewing camera's [viewing frustrum](https://en.wikipedia.org/wiki/Viewing_frustum). For a detailed explanation please see the three.js [PerspectiveCamera](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera). The default settings will suffice for the sample models.
6. If required, enable Augmented Reality (AR) view:

![Screen grab showing augmented reality settings](https://ianwild.co.uk/wp-content/uploads/2022/03/ar_settings.jpg)

### A note on Augmented Reality support
The WebXR Device API is used to implement AR support but please note that this is only available in secure contexts with compatible browsers. Please see [WebXR Device API browser compatibility](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API#browser_compatibility) for details.

Once configured, press the _Save changes_ button to view the model:

![Screen grab showing the SARS-Cov-2 sample model displayed in a gallery](https://ianwild.co.uk/wp-content/uploads/2022/03/model_view.jpg)

A gallery can contain multiple models (with or without individual captions):

![Screen grab showing all three plugin samples added to a Wavefront gallery](https://ianwild.co.uk/wp-content/uploads/2022/03/sample_gallery.jpg)

A _View in AR_ button is shown beneath each model that has augmented reality viewing enabled. Press this button to open a new viewing tab. Press the _START AR_ button at the bottom of the screen, bring a flat surface into view, and wait until a white reticle appears. The reticle indicates where the model will appear. When you are happy with the position of the reticle press your device's screen and wait for the model to load:

![Picture of a skeleton shown on a mobile device in augmented reality](https://ianwild.co.uk/wp-content/uploads/2022/03/skeleton_AR-scaled.jpg)

If your device does not support augmented reality then the button will display _AR NOT SUPPORTED_.

## Gallery comments
If permitted, a viewer can add a comment to the gallery using the _Add comment_ link.

## Using embed codes
Embed codes will be displayed beneath each model when all of the following conditions are met:
1. Your role has the _mod/wavefront:embed_ capability.
2. The _filter_wavefront_ plugin is installed **and** enabled.

![Screen grab showing a wavefront model shortcode](https://ianwild.co.uk/wp-content/uploads/2022/06/shortcode.jpg)

For detailed instructions on how to use an embed code please visit [https://github.com/iandavidwild/moodle-filter_wavefront/wiki/Home](https://github.com/iandavidwild/moodle-filter_wavefront/wiki/Home).

# Security considerations
Potentially this plugin allows students to upload files to Moodle. If this applies to you please ensure you have adequate antivirus and rootkit protection software running on your server. Model files are served to the browser "as is" before being rendered there.