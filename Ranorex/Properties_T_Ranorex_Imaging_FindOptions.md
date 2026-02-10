# FindOptions Properties

> **Summary:** Gets or set a value specifying if the best (true) or the first (false) match found in a call to FindSingle(Element, Bitmap) should be returned.


| | FindOptions Properties |
|---|---|

 
The [Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md) type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [BestMatch](P_Ranorex_Imaging_FindOptions_BestMatch.md) | Gets or set a value specifying if the best ( true ) or the first ( false ) match found in a call to [FindSingle(Element, Bitmap)](M_Ranorex_Imaging_FindSingle.md) should be returned. |
| | [Clipping](P_Ranorex_Imaging_FindOptions_Clipping.md) | Gets or sets a clipping rectangle in the image that defines the region where the search takes place, i.e. not the whole image is searched but only this rectangle inside it. |
| | [Default](P_Ranorex_Imaging_FindOptions_Default.md) | Gets or set the default options for image find methods. |
| | [DownsizeTargetCosts](P_Ranorex_Imaging_FindOptions_DownsizeTargetCosts.md) | Gets or sets a value that defines the estimated costs (time) for searching an image. If [Downsize](T_Ranorex_Imaging_Preprocessings.md) is set as a preprocessing step, the image and feature bitmaps are tried to be downsized so that the estimated search costs match this value. |
| | [IgnoreRectangles](P_Ranorex_Imaging_FindOptions_IgnoreRectangles.md) | Gets or sets a list of ignoring rectangles in the image which define regions the search ignores, i.e. the whole image is searched except the defined region. |
| | [Preprocessing](P_Ranorex_Imaging_FindOptions_Preprocessing.md) | Gets or sets the preprocessing steps that are performed to the image and the feature bitmaps before searching. |
| | [Similarity](P_Ranorex_Imaging_FindOptions_Similarity.md) | Gets or sets the minimum similarity that the feature needs to have with the image to be considered a match. |
| | [Timeout](P_Ranorex_Imaging_FindOptions_Timeout.md) | Gets or sets the timeout used to search for the specified feature. |

 Top See Also 
#### Reference
 Imaging FindOptions Class Ranorex Namespace