# leetcode-difficulty-rating-extension

> [!NOTE]
> This repo is a custom fork of [boenshao/leetcode-difficulty-rating-extension](https://github.com/boenshao/leetcode-difficulty-rating-extension).
> I have since migrated the extension to safari for local use under `safari_build/**`.
> The underlying logic and code is entirely attributed to [boenshao](https://github.com/boenshao).

<br />

[![chrome web store](https://developer.chrome.com/static/docs/webstore/branding/image/UV4C4ybeBTsZt43U4xis.png)](https://chrome.google.com/webstore/detail/leetcode-difficulty-ratin/hedijgjklbddpidomdhhngflipnibhca)
[![firefox add-on](https://extensionworkshop.com/assets/img/documentation/publish/get-the-addon-178x60px.dad84b42.png)](https://addons.mozilla.org/en-US/firefox/addon/leetcode-difficulty-rating/)

## Introduction

Replace Leetcode problem's difficulty with a more precise contest rating sourced from [here](https://github.com/zerotrac/leetcode_problem_rating).

The green/yellow/red text color is preserved, so you can still tell the official difficulty.

Problems in 1st-62nd weekly contests and problems that did not come from contests don’t have rating data and "N/A" is shown by default. To show the original rating, click the extension icon on the top right of the browser and disable "Show N/A if no rating is available".

## Preview

![screenshot-1](/images/screenshot-1.png)
![screenshot-2](/images/screenshot-2.png)

## Installation

### Chrome Web Store

* [Leetcode Difficulty Rating](https://chrome.google.com/webstore/detail/leetcode-difficulty-ratin/hedijgjklbddpidomdhhngflipnibhca)

### Manually

1. Clone this repository
2. Open the browser and go to `chrome://extensions/`
3. Enable `Developer mode` on the top-right
4. Click `Load unpacked` on the top-left
5. Select the cloned repository

### Safari

1. Clone this repository
2. Open `safari-build/Leetcode Difficulty Rating/Leetcode Difficulty Rating.xcodeproj` in Xcode
3. Build and run the app once to register the extension
4. Open Safari settings, go to the `Extensions` tab, and enable `Leetcode Difficulty Rating`

## Acknowledgement

* Ratings are based on <https://github.com/zerotrac/leetcode_problem_rating>
