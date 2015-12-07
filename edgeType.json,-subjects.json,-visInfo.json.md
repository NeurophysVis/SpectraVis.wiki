These three files define basic information for labeling.

## subjects.json
This file gives information about the subject as well as the corresponding brain image.
+  subjectID: corresponds to a unique identifying key for a subject
+  brainFilename: name of associated brain image file
+  brainXLim: array containing minimum and maximum x-coordinates for the brain image file. Defines a relative coordinate system.
+  brainYLim: array containing minimum and maximum y-coordinates for the brain image file. Defines a relative coordinate system.
+  brainXpixels: width of the brain image
+  brainYpixels: height of the brain image

````
[
	{
		"subjectID": "D",
		"brainFilename": "brainImage_D.png",
		"brainXLim": [-67.08,115.79],
		"brainYLim": [-46.00,78.01],
		"brainXpixels": 576.00,
		"brainYpixels": 391.00
	},
	{
		"subjectID": "E",
		"brainFilename": "brainImage_E.png",
		"brainXLim": [-99.24,68.25],
		"brainYLim": [-52.26,78.85],
		"brainXpixels": 576.00,
		"brainYpixels": 451.00
	}
]
````