# Release Notes for Plugin Sales

## 3.2.5 - 2026-12-18

- Fixed an issue where refreshing sales could fail when Craft Console returned a null `hasMultipleEditions` value.

## 3.2.4 - 2026-12-10

- Removed exchange rate conversion. Plugin sales are now displayed in USD only.

## 3.2.3 - 2026-08-07

- The default range now begins on the first day of the month 4 years ago.

## 3.2.2 - 2026-08-03

- The default range is now set to the past 4 years instead of all time.

## 3.2.1 - 2026-06-19

- Improved number formatting in pagination and search results.
- Fixed pagination in the customer list.

## 3.2.0 - 2026-04-18

- Replaced Sprig core with the Datastar module.
- Updated and vendored all JavaScript libraries to prevent supply-chain attacks.

## 3.1.4 - 2026-03-24

- Fixed a deprecation warning about the use of a deprecated Twig filter.

## 3.1.3 - 2024-06-20

- Fixed a bug that was causing the filtering of customers to fail.

## 3.1.2 - 2024-06-03

- Fixed the order of paginated results being non-deterministic in some cases.

## 3.1.1 - 2024-06-03

- Fixed the order and sort direction not being maintained when searching or paginating results.

## 3.1.0 - 2024-04-26

- Added the ability to define customer aliases in the plugin settings.
- Saving the plugin settings no longer automatically refreshes all plugin sales. Instead, a link is provided to perform a full refresh.

## 3.0.1 - 2024-04-23

- Fixed the highlighting of links.

## 3.0.0 - 2024-04-08

- Added compatibility with Craft 5.
