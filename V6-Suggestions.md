# Suggestions for V6

This is a bit of a brain dump, and potentially slightly disorganized. Feel free to add to this.

## Annotations:
* Custom annotations vs SDK native annotations in the current version feels clunky. A single Annotation component with a prop that allows you to pass in a view would be preferable over an Annotations component added into render for custom annotations, and an array passed to a prop for native.

## Polylines:
* Having a callback for polyline onTap would be greatly desired. Right now I am doing an onTap on the MapView, then getting the coordinates for my tap location, and looping through all the known polylines coordinates in the current state, calculating the distance, and comparing against a dynamically adjusting buffer based on zoom level for more accurate behavior. In order to achieve a callout, I place a custom marker annotation on the line at the nearest coordinate to the tap, since my custom markers have custom callouts, this works, but is not extremely efficient.

## Offline Maps:
* I really like the built-in conversion of name into the metadata in the SDK that we currently have. Would love to keep that feature.
* Suspend has always been iffy. I think this is upstream, but if not, a more instantaneous result would be better.

## MapView:
* Working around the Android SDK's SurfaceView has always been a challenge. A built in way to support multiple MapViews displayed at once would be great and save customers a lot of boilerplate workaround code and forked repos.

## Layers:
* On Android at least, custom annotations are laggy and animations don't always work. The only way to have responsive animated annotations like on SnapChat's map is with a custom SymbolLayer. Custom annotation views can be converted to a bitmap drawn on a layer behind the scenes to avoid lag, but idk what the performance would be an how animations would work.

## Layer Animations:
* Layer styles can be animated with ValueAnimator on Android, but how to do it from React Native? Maybe pass Animated.Value as a style prop?

## Remote image urls:
* Support for remote image urls as a SymbolLayer's icon and as annotations would be great. Downloading the image in JS and passing a Bitmap to MapBox could also work but RN doesn't have great support for Bitmaps (the closest I can think of is `react-native-fetch-blob`).