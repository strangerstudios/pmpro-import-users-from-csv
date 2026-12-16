=== Paid Memberships Pro - Import Members From CSV Add On ===
Contributors: strangerstudios
Tags: paid memberships pro, import users from csv, import, csv, members
Requires at least: 6.0
Tested up to: 7.2
Stable tag: 1.5.7

Import your users or members list to WordPress and automatically assign membership levels in PMPro.
 
== Description ==

Import Members From CSV is a Paid Memberships Pro Add On that allows you to create new users and update existing users by importing a simple CSV file.

This Add On creates users, assigns membership levels to new or existing users, and updates subscription information.

If you are migrating from another platform, you can adding gateway subscription information to your import and continue existing subscriptions. After import, a single placeholder order (used for gateway syncing) will be created.

For more help using this Add On, refer to the documentation here: https://www.paidmembershipspro.com/add-ons/pmpro-import-users-csv/.

== Frequently Asked Questions ==

= I found a bug in the plugin. =

Please post it in the GitHub issue tracker here: https://github.com/strangerstudios/pmpro-import-users-from-csv/issues

= I need help installing, configuring, or customizing the plugin. =

Please visit our premium support site at http://www.paidmembershipspro.com for more documentation and our support forums.

== Changelog ==
= 1.5.7 - 2026-12-16 =
* ENHANCEMENT: The "Level does not exist" and "active subscription and a membership enddate" import warnings now list the affected user IDs. #105 (@dparker1005)
* BUG FIX: Fixed an issue where a row with a user ID and no username could overwrite a different user. These rows are now skipped if the email does not match the user with that ID. To change emails by user ID, include the `user_login` column. #105 (@dparker1005)
* BUG FIX: The `wp iucsv import` command now exits with an error code when the file does not exist. #105 (@dparker1005)

= 1.5.6 - 2026-12-07 =
* BUG FIX/ENHANCEMENT: Imported `membership_status` values of `cancelled` (or `canceled`), `admin_cancelled` and `expired` are now kept, so those members are imported as inactive with that status even when their end date is in the future. Previously they were imported as active (or as `inactive` when the end date was in the past), and unrecognized `membership_status` values now show an import warning. #104 (@flintfromthebasement)

= 1.5.5 - 2026-11-20 =
* ENHANCEMENT: Rows whose User ID doesn't exist on this site now show an error explaining how to fix the import, instead of "Invalid user ID.". #103 (@dparker1005)
* BUG FIX: Returning true from either `pmproiucsv_cancel_prev_sub_on_import` or the legacy `pmproiufcsv_cancel_prev_sub_on_import` filter now cancels previous subscriptions at the gateway during import. Before, both filters had to return true. Sites that set only one of them will now see those cancellations. #98 (@dparker1005)
* BUG FIX: Fixed the warning shown when importing a member with both an active subscription and an end date. It now says the end date was kept and shows the documentation link. #99 (@dparker1005)
* BUG FIX: Fixed the `wp iucsv import` command ignoring its `--users_update` and `--new_user_notification` options and fataling when a row had an error. Errors now show their line numbers. #100 (@dparker1005)
* BUG FIX: Rows whose User ID belongs to a user with a different username are now skipped instead of updating that user. The mapping screen also explains what the User ID column does. #101 (@dparker1005)
* BUG FIX: Fixed batched imports ending early when every row in a batch failed to import. #102 (@dparker1005)

= 1.5.4 - 2026-11-18 =
* ENHANCEMENT: Imported values now have the leading apostrophe removed that PMPro adds to exported values starting with =, +, -, or @ to prevent formula injection, so member exports can be imported again without changes. #97 (@dparker1005)

= 1.5.3 - 2026-10-13 =
* BUG FIX: Fixed an issue where blank CSV values overwrote existing user data when updating users using their user ID and having skipped values in other columns. Blank values are now skipped. A value of `0` can still be used to clear the first name, last name, website, and biographical info fields. #95 (@andrewlimaza)
* BUG FIX: New users imported with a blank role are now given the site's default role instead of no role. #95 (@andrewlimaza)

= 1.5.2 - 2026-09-30 =
* SECURITY: Removed an unused parameter on the import resume screen that could reset an in-progress import. #93 (@dparker1005)
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #92 (@dparker1005)

= 1.5.1 - 2026-09-25 =
* SECURITY: Importing users now requires the `manage_options` capability (or `manage_network_users` on multisite). Use the new `pmproiucsv_import_capability` filter to change this. #90 (@dparker1005, @kta1kri)
* ENHANCEMENT: The import mapping screen now groups PMPro user fields by their field group. #88 (@dparker1005)
* BUG FIX: Imported memberships with an inactive status or a past end date are now deactivated via `pmpro_cancelMembershipLevel()` so membership change actions fire, instead of a direct database update that left integrations such as LearnDash with access still granted. #89 (@andrewlimaza)
* BUG FIX: Fixed an issue where passwords for users matched by the ID column were saved unhashed when "Update Existing Users" was not checked. #90 (@dparker1005)
* BUG FIX: Fixed an issue where the first character of the first row in each import batch after the first was skipped, which could import users with incorrect data. #91 (@dparker1005)

= 1.5 - 2026-09-14 =
* ENHANCEMENT: The membership_id column is no longer required. CSV files without a membership level can now be imported to create or update users without changing their membership. #85 (@andrewlimaza)
* ENHANCEMENT: Add PMPro User Fields to mapping screen dropdowns and automatically detect if header matches the User Field key. #86 (@flintfromthebasement)

= 1.4.1 - 2026-08-25 =
* ENHANCEMENT: Normalize date-type User Fields to Y-m-d format when importing. #82 (@flintfromthebasement)

= 1.4 - 2026-08-20 =
* SECURITY: Improved security to harden against potential vulnerabilities. Defensive coding practices have been applied to prevent XSS while importing users. #82 (@flintfromthebasement)
* BUG FIX: Fixed an issue where order timestamps would always default to current date of import. #81 (@LSNicholls)
* BUG FIX: Fixed an issue where 'id' would not automatically map to 'ID' in the field mapper. #80 (@andrewlimaza)
* BUG FIX: Fixed an issue where the "Skip Existing Members" option was not being honored when looping through batches. #83 (@dwanjuki)

= 1.3 - 2026-07-31 =
* ENHANCEMENT: Added compatibility for multi-value User Fields importing. If a User Field is set to allow multiple values (multiselect,checkbox_grouped etc), the import will now accept a comma-separated list of values for that field. (@flintfromthebasement,@andrewlimaza)

= 1.2.2 - 2026-05-15 =
* BUG FIX: Fixed an issue where imported members were expiring one full day early because their end date was stored with a `00:00:00` time and the daily expiration cron cancelled them at the start of that day. End dates without an explicit time are now padded to `23:59:59` to match PMPro core's checkout behavior. #74 (@camilolunacom)
* BUG FIX: Fixed an issue where error log line numbers reset to 1 at the start of each batch during batched imports, making it hard to tell which CSV row produced each error. The line numbers now track the absolute file row across all batches. #73 (@JarrydLong)

= 1.2.1 - 2026-03-19 =
* ENHANCEMENT: Added additional aliases for subscription and payment ID's.
* BUG FIX: Fixed an issue where Custom User Meta fields were not correctly importing.

= 1.2 - 2026-03-11 =
* ENHANCEMENT: Added a field mapper logic to allow users to map their CSV columns to the correct fields in PMPro. This allows for more flexibility in the CSV format and can help avoid issues with column headers not matching expected values. (@andrewlimaza)
* ENHANCEMENT: Only allow AJAX import method to prevent timeouts for large CSV files. (@andrewlimaza)
* ENHANCEMENT: Added "DOING_PMPRO_IMPORT" constant during import process to allow for custom code to check if an import is currently running. (@andrewlimaza)
* ENHANCEMENT: Added better support for Paid Memberships Pro v3.5+ and utilizing the restricted folder logic to store files. (@andrewlimaza)
* BUG FIX: Adjusted the wp_new_user_notification as an argument was deprecated and no longer used.

= 1.1.2 - 2025-10-29 =
* ENHANCEMENT: Changed importing capability check to "create_users" to allow any non-admin account that has the ability to create users to import users/members. (@andrewlimaza)
* BUG FIX: Fixed an issue where importing membership order information would create a $0 order. This will now import the `membership_initial_payment` column value if provided. (@andrewlimaza)
* BUG FIX: Strip out any trailing spaces from CSV's column headers to avoid issues when importing. (@jarrydlong)

= 1.1.1 - 2024-04-02 =
* BUG FIX: Fixed an issue when trying to import membership_id "0" wasn't cancelling the members level.

= 1.1 - 2024-03-05 =
* ENHANCEMENT: Improved cleaning up temporary user meta during member importing.
* ENHANCEMENT: New hook added 'pmproiucsv_after_member_import' to allow custom code to run after membership information is imported.
* ENHANCEMENT: Ensure that the person running the import can 'create_users'.
* ENHANCEMENT: Added support for Paid Memberships Pro 3.0+ when importing subscriptions.
* BUG FIX: Fixed an issue where an error would be shown on importing members with subscriptions, even though the import was successful.
* BUG FIX: Fixed warnings for missing filetype on AJAX imports in certain cases.

= 1.0 - 2024-01-16 =
* ENHANCEMENT: Refactored entire plugin to be a standalone plugin. This plugin no longer requires the Import Users From CSV plugin to work.
* ENHANCEMENT: Supports importing multiple memberships per user.
* ENHANCEMENT: Importing membership_id 0 will cancel any existing memberships for the user.
* ENHANCEMENT: The password reset email will only send out if the option is selected during import and the user is new. This will never send when updating users or members.
* ENHANCEMENT: Added batch importing for large CSV files. This defaults to 50 imports per iteration, adjust the amount by using the filter `pmprocsv_ajax_import_batch`.
* ENHANCEMENT: General improvements and warnings when importing data that is required but missing from the CSV or importing a level that doesn't exist.
* ENHANCEMENT: Updated the CSV sample file to have newer values.
* REFACTOR: Improved logic around creating orders during import. See documentation for full details.
* BUG FIX: Fixed an issue where empty meta keys were being imported as "". This now skips and does not update the meta key if the value is blank.

= 0.4 - 2022-03-14 =
* ENHANCEMENT: Added in an option to skip over members if trying to import members with their current membership level. This is helpful for large CSV files that may have duplicate records.
* ENHANCEMENT: Prevent subscriptions from being cancelled by incorrect imports. Keep these subscriptions in tact, but can disable this logic by using the `pmproiufcsv_cancel_prev_sub_on_import` filter.
* ENHANCEMENT: Show a notice if the Import Users From CSV (base) plugin isn't installed or activated which is required for this Add On to work.
* ENHANCEMENT: Improved general SQL scripts where possible by using prepare method from WPDB class.
* ENHANCEMENT: General improvements to localization of plugin, now translatable.
* BUG FIX: Fixed issue where expiration date (membership_enddate) was being set to import's date when importing pre-existing members. This now removes the expiration date for existing members if the membership_enddate column is blank or missing.

= .3.4 =
* BUG FIX: Fixed bug with the welcome email sent if using the $pmproiufcsv_email global.
* BUG FIX/ENHANCEMENT: Setting order status to "success" by default for gateway integration. You can also now set a specific membership_order_status column for imported rows.
* ENHANCEMENT: Now showing a notice if the Import Users From CSV plugin is not also installed.

= .3.3 =
* BUG/ENHANCEMENT: Deleting previous import_ user meta before an import. We don't want to process old import data if the same user is imported twice with different columns.
* BUG/ENHANCEMENT: Setting a membership_code_id column now adds the code_id to the pmpro_memberships_users table and also inserts a row into pmpro_discount_code_uses.
* ENHANCEMENT: Can now set a column with heading membership_discount_code to set the code used for a certain member. It must be an existing discount code to work.

= .3.2 =
* BUG: Fixed issue where users imported with no enddate (NULL) were being expired immediately after importing.

= .3.1 =
* Now setting blank membership_enddate values to "NULL" to avoid 0000-00-00 type dates in the database.

= .3 =
* If the membership_status column is inactive or the membership_enddate is in the past (from the time of import), the user will be given the specified membership level and then turned inactive. They will show up in the "old members" list of the Members List and will not have a valid membership level. Their gateway subscription if given will be assumed cancelled at the gateway. PMPro will not send a message to cancel the subscription.
* Adjusting format of startdate, enddate, and timestamp to date("Y-m-d", strtotime($var)).

= .2 =
* Added ability to set the timestamp of the dummy order created by setting a membership_timestamp column. Use a date format like 2014-01-01.
* Setting membership_id for dummy orders based on value in import.

= .1.1 =
* Added ability to send custom emails after import by defining the $pmproiufcsv_email global.

= .1 =
* Initial version.
