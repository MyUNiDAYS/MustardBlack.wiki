Assets are css, javascript, images etc that are used by an [Area](Areas) of your [Application](Applications).

Assets need to live in following folder structure:

```
~/areas/area-name/assets/styles
~/areas/area-name/assets/scripts
~/areas/area-name/assets/images
```

Assets are specific to each area, if different parts of your [Application](Applications) do not need different styles and scripts (broadly speaking, we don't mean page-specific here) then you only need a single [Area](Areas).

To include styles and scripts within your page, use this syntax:

```
<script type="text/javascript" src="/@Url.AssetName(AssetFormat.Js)"></script>
<link rel="stylesheet" type="text/css" href="/@Url.AssetName(AssetFormat.Css)"/>
```