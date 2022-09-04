You can use the Roomle Configurator block in any field where the block has been enabled.

To get started, add a new block and select the "Roomle Configurator" block type. The block starts out empty. To edit the block content, click "Edit" or double-click the block placeholder. You are greeted with the "Products" tab of the block:

## Products

<img src="products.png" width="800" alt="Screenshot of the products tab">

Every Roomle Configurator requires the **main product ID**. The main product will be displayed by default once the page is loaded. Please enter either a Roomle item ID (with one colon) or a Roomle configuration ID (with two colons). You can find both IDs in Rubens Admin.

You can (but don't have to) set up **variants** for the configurator. Variants are displayed above the configurator and visitors can click on each variant to immediately load it into the configurator. This can be used to present configuration suggestions:

<img src="variant.png" width="800" alt="Screenshot of the products tab with a variant selected">

Each variant must again be configured with an **item or configuration ID**. You must also set a **title** to describe the variant. Additionally you may set a **subtitle** and select an **image** to display with the variant. If you don't enter a subtitle, the subtitle will be omitted. If you don't select an image, the perspective rendering will be displayed instead.

## Settings

The "Settings" tab of the block allows to customize advanced settings. You generally don't need to change these if sensible global defaults have been set for your site.

You can read more about the settings in the [configuration docs](Configuration).

## Block preview

The block preview displays the rendering of the main product and each of the configured variants:

![Screenshot of the Roomle block in the Kirby Panel](https://github.com/lukasbestle/kirby-roomle/raw/main/screenshot.png)
