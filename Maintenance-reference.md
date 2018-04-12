For general website maintenance, the directories you will be modifying are `_data` and `img`. The `_data` is a special folder that contains variables that Jekyll can build the static website from. `img` contains the images that you will update with new officers/events.

# Updating website events
Website events are storied in `_data/events` as YML files. These files contain basic information about each event, including event name, date, time, location, and description. Some fields to take note of:
* location_link: If not null, this can make the location text clickable on the event listing. Typically, this is used for linking to the UTD room finder service (e.g. https://www.utdallas.edu/locator/ECSS_2.102)
* index: This is used to control the ordering of how events appear on the events page. Events are sorted in descending order for easier maintenance. 
* description: One thing to note is that you can input HTML inside of this field. This can be used for line breaks, images, links, etc... Just enclose the whole description with single or double quotes.

Currently, the category field is not implemented. 

To add a new event, just copy a file from a previous event and modify accordingly. Finally, the same structure is used for updating the outreach page, so the process of adding outreach events remains the same.

# Updating the officer page
The team page uses data from `_data` and `img` to build the page. `_data/officers` directory contains general information for each officer, and the `img` directory holds the photos.

Its recommend to make sure the photos are generally square and are under 300KB for faster loading times. You can resize/crop images to meet these constraints. 

The officer data is located in `_data/officers`. This directory contains JSON files with the relevant information. Some fields to take note of:
* link: This displays an icon nearby the officer role in which users can click on to visit a personal webpage/LinkedIn page. The user can also click the officer picture if this field is not null.
* index: This is used to control the ordering of how officers appear on the team page. Events are sorted in descending order. 

To add a new officer, just copy a file from one of the JSON files and modify accordingly. For removing officers, just move them to the `retired` directory, and update the photo link accordingly (don't forget to also move the photo in the `img` directory as well).

# Miscellaneous notes 
## Officer applications
The officer application link can be found in `_data/applications/general.yml`. From here, all that is done is to change the value of `open` to true or false depending if you are accepting applications at the current time.

## AI conference maintenance
Conference flyers are located in the `flyers` directory. Visitors access the flyer by visiting aisutd.org/conf.

## Home page photos
You can update the carousel pictures on the home page by modifying `_includes/carousel.html`, and adding/removing pictures in the `img/featured` directory.

To update the re-direct link, you can modify `_pages/conf.md` with the appropriate pdf link.
