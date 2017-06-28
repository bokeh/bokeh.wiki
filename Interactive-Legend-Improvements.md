This document tries to capture many potential legend improvements that we might want to make. Once there is agreement on the content of these proposed improvements, they can be converted into GitHub issues and prioritized. 

## Moveable

The ability to drag the legend to a new position. Presumably this would only apply to legends inside the central "plot area" and not to legends in layouts around the perimeter. 

## Scale-able

The ability to scale or format a legend via multiple rows/ columns or a scrollable legend area similair to that of a long multiselect widget would be more capable of handling large amounts of legend glyphs (#3880)

## Inspectable

A user might want to move a legend by dragging for the purpose of placing it in a visually optimal location. But to make this persistent, the actual code that generates the legend needs to be configured with that new location. A legend should have some way to report its current location in a way that could be fed back into the code so that that location is reproduced exactly. 

## Hover Synchronization

If a glyph has a hover policy defined then a legend glyph should highlight anytime the plot glyph is highlighted, and vice versa. If there is not a hover policy on the glyph then there is also no hover highlight on the legend. This should also be configurable, in case a user does not want the legend glyph to ever show a hover highlight, even if the glyph has a hover policy.

## De-emphasis

It should be possible to click a row in a legend and that row "de-emphasized", for instance changed to some kind of light "washed out" appearance. When this happens, the glyphs in the plot area could either be similarly de-emphasized, or made completely invisible, according to user preference. The visual policy for "de-emphasis" should be specified by another glyph policy (in the same manner as `selection_glyph`, `hover_glyph`, etc.) In case a "de-emphasis" glyph policy is not provided, it should default to be the same as the `nonselection_glyph`)

This should be configurable, in case a user does not want glyphs to be able to be de-emphasized or hidden. It should also be configurable as to which rows of the legend start out initially de-emphasized, if any. 

**Question:** What is a better name than `deemphasis_glyph`? 
* belittle_glyph?
* demote_glyph/ promote_glyph as a way of providing emphasis and de-emphasis

**Question:** What is the right thing to do with respect to selections and inspections when glyphs are invisible or de-emphasized? Should they be turned off unconditionally?

**Question:** Is there any use-case to also make a legend glyph invisible/removed? If so, is there a simple, discoverable UI to restore it to the legend?

## Generic Visuals

Right now specifying a `GlyphRenderer` in a `LegendItem` results in a faithful visual representation of the `glyph` in the legend, if possible (e.g., a legend for a triangle marker is drawn as a triangle). Some glyphs only draw generic shaded rectangles or lines in legends. However a user may wish to choose a generic representation, even if a specific representation is possible. For instance, the user might want shaded rectangles or circles regardless, in order to primarily draw attention the colors instead of the shapes. 

## Representative Point Control

Right now the "representative point" is not exposed to users. It could be useful to allow users to specify this, either explicitly, or by providing a JS function to compute it. 

## Callbacks

Several of the above interactions might be appropriate places to allow `CustomJS` callbacks. 