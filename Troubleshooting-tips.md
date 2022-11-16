Some known issues to watch for:
* Installers may not inject the needed code if the base files have changed, and changes may need to be done manually. See [Issue #105](https://github.com/samvera-labs/allinson_flex/issues/105)
* New works page may throw an error while loading due to select_options undefined for an array error. See [Issue #106](https://github.com/samvera-labs/allinson_flex/issues/106)
* Allinson Flex now uses [custom sidebar menu insertion](https://github.com/samvera/hyrax/pull/3878). When using below version 3.0 of Hyrax, the sidebar menu options may not be installed properly. Copy [the partial](https://github.com/samvera/hyrax/blob/2.x-stable/app/views/hyrax/dashboard/sidebar/_repository_content.html.erb) into your app, and add the Allinson Flex menu option to it manually.
