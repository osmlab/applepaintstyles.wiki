# Welcome to the applepaintstyles wiki!

### Table of Contents  
[1. Style Information](#style-information)

[2. User Guide](#user-guide)

[3. Setting Documentation](#setting-documentation)
<details>
  <summary>Click to see all settings!</summary>
  
  1. [Display address labels](#display-address-labels)
  2. [Areas drawn with partial fill](#areas-drawn-with-partial-fill)
  3. [Hide tagged waynodes at low zoom](#Hide-tagged-waynodes-at-low-zoom)
  4. [Large nodes (all zoom levels)](#Large-nodes-all-zoom-levels)
  5. [Display highway ref labels](#Display-highway-ref-labels)
  6. [Display larger highway and place name labels](#Display-larger-highway-and-place-name-labels)
  7. [Display destinations on ways and relations](#Display-destinations-on-ways-and-relations)
  8. [Remove all street labels](#Remove-all-street-labels)
  9. [Hide icons (at low zoom)](#Hide-icons-at-low-zoom)
  10. [Highlight continuous roads](#Highlight-continuous-roads)
  11. [Inline validation checks](#Inline-validation-checks)
  12. [Z-Index check](#Z-Index-check)
  13. [Sensitive features](#Sensitive-features)
  14. [Highlight highways by int_ref Tag](#Highlight-highways-by-int_ref-Tag)
  15. [Check for missing or mismatching refs](#Check-for-missing-or-mismatching-refs)
  16. [Highlight one-way roads](#Highlight-one-way-roads)
  17. [Highlight bus routes](#Highlight-bus-routes)
  18. [Highlight highways by ref tag](#Highlight-highways-by-ref-tag)
  19. [Highlight associatedStreets](#Highlight-associatedStreets)
  20. [Show landuse labels](#Show-landuse-labels)
  21. [Show unconnected nodes](#Show-unconnected-nodes)
  22. [Alternative highways](#Alternative-highways)
  23. [Highlight pedestrian accessibility](#Highlight-pedestrian-accessibility)

</details>

[4. Style Guide](#style-guide)

[5. Additional Information](#additional-information)

## Style Information
JOSM uses MapCSS stylesheets to customize the map display. Using a series of selectors and declarations, a stylesheet is made up of a series of rules which dictate how different elements style on the map. This stylesheet is intended to be used as a base style which replaces the JOSM default base style. 
[[https://github.com/osmlab/applepaintstyles/blob/images/images/GeneralInterchange2.png]]

## User Guide
### JOSM Preferences Installation
Use this method for simple installation via JOSM map paint style preferences

1. Open JOSM preferences and navigate to the Map Paint Styles tab
2. In the Available Styles window, select "Apple Paint Style"
3. Click the arrow button to add the paint style to your list of Active Styles
4. Click OK

_Notes:_
  * _For additional help, see the [JOSM Map Styles wiki page](https://josm.openstreetmap.de/wiki/Styles#Activatingmorestyles)_


### Local Copy Installation
Use this method for manual updates

1. Copy a zipped version of this repo by clicking 'Clone or download' -> 'Download ZIP'. Unzip this file into a directory of your choosing.
[[https://github.com/osmlab/applepaintstyles/blob/images/images/GithubClone.png]]

2. Open JOSM preferences and navigate to Map Paint Styles (third icon down, second over):
   - "+" under Active styles.
   - Name the style.
   - For 'URL / File', navigate to the directory from Step 1, and select the file with the '.mapcss' file extension. 
   - Ok.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/JOSMPaintPrefs.png]]

3. Installed! You should now see the paint style in the 'Map Paint Styles' window.

_Notes:_
  * _If you do not download a zipped copy, all icons could be broken!_
  * _Enabling other paint styles may cause unintended display issues!_ 

### Github Remote URL Installation
Use this method for automatic updates

1. Copy HTTPS link to GitHub by clicking 'Clone or download'
   - Ensure dialog box says "Clone with HTTPS". If not, click 'Use HTTPS'
   - Copy URL

2. Open JOSM preferences and navigate to Map Paint Styles (third icon down, second over):
   - "+" under Active styles.
   - Name the style.
   - Paste the repo link from Step 1 into 'URL / File'. 
       - ```https://github.com/osmlab/applepaintstyles/archive/main.zip```
   - Ok.

3. Installed! You should now see the paint style in the 'Map Paint Styles' window.

_Notes:_
  * _If you do not download a zipped copy, all icons could be broken!_
  * _Enabling other paint styles may cause unintended display issues!_ 

### Usage

By default the 'Hide icons (at low zoom)', 'Areas drawn with partial fill', 'Inline validation checks', 'Sensitive features', and 'Hide tagged waynodes at low zoom' settings are turned on. To enable and disable these and other settings: 
1. Right click on the paint style -> Left click 'Style settings'

2. Select the appropriate setting group:
   - **Feature/Label Display Settings** contains settings which dictate general map feature display and labeling
   - **Tag/Geometry Check Settings** contains settings which operate based on specific tag or geometry interactions
   - **Alternative Settings** contains settings which offer an alternative to the base style
[[https://github.com/osmlab/applepaintstyles/blob/images/images/PaintStyleSettings.png]]

3. Select the appropriate setting(s)
   - [Click here](#setting-documentation) for more information on settings

4. Remember that having other paint styles active simultaneously may cause unintended display issues. It is recommended that other styles sit below this style in the 'Map Paint Styles' window.


## Setting Documentation
Here is documentation on each setting within the paint style
* #### Display address labels
Enabling this setting will display the 'name' field of any POI (Point of Interest). This includes building names, address numbers, shop names, and tourism feature names.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/POILabel.png]]

* #### Areas drawn with partial fill
Enabling this setting will cause area features to only style around the border of the feature. This helps with visibility and rendering when multiple areas overlap.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/AreaPartialFill.png]]

* #### Hide tagged waynodes at low zoom
Enabling this setting will hide nodes which have tags on them, and that are part of a way. 

* #### Large nodes (all zoom levels)
Enabling this setting will enlarge connection nodes.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/LargeNodes.png]]

* #### Display highway ref labels
Enabling this setting will display the 'ref' tag, instead of the 'name' tag, on highway features.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/RefLabels.png]]

* #### Display larger highway and place name labels
Enabling this setting will enlarge the 'name' label on highway and place features. It will also render these labels at lower zoom levels.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/LargeHighwayPlaceLabels.png]]

* #### Display destinations on ways and relations
Enabling this setting will highlight features with any 'destination' tag or a member of a 'destination_sign' relation. It will also display a label for the 'from' and 'to' roles if applicable. 

[[https://github.com/osmlab/applepaintstyles/blob/images/images/Destinations.png]]

* #### Remove all street labels
Enabling this setting will remove all labels on highway features. This is useful in data dense areas, or at low zoom levels. 

[[https://github.com/osmlab/applepaintstyles/blob/images/images/RemoveStreetLabels.png]]

* #### Hide icons (at low zoom)
Enabling this setting will hide POI icons and their labels at low zoom.


* #### Highlight continuous roads
Enabling this setting will highlight roads segments based on their way ID. Each road segment will be styled using one of 32 random colors. This can be used to identify roads which may need to be split. 

[[https://github.com/osmlab/applepaintstyles/blob/images/images/ContinuousRoads.png]]

* #### Inline validation checks
Enabling this setting will highlight a variety of data validation errors directly in the map display without having to validate!

>  - **Roundabout Check**: Check for missing 'roundabout' tags on circular geometry
[[https://github.com/osmlab/applepaintstyles/blob/images/images/RoundaboutCheck.png]]
>  - **Motorway Oneway Checks**: Check for 'oneway' tags on motorway and motorway_links 
[[https://github.com/osmlab/applepaintstyles/blob/images/images/MotorwayOneway.png]]
>  - **Suspicious Roundabout Check**: Check for incorrect 'oneway' direction on roundabouts
[[https://github.com/osmlab/applepaintstyles/blob/images/images/SuspiciousRoundabout.png]]
>  - **Large Building (area > 520000)**: Check for buildings which are larger than 520000 sq. m.
[[https://github.com/osmlab/applepaintstyles/blob/images/images/LargeBuilding.png]]
>  - **Building Crossing Building**: Check for buildings with overlapping geometry
[[https://github.com/osmlab/applepaintstyles/blob/images/images/OverlappingBuildings.png]]
>  - **Floating Roads Check**: Check for roads which do not connect to any other features
[[https://github.com/osmlab/applepaintstyles/blob/images/images/FloatingRoad.png]]
>  - **Dead-End Oneways**: Check for 'oneway' segments which dead end
[[https://github.com/osmlab/applepaintstyles/blob/images/images/DeadEndOneway.png]]
>  - **Bad Building Values**: Check for 'building' values which are suspicious or deprecated
[[https://github.com/osmlab/applepaintstyles/blob/images/images/BadBuildingValue.png]]
>  - **Buildings as Water or Roads**: Check for 'building' features with 'highway' or 'waterway' tags
[[https://github.com/osmlab/applepaintstyles/blob/images/images/BuildingAsRoad.png]]
>  - **Building Intersecting Road Checks**: Check for buildings which intersect roads
[[https://github.com/osmlab/applepaintstyles/blob/images/images/building_connected_road.png]]
>  - **Building Inside Building**: Check for building features which reside inside other building features
[[https://github.com/osmlab/applepaintstyles/blob/images/images/BuildingInBuilding.png]]
>  - **Water Snapped to Roads and Buildings**: Check for water features (ways only) which are snapped to roads or buildings 
[[https://github.com/osmlab/applepaintstyles/blob/images/images/water_connected_building_road.png]]
>  - **Buildings Within Water**: Check for buildings which reside inside water features
[[https://github.com/osmlab/applepaintstyles/blob/images/images/BuildingWithinWater.png]]
>  - **Waterways Crossing With Buildings**: Check for waterways which cross building geometry
[[https://github.com/osmlab/applepaintstyles/blob/images/images/BuildingCrossingWater.png]]
>  - **Strange Character in Tag**: Check for strange characters in Key(s): `+`
`/`
`&`
`<`
`>`
`;`
`'`
`"`
`%`
`#`
`@`
`\`
`,`
`.`
`{`
`}`
`?`
`*`
`^`
`$` 
[[https://github.com/osmlab/applepaintstyles/blob/images/images/strange_character_key.png]]
>  - **Invalid Multipolygon Check**: Identifies when outer member overlaps with another outer member, Identifies inner member intersecting with an outer member (both on the node and polygon), Identifies an outer member within an inner member
[[https://github.com/osmlab/applepaintstyles/blob/images/images/invalid_polygon.png]] 

* #### Z-Index check
Enabling this setting will highlight features based on their 'layer' tag.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/ZIndexCheck.png]]

* #### Sensitive features
Enabling this setting will highlight features which are sensitive or require additional caution when editing. Examples include admin boundaries, military features, and place features.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/SensitiveFeature.png]]

* #### Highlight highways by int_ref Tag
Enabling this setting will highlight highways with an 'int_ref' tag using one of 32 random colors. This can be used to check for gaps or inconsistencies in the 'int_ref' road network.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/HighlightIntRef.png]]

* #### Check for missing or mismatching refs
Enabling this setting will highlight roads with missing 'ref' tags, or roads where there is a mismatch between the 'ref' value on the way and the relation.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/MissingRef.png]]

* #### Highlight one-way roads
Enabling this setting will highlight roads with a 'oneway' tag.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/HighlightOneway.png]]

* #### Highlight bus routes
Enabling this setting will highlight bus route relations using one of 32 random colors.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/HighlighBusRoutes.png]]

* #### Highlight highways by ref tag
Enabling this setting will highlight highways with a 'ref' tag using one of 32 random colors. This can be used to check for gaps or inconsistencies in the 'ref' road network.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/HighlightRef.png]]

* #### Highlight associatedStreets
Enabling this setting will highlight all members of an 'associatedStreet' relation using one of 32 random colors.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/HighlightAssociatedStreets.png]]

* #### Show landuse labels
Enabling this setting will label landuse features with their 'landuse' tag. 

[[https://github.com/osmlab/applepaintstyles/blob/images/images/ShowLanduseLabels.png]]

* #### Show unconnected nodes
Enabling this setting will highlight waynodes which do not connect to another feature. 

[[https://github.com/osmlab/applepaintstyles/blob/images/images/UnconnectedNodes.png]]

* #### Alternative highways
Enabling this setting will change the base style.

[[https://github.com/osmlab/applepaintstyles/blob/images/images/AlternateHighway.png]]

* #### Highlight pedestrian accessibility
Enabling this setting will highlight pedestrian tags using green (can access) or red (cannot access) coloring, designated access icons and sidewalk hashing. 

[[https://github.com/osmlab/applepaintstyles/blob/images/images/pedestrian-access.png]]


### Style Guide
Here is a guide on the general format of the style, as well as guidelines for contributing

**Indentation** 4 spaces


**Declaration Format**
Correct:
```
#selector-1 {
    symbol-fill-opacity: 1;
    symbol-fill-color: #000000;
}
```

```
#selector-1,
#selector-2,
#selector-3 {
    symbol-fill-opacity: 1;
    symbol-fill-color: #000000;	
}
```

Incorrect:
```
#selector-1 
{
    symbol-fill-opacity: 1;
    symbol-fill-color: #000000;
}
```
```
#selector-1, #selector-2, #selector-3 {
    symbol-fill-opacity: 1;
    symbol-fill-color: #000000;	
}
```

**Commenting and Headings**
```
/*----------------------------------------------------------------------------------------------------------------------*\
                                             Use this comment block for headings
\*----------------------------------------------------------------------------------------------------------------------*/
```
```
/*******************************************/
/* Use this comment block for sub-headings */
/*******************************************/
```
```
/* Use this comment block for a basic, one line comment */
```

## Additional Information

For more information, please contact [Andrew Wiseman](https://www.openstreetmap.org/user/andrewwiseman).
