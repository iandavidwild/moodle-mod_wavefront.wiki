# Welcome to the moodle-mod_wavefront wiki!
mod_wavefront is a Moodle activity that allows learners to upload and view 3D models in a gallery. It supports [Wavefront .OBJ geometry definition file format](https://en.wikipedia.org/wiki/Wavefront_.obj_file) models, which can be uploaded together with .MTL material textures. This module started life as a fork of the [Lightbox Gallery](https://moodle.org/plugins/mod_lightboxgallery) plugin.

## Moodle
Moodle is a virtual learning environment (VLE) or course management system (CMS) - a free open source software package designed to help educators create effective online courses based on sound pedagogical principles. You can read more about Moodle by visiting (https://moodle.org)[https://moodle.org]

# Installing the plugin
This module can be installed as a ZIP file from the _Install plugins_ page. There are no additional steps required.

Note: if you want to install the plugin as a ZIP file, Moodle expects a single folder in the root named _wavefront_ (i.e. not the repo name moodle-mod_wavefront). If you want to download the source to a Moodle server you should copy it to /path/to/moodle/mod/wavefront.

## Dependences
mod_wavefront does not depend on any other plugins.

# Site administration settings
This plugin does not require any site level configuration. However, you will need to confirm that your users have the required capabilities in order to interact with the plugin in the desired way.

## Roles and capabilities
The following capabilities are defined:
* **mod/wavefront:addinstance** - Can add a new wavefront activity
* **mod/wavefront:addcomment** - Can add a comment on a gallery
* **mod/wavefront:delete** - Can delete a model
* **mod/wavefront:edit** - Can edit a model
* **mod/wavefront:submit** - Can submit a model to a gallery
* **mod/wavefront:viewcomments** - Can view the comments added to a gallery

![Screen grab showing filtered activity specific capabilities](https://ianwild.co.uk/wp-content/uploads/2022/03/permissions.jpg)

# Wavefront activity settings
Configuring a Wavefront activity is a two stage process:
1. The course developer adds an instance of the Wavefront activity to the course. Beyond the usual Moodle activity settings (e.g. activity completion requirements or associated competencies), a course developer can choose to allow gallery comments and whether to make a gallery publicly available.
2. Prior to course commencement and/or during learning, models can be uploaded to the gallery for students to view and interact with.

Note: a user's interaction with the activity is restricted by the capabilities assigned to their role.

## Configuring a Wavefront Gallery
There are two plugin-specific activity settings, both of which are self explanatory and found under the _Advanced_ heading:
1. Allow comments - If _Yes_ then comments are allowed. However, note a user's ability to add a comment is dependent on them having the mod/wavefront:addcomment capability.
2. Make public - If _Yes_ then the gallery is visible to site visitors without them having to log in to Moodle.

![Screen grab showing activity specific settings](https://ianwild.co.uk/wp-content/uploads/2022/03/activity_settings.jpg)

## Submitting a 3D model

## Gallery comments

# Security considerations
