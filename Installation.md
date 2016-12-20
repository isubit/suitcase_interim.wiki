## Installing on a fresh installation of Drupal

1. Download the [Omega base theme (7.x-3.x-dev)](https://ftp.drupal.org/files/projects/omega-7.x-3.x-dev.zip) to your sites/all/themes folder
1. Download suitcase_interim to your sites/all/themes folder
1. In your browser, navigate to Administration / Appearance, click "Enable and set default" under Suitcase Interim.
1. On that same page, set your site administration theme to Seven and save.
1. Visit Administration / Appearance / Settings / Suitcase Interim to configure your site header
1. Visit Administration / Structure / Block and place the Search Form block in the Search region
1. If you want the front panel page that used to be included with suitcase_config, you will need to download the [suitcase_interim_frontpanel](https://github.com/isubit/suitcase_interim_frontpanel) module to your sites/all/modules folder

## Upgrading from Suitcase

There is no upgrade path to Suitcase Interim for current Suitcase users. Current Suitcase users should follow the instructions below to completely uninstall Suitcase and then follow the installation instructions for Suitcase Interim.

1. Disable the suitcase theme and suitcase_config module
1. Uninstall the suitcase_config module
1. Completely delete the suitcase theme and suitcase_config module from your site repository
1. Delete these variables from your site's variables table
   * suitcase_config_background_color
   * suitcase_config_blackbar_display
   * suitcase_config_footer_color
   * suitcase_config_header_border_color
   * suitcase_config_header_color
   * suitcase_config_isu_nameplate_display
   * suitcase_config_levels_to_show
   * suitcase_config_level_1_url
   * suitcase_config_level_2
   * suitcase_config_level_3
   * suitcase_config_level_that_is_site_name
   * suitcase_config_primary_text_color
   * suitcase_config_secondary_text_color
   * dept_url
   * header_type
   * levels_to_show
   * level_1_url
   * level_2
   * level_3
   * level_that_is_site_name
   * site_wordmark
   * site_wordmark_fid
   * theme_suitcase_interim_settings
   * theme_suitcase_settings