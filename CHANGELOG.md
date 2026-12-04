# @siemens/ix-icons

## 4.0.1

### Patch Changes

- [#144](https://github.com/siemens/ix-icons/pull/144) [`5b31613`](https://github.com/siemens/ix-icons/commit/5b31613b522745416a446874b6135847294a0dbd) Thanks [@danielleroux](https://github.com/danielleroux)! - Remove `packageManager` and `engines` fields so consumers are no longer required to use Node.js 24

## 4.0.0

### Major Changes

- [#121](https://github.com/siemens/ix-icons/pull/121) [`b3e063a`](https://github.com/siemens/ix-icons/commit/b3e063a20ca4b4d9e012b62a7d86a1341ba5d852) Thanks [@danielleroux](https://github.com/danielleroux)! - The `color` property of the `ix-icon` component now accepts any CSS custom property.
  Previously it prefixed the value with `--theme-`. This behavior has been removed.

- [`31c5dfd`](https://github.com/siemens/ix-icons/commit/31c5dfd43c3ba2a0d17e1263dd1e0c6b21138cf0) Thanks [@danielleroux](https://github.com/danielleroux)! - Change default icon size from 24px to 20px

### Minor Changes

- [#127](https://github.com/siemens/ix-icons/pull/127) [`c2f9540`](https://github.com/siemens/ix-icons/commit/c2f9540de6818a5796ea0ca83501a6a32932d2b1) Thanks [@benjgil](https://github.com/benjgil)! - Add `skipExisting` option to `addIcons` and `addIconToCache`. When enabled, icons that are already in the cache are left unchanged and no overwrite warning is logged.

## 3.7.0

### Minor Changes

- [#130](https://github.com/siemens/ix-icons/pull/130) [`b6070f3`](https://github.com/siemens/ix-icons/commit/b6070f36060bf48ee40c17b36b985ee7327f4f46) Thanks [@silviowolf](https://github.com/silviowolf)! - Add multiple variants for alarm and warning status icons and refine the info and warning icons.

## 3.6.0

### Minor Changes

- [#123](https://github.com/siemens/ix-icons/pull/123) [`859c135`](https://github.com/siemens/ix-icons/commit/859c13579dc0d31cefd735d99c48ca2bbe6aef70) Thanks [@bernhardhi10](https://github.com/bernhardhi10)! - Add `hexagon`, `hexagon-filled`, `octagon`, and `octagon-filled` icons.

- [#125](https://github.com/siemens/ix-icons/pull/125) [`84c17e2`](https://github.com/siemens/ix-icons/commit/84c17e24ea066f2f628dbeff725937300b24c5bb) Thanks [@alexkaduk](https://github.com/alexkaduk)! - Add public icon sizes `20` and `48`. The omitted-size default is now `20`.

- [#128](https://github.com/siemens/ix-icons/pull/128) [`7c0a98d`](https://github.com/siemens/ix-icons/commit/7c0a98dce4acb52139320b94ef9d05b6de30492c) Thanks [@danielleroux](https://github.com/danielleroux)! - Update stencil/core to 4.45.2

- [#124](https://github.com/siemens/ix-icons/pull/124) [`f2dda1d`](https://github.com/siemens/ix-icons/commit/f2dda1d38a55d93bd5c52ca6117b9b91ed3025d0) Thanks [@silviowolf](https://github.com/silviowolf)! - Add `ai-agent`, `ai-skill`, and `ai-sub-agent` icons for representing AI agents, skills, and sub-agents.

## 3.5.0

### Minor Changes

- [#118](https://github.com/siemens/ix-icons/pull/118) [`d0faf3d`](https://github.com/siemens/ix-icons/commit/d0faf3d2e7bda70005cdc266e06b60a2ec60f9ed) Thanks [@silviowolf](https://github.com/silviowolf)! - - AI related icons added
  - AAS (Asset Administration Shell) icons added
  - various other icons added

### Patch Changes

- [#120](https://github.com/siemens/ix-icons/pull/120) [`96a9a06`](https://github.com/siemens/ix-icons/commit/96a9a06e36ef7649796449f95491cf709d27b55b) Thanks [@nuke-ellington](https://github.com/nuke-ellington)! - Updated Stencil to latest version (`@stencil/core` 4.43.5, `@stencil/sass` 3.3.2)

## 3.4.0

### Minor Changes

- [#112](https://github.com/siemens/ix-icons/pull/112) [`7e99702`](https://github.com/siemens/ix-icons/commit/7e9970220d140476e5547891d50df4832d599df7) Thanks [@danielleroux](https://github.com/danielleroux)! - Add icon name as desc element to the svg

### Patch Changes

- [#114](https://github.com/siemens/ix-icons/pull/114) [`e344193`](https://github.com/siemens/ix-icons/commit/e3441939fa6364fa0ff0805587e5bcfd4d8d4872) Thanks [@danielleroux](https://github.com/danielleroux)! - Update stenicl to 4.41.3

## 3.3.0

### Minor Changes

- [#110](https://github.com/siemens/ix-icons/pull/110) [`c43faca`](https://github.com/siemens/ix-icons/commit/c43facac91ec5cfdcd6e3ea3691018cd90127705) Thanks [@silviowolf](https://github.com/silviowolf)! - ### Updated icons

  monitor-filled
  monitor
  screen-duplicate-filled
  screen-duplicate
  screen-filled
  screen
  screen-settings-filled
  screen-settings

  ### Added icons

  command-line-filled
  command-line
  operating-system-add
  operating-system-settings
  palette-filled
  palette
  theme-filled
  theme

### Patch Changes

- [`b6c6c33`](https://github.com/siemens/ix-icons/commit/b6c6c33b82f1ba0a03604cd787e9418054bf5a3c) Thanks [@danielleroux](https://github.com/danielleroux)! - Update stencil to 4.38.3

## 3.2.0

### Minor Changes

- [#100](https://github.com/siemens/ix-icons/pull/100) [`8ca028f`](https://github.com/siemens/ix-icons/commit/8ca028fc66fcf528019363042fe04634ccae2128) Thanks [@silviowolf](https://github.com/silviowolf)! - ### Updated icons

  Aligned angle of arrow tips to consistently 90°:

  - download
  - download-add
  - download-list
  - upload
  - upload-success
  - upload-failed
  - lower-limit
  - upper-limit

  Made the shape that stands for "document" square instead of portrait format to be more generic:

  - edit-document
  - edit-document-filled

  ### Added icons

  - app-update
  - cam-disk-600-seg
  - cam-disk-6k-seg
  - chart-error-bar
  - collapse-all
  - expand-all
  - helmet-safety
  - helmet-safety-filled
  - import-check
  - import-failed
  - import-progress
  - live-feed
  - output-cam
  - ruler-diagonal
  - send-right
  - send-right-filled
  - send-top-right
  - send-top-right-filled
  - sensor

- [#104](https://github.com/siemens/ix-icons/pull/104) [`4b442e4`](https://github.com/siemens/ix-icons/commit/4b442e44675cc01c2fb0a5e489722119f1dcf5d7) Thanks [@silviowolf](https://github.com/silviowolf)! - Icons view-box of 24x24 instead of the usual 512x512.

  ## Changed appearance of icons to outline style in order to add -filled variants:

  - maintenance
  - maintenance-info

  ## Added filled variants:

  - maintenance-filled
  - maintenance-info-filled

  ## Added new icons:

  - configuration-safety
  - connected-circle-filled
  - connected-circle
  - controller-device-safety
  - database-safety
  - disconnected-circle-filled
  - disconnected-circle
  - drive-safety
  - drive
  - emergency-stop-filled
  - flare
  - function-block-safety
  - generic-device-alarm
  - generic-device-brackets
  - generic-device-cancelled
  - generic-device-connected
  - generic-device-dashed
  - generic-device-disconnected
  - generic-device-error
  - generic-device-flare
  - generic-device-forced-mode
  - generic-device-incompatible
  - generic-device-io-unavailable
  - generic-device-lock
  - generic-device-maintenance
  - generic-device-pause
  - generic-device-play
  - generic-device-power-saving
  - generic-device-published
  - generic-device-question
  - generic-device-refresh
  - generic-device-reset
  - generic-device-restart
  - generic-device-rocket
  - generic-device-safety
  - generic-device-shield
  - generic-device-shutdown
  - generic-device-slash
  - generic-device-software-alarm
  - generic-device-standby
  - generic-device-stop-userprogram
  - generic-device-stop
  - generic-device-success
  - generic-device-synchronized
  - generic-device-traffic
  - generic-device
  - incompatible
  - maintenance-octagon-filled
  - maintenance-octagon
  - maintenance-rhomb-filled
  - maintenance-rhomb
  - maintenance-square-filled
  - maintenance-square
  - maintenance-triangle-filled
  - maintenance-triangle
  - profisafe-logo
  - restart
  - rocket-circle-filled
  - rocket-circle
  - safety-settings
  - shutdown
  - tag-safety-filled
  - tag-safety
  - traffic-left-right
  - update-application
  - warning-hexagon-filled
  - warning-hexagon
  - warning-octagon-filled
  - warning-octagon
  - warning-square-filled
  - warning-square

### Patch Changes

- [#98](https://github.com/siemens/ix-icons/pull/98) [`f4e3bdb`](https://github.com/siemens/ix-icons/commit/f4e3bdb8f8f1bcdffcce9775374f81c15ce5c65a) Thanks [@danielleroux](https://github.com/danielleroux)! - Update to stencil 4.36.2

- [#105](https://github.com/siemens/ix-icons/pull/105) [`4eb0d99`](https://github.com/siemens/ix-icons/commit/4eb0d99890f594326cd2badf16efaf668afd2a65) Thanks [@raghu-siemens](https://github.com/raghu-siemens)! - Try to decode custom SVG to prevent runtime parsing error.

## 3.1.1

### Patch Changes

- [#97](https://github.com/siemens/ix-icons/pull/97) [`d72a080`](https://github.com/siemens/ix-icons/commit/d72a080534c7ba7e518a008c3456045aa2e2eba3) Thanks [@danielleroux](https://github.com/danielleroux)! - Fix package exports to point to correct commonjs file

- [#94](https://github.com/siemens/ix-icons/pull/94) [`9c93993`](https://github.com/siemens/ix-icons/commit/9c93993160702514a61cf5065484a5664e3769cc) Thanks [@danielleroux](https://github.com/danielleroux)! - Update stencil to v4.35.3

- [#90](https://github.com/siemens/ix-icons/pull/90) [`5bd49d4`](https://github.com/siemens/ix-icons/commit/5bd49d417527978d8198f7b9d06b88413492925c) Thanks [@lzeiml](https://github.com/lzeiml)! - Set aria-hidden for icon svg
  Set "img" role for icon host element

## 3.1.0

### Minor Changes

- [#85](https://github.com/siemens/ix-icons/pull/85) [`ba9b506`](https://github.com/siemens/ix-icons/commit/ba9b5060f5b5ceeb852bd34a23512fb752f18354) Thanks [@danielleroux](https://github.com/danielleroux)! - Update dependencies, move stencil/core to devDependencies

### Patch Changes

- [#88](https://github.com/siemens/ix-icons/pull/88) [`c83174b`](https://github.com/siemens/ix-icons/commit/c83174bc3a468895113d0f6461e9fd97b58cd59b) Thanks [@silviowolf](https://github.com/silviowolf)! - Remove transparency form license.svg

  Fixes siemens/ix#1935

- [#86](https://github.com/siemens/ix-icons/pull/86) [`9bec0de`](https://github.com/siemens/ix-icons/commit/9bec0de543e2aefa5dcfd3fa11b7e71df6d7daa9) Thanks [@silviowolf](https://github.com/silviowolf)! - Update image for text-document

## 3.0.0

### Major Changes

- [#65](https://github.com/siemens/ix-icons/pull/65) [`0d271ac`](https://github.com/siemens/ix-icons/commit/0d271ac1791b007520cd00698ce2082a46a3f07d) Thanks [@danielleroux](https://github.com/danielleroux)! - - Add new set of icons

  - Icon replacements:

  | removed                      | replaced by                  |
  | ---------------------------- | ---------------------------- |
  | add-cirlce-small-filled      | add-circle-small-filled      |
  | asset-network-1              | asset-network-filled         |
  | battery-bolt                 | battery-charge               |
  | battery-upright-bolt         | battery-upright-charge       |
  | checkbox-component-checked   | checkbox                     |
  | corner-arrow-up-left         | arrow-up-left                |
  | draw-cirlce                  | draw-circle                  |
  | filter-outline               | filter                       |
  | folder-new-outline           | folder-new                   |
  | folder-open-outline          | folder-open                  |
  | folder-outline               | folder                       |
  | full-screeen-exit            | full-screen-exit             |
  | full-screeen                 | full-screen                  |
  | location-outline             | location                     |
  | new-indicator-filled         | add-circle-small-filled      |
  | new-indicator                | add-circle-small             |
  | no-anomaly                   | anomaly-none                 |
  | plant-outline                | plant                        |
  | tag-cirlce-arrow-down        | tag-circle-arrow-down        |
  | tag-cirlce-arrow-down-filled | tag-circle-arrow-down-filled |
  | thumb-filled                 | thumb-down-filled            |
  | user-reading-reading         | user-reading-filled          |

  - Icon `landing-page-logo` removed without an replacement

- [#65](https://github.com/siemens/ix-icons/pull/65) [`0d271ac`](https://github.com/siemens/ix-icons/commit/0d271ac1791b007520cd00698ce2082a46a3f07d) Thanks [@danielleroux](https://github.com/danielleroux)! - feat: remove prebundled icons

### Minor Changes

- [#83](https://github.com/siemens/ix-icons/pull/83) [`e2bf758`](https://github.com/siemens/ix-icons/commit/e2bf758b0b837796c0cd22f25d6424f9523878af) Thanks [@danielleroux](https://github.com/danielleroux)! - add table specific icons

  - table-add-column-right
  - table-add-row-below
  - table-insert-column-left
  - table-insert-column-right
  - table-insert-row-above
  - table-insert-row-below

- [#65](https://github.com/siemens/ix-icons/pull/65) [`0d271ac`](https://github.com/siemens/ix-icons/commit/0d271ac1791b007520cd00698ce2082a46a3f07d) Thanks [@danielleroux](https://github.com/danielleroux)! - Allow users to put specific icons into the cache.

- [#83](https://github.com/siemens/ix-icons/pull/83) [`e2bf758`](https://github.com/siemens/ix-icons/commit/e2bf758b0b837796c0cd22f25d6424f9523878af) Thanks [@danielleroux](https://github.com/danielleroux)! - Convert package to type module

- [#83](https://github.com/siemens/ix-icons/pull/83) [`e2bf758`](https://github.com/siemens/ix-icons/commit/e2bf758b0b837796c0cd22f25d6424f9523878af) Thanks [@danielleroux](https://github.com/danielleroux)! - - Update shapes of battery icons, affected icons:

  - battery-charge
  - battery-check
  - battery-empty-question
  - battery-exclamation
  - battery-full-check
  - battery-full
  - battery-half
  - battery-low
  - battery-quarter
  - battery-slash
  - battery-three-quarter
  - battery-upright-charge
  - battery-upright-check
  - battery-upright-empty-question
  - battery-upright-exclamation
  - battery-upright-full-check
  - battery-upright-full
  - battery-upright-half
  - battery-upright-low
  - battery-upright-quarter
  - battery-upright-slash
  - battery-upright-three-quarter

  - Update shape of cloud icons, affected icons:

    - cloud-download-add-filled
    - cloud-download-add
    - cloud-download-filled
    - cloud-download-list-filled
    - cloud-download-list
    - cloud-download
    - cloud-filled
    - cloud-new-filled
    - cloud-new
    - cloud-upload-filled
    - cloud-upload
    - cloud
    - cloud-cancelled-filled
    - cloud-cancelled
    - cloud-fail-filled
    - cloud-fail
    - cloud-rain-filled
    - cloud-rain
    - cloud-snow-filled
    - cloud-snow
    - cloud-success-filled
    - cloud-success
    - cloud-thunder-filled
    - cloud-thunder
    - sun-cloud-filled
    - sun-cloud

  - Add new icons

    - error-multiple-filled
    - error-multiple
    - info-multiple-filled
    - info-multiple
    - success-multiple-filled
    - success-multiple
    - warning-multiple-filled
    - warning-multiple
    - warning-rhomb-multiple-filled
    - warning-rhomb-multiple
    - asset-indoor
    - asset-outdoor
    - bug-runtime-filled
    - bug-runtime
    - capacity-check-filled
    - capacity-check
    - capacity-locked-filled
    - capacity-locked
    - capacity-pen-filled
    - capacity-pen
    - clock-person
    - communication-filled
    - communication
    - dashboard-pen-filled
    - dashboard-pen
    - device-manager
    - document-plus-minus-filled
    - document-plus-minus
    - export-check
    - export-failed
    - export-progress
    - extension
    - eye-dropper
    - folder-application-screen
    - folder-tag
    - grid-pen
    - id-filled
    - id
    - java-script-connection
    - list-percentage
    - lock-check
    - move-horizontally
    - move-vertically
    - pen-cancelled-filled
    - pen-cancelled
    - projects
    - remote-access (closes https://github.com/siemens/ix/issues/1673)
    - tag-connection-view
    - tree-two-level
    - trend-flat-curve
    - user-lock-filled
    - user-lock
    - user-management-settings-filled
    - user-management-settings

  - Fix ending of thermometer-filled not rounded

- [#65](https://github.com/siemens/ix-icons/pull/65) [`0d271ac`](https://github.com/siemens/ix-icons/commit/0d271ac1791b007520cd00698ce2082a46a3f07d) Thanks [@danielleroux](https://github.com/danielleroux)! - - Improve logging by including HTML element in output to identify the source component.
  - Update stencil version to 4.27.1

### Patch Changes

- [#83](https://github.com/siemens/ix-icons/pull/83) [`e2bf758`](https://github.com/siemens/ix-icons/commit/e2bf758b0b837796c0cd22f25d6424f9523878af) Thanks [@danielleroux](https://github.com/danielleroux)! - **ix-icon** component can now handle encoded URI strings

## 3.0.0-alpha.1

### Minor Changes

- [#77](https://github.com/siemens/ix-icons/pull/77) [`1d49f19`](https://github.com/siemens/ix-icons/commit/1d49f19ef80b5f39e8500bec9b0a78e2984a240b) Thanks [@danielleroux](https://github.com/danielleroux)! - Convert package to type module

## 3.0.0-alpha.0

### Major Changes

- [#65](https://github.com/siemens/ix-icons/pull/65) [`0d271ac`](https://github.com/siemens/ix-icons/commit/0d271ac1791b007520cd00698ce2082a46a3f07d) Thanks [@danielleroux](https://github.com/danielleroux)! - - Add new set of icons

  - Icon replacements:

  | removed                      | replaced by                  |
  | ---------------------------- | ---------------------------- |
  | add-cirlce-small-filled      | add-circle-small-filled      |
  | asset-network-1              | asset-network-filled         |
  | battery-bolt                 | battery-charge               |
  | battery-upright-bolt         | battery-upright-charge       |
  | checkbox-component-checked   | checkbox                     |
  | corner-arrow-up-left         | arrow-up-left                |
  | draw-cirlce                  | draw-circle                  |
  | filter-outline               | filter                       |
  | folder-new-outline           | folder-new                   |
  | folder-open-outline          | folder-open                  |
  | folder-outline               | folder                       |
  | full-screeen-exit            | full-screen-exit             |
  | full-screeen                 | full-screen                  |
  | location-outline             | location                     |
  | new-indicator-filled         | add-circle-small-filled      |
  | new-indicator                | add-circle-small             |
  | no-anomaly                   | anomaly-none                 |
  | plant-outline                | plant                        |
  | tag-cirlce-arrow-down        | tag-circle-arrow-down        |
  | tag-cirlce-arrow-down-filled | tag-circle-arrow-down-filled |
  | thumb-filled                 | thumb-down-filled            |
  | user-reading-reading         | user-reading-filled          |

  - Icon `landing-page-logo` removed without an replacement

- [#65](https://github.com/siemens/ix-icons/pull/65) [`0d271ac`](https://github.com/siemens/ix-icons/commit/0d271ac1791b007520cd00698ce2082a46a3f07d) Thanks [@danielleroux](https://github.com/danielleroux)! - feat: remove prebundled icons

### Minor Changes

- [#65](https://github.com/siemens/ix-icons/pull/65) [`0d271ac`](https://github.com/siemens/ix-icons/commit/0d271ac1791b007520cd00698ce2082a46a3f07d) Thanks [@danielleroux](https://github.com/danielleroux)! - Allow users to put specific icons into the cache.

- [#65](https://github.com/siemens/ix-icons/pull/65) [`0d271ac`](https://github.com/siemens/ix-icons/commit/0d271ac1791b007520cd00698ce2082a46a3f07d) Thanks [@danielleroux](https://github.com/danielleroux)! - - Improve logging by including HTML element in output to identify the source component.
  - Update stencil version to 4.27.1

## 2.2.0

### Minor Changes

- [#56](https://github.com/siemens/ix-icons/pull/56) [`858426a`](https://github.com/siemens/ix-icons/commit/858426a71e0c50acf700c59a1aff70f63b0ac2fd) Thanks [@danielleroux](https://github.com/danielleroux)! - feat: fetch svg from asset path

- [#59](https://github.com/siemens/ix-icons/pull/59) [`ca808ce`](https://github.com/siemens/ix-icons/commit/ca808ce7d5239c5e9db9a2e9e760276004e6ccc1) Thanks [@silviowolf](https://github.com/silviowolf)! - feat: add additional icons
