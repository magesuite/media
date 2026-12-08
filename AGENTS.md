# MageSuite_Media

## Overview

- Module: `MageSuite_Media`
- Namespace: `MageSuite\Media`
- Package: `creativestyle/magesuite-media`
- GitLab repo: `magesuite/media`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Catalog`, `Magento_Eav` (not declared): product gallery tables, `media_image` attributes, product form gallery block
  - `Magento_MediaStorage` (declared): image adapter used for thumbnails
- Admin config: MageSuite tab, section `magesuite_media` (default scope only)
- ACL: `MageSuite_Media::config`
- Config reader: `Helper/Configuration.php`

## Summary

Tools for product and WYSIWYG media: a "Use default" checkbox on the product gallery in store view scope that drops all store-view image data, and an optional cleanup (on product save, by cron or CLI) that removes store-view gallery rows and image-role values identical to the default values so images keep inheriting from the default store view. It also ships `Service/Thumbnail/Generator.php`, which writes responsive `.thumbs/<width>/` copies of images and is used by `magesuite-frontend` and `magesuite-content-constructor-frontend`.

## Features

### 1. "Use default" checkbox for product images (MGP-788)

- Why: reset a product's images in a store view to the default values in one step
- Entry: `Plugin/Block/Adminhtml/Product/Helper/Form/Gallery/AddUseDefaultField.php`, after `getContentHtml` on `\Magento\Catalog\Block\Adminhtml\Product\Helper\Form\Gallery`, `etc/adminhtml/di.xml`, sortOrder 10; `Plugin/Catalog/Model/Product/RemoveMediaStoreData.php`, after `afterSave` on `ProductInterface`, global `etc/di.xml`, sortOrder 200
- DB: `use_default_media` product attribute (`Setup/Patch/Data/AddUseDefaultMediaAttribute.php`); its group `default-images-and-videos` is deleted again by `RemoveUseDefaultImagesAndVideosGroup.php`, so the attribute exists but is in no attribute set
- Logic:
  - checkbox rendered only with a `store` request param; checked when `Model/ResourceModel/UseDefaultMediaAttribute::hasStoreData()` finds no store rows
  - on save with `product[use_default_media]` posted non-empty and a store ID: deletes the product's rows for that store in `catalog_product_entity_gallery`, `catalog_product_entity_media_gallery_value` and all `media_image` attribute value tables
- Gotchas:
  - the save plugin reads the global request, so any product save during a request carrying that POST field triggers the deletion
  - `UseDefaultMediaAttribute` builds table names as `catalog_product_entity_<backend_type>` and uses the adapter's `getTableName()` (no table prefix); `hasStoreData()` compares the link field to the entity ID, so on Adobe Commerce (`row_id`) the checkbox state can be wrong

### 2. Remove redundant store-view image data (IPET-3428)

- Why: store views should inherit product images from the default scope; identical copies made on create/duplicate block that inheritance
- Entry: `Plugin/Catalog/Model/Product/RemoveRedundantMediaStoreData.php` (after `afterSave`, global, sortOrder 210), `Cron/RemoveRedundantStoreMediaData.php` (job `remove_redundant_store_media_data`, group `default`), CLI `magesuite:media:remove-redundant-store-data` (`--dry-run`, `--store`, `--product-ids`); all delegate to `Service/RemoveRedundantStoreMediaData.php` → `Model/ResourceModel/RedundantStoreMediaData.php`
- Config: `magesuite_media/redundant_store_data/remove_on_save` (default `0`), `remove_by_cron` (`0`), `cron_schedule` (`0 3 * * *`)
- Logic:
  - gallery rows: a store row in `catalog_product_entity_media_gallery_value` is deleted when `label`, `position` and `disabled` each are NULL or binary-equal to the store 0 row of the same `value_id`
  - store rows with store-specific video data (`catalog_product_entity_media_gallery_value_video`) are kept
  - image roles: store values of all `media_image` attributes (backend table from the attribute) equal to the store 0 value are deleted
  - full runs go in batches of 1000 product IDs by last ID; link field from `MetadataPool`, so Adobe Commerce is supported
- Gotchas:
  - the save plugin runs only for a non-default store ID and is independent of the "Use default" checkbox
  - the CLI ignores `remove_by_cron`/`remove_on_save` and always runs

### 3. Thumbnail generator

- Entry: `Service/Thumbnail/Generator.php::generateThumbnails($source, $type, $widths)`
- Logic:
  - writes resized copies to `<image dir>/.thumbs/<width>/<file name>`; widths `480, 768, 1024, 1440, 1920`, or `480, 960` for type `category`; widths not below the original are skipped
- Gotchas:
  - used by `magesuite-frontend` (`Plugin/ResizeWysiwygImage.php`, `Plugin/ResizeCategoryImageTeaser.php`) and `magesuite-content-constructor-frontend` (`Service/MediaResolver.php`), which also rely on the `.thumbs/<width>/` layout and the width constants

## Dead code

- `Service/MediaResolver.php`, `Service/MediaUrlParser.php`, `Service/SrcSet/Generator.php`: no caller found in `vendor/creativestyle` or `app/code` (checked FQCNs in PHP, XML, PHTML); srcset generation lives in `magesuite-content-constructor-frontend/Service/MediaResolver.php` since MGS-5795 removed this module's `SrcSetResolver`. Other projects may still use them

## Known inaccuracies

- `etc/changelog.xml` ends at v1.1.5 (2022); the v1.1.5 entry cites `MGP-3221` while the branch was `mgs-3221`, and `MGS-3221` is an unrelated content constructor ticket
- `etc/module.xml` sequences only `Magento_MediaStorage`; `Magento_Catalog` and `Magento_Eav` are used but not declared
- `README.md` only links to a Confluence page

## Tests

- Integration: `Test/Integration/Model/ResourceModel/RedundantStoreMediaDataTest.php`, `Test/Integration/Plugin/Catalog/Model/Product/` (both save plugins), fixture `product_with_multiple_images.php`
- Unit: `MediaResolver`, `MediaUrlParser`, `SrcSet/Generator`, `Thumbnail/Generator` with images in `Test/Unit/assets/`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-media/Test/Integration/` (run as in `mgs-cli`)
- Not covered: the admin checkbox rendering, the cron and CLI entry points
