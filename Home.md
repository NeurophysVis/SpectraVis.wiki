SpectraVis expects the following file structure in order to run.

```
spectravis/
  index.html
  css/
    main.css
  js/
    main.js
    vendor.js
  DATA/
    brainImages/
      brainImage_(SUBJECTID).png
    channels_(SUBJECTID).json
    edges_(SUBJECTID)_(EDGESTATID).json
    spectrogram_(SUBJECTID)_(CHANNELID).json
    subjects.json
    visInfo.json
    edgeTypes.json
```

where:

+  **SUBJECTID** corresponds to a unique identifying key for a subject defined in `subjects.json`
+  **EDGESTATID** corresponds to the unique identifying key for a given edge statistic defined in the `edgeTypes.json`
+  **CHANNELID** corresponds to the unique identifying key for a channel/sensor (e.g. an electrode).

`main.js` and `vendor.js` contain all the javascript needed to run the application. `vendor.js` consists of external libraries needed to run the code in `main.js`.

All `.json` files should be placed in the DATA folder. You can find more information about each of these `.json` files in the wiki:
+  [channels_(SUBJECTID).json](https://github.com/edeno/SpectraVis/wiki/channels_%28SUBJECTID%29.json)
+  [edges_(SUBJECTID)_(EDGETYPEID).json](https://github.com/edeno/SpectraVis/wiki/edges_%28SUBJECTID%29_%28EDGETYPEID%29.json)
+  [subjects.json](https://github.com/edeno/SpectraVis/wiki/edgeType.json,-subjects.json,-visInfo.json#subjectsjson)
+  [visInfo.json](https://github.com/edeno/SpectraVis/wiki/edgeType.json,-subjects.json,-visInfo.json#visinfojson)
+  [edgeTypes.json](https://github.com/edeno/SpectraVis/wiki/edgeType.json,-subjects.json,-visInfo.json#edgetypesjson)
+  [spectrogram_(SUBJECTID)_(CHANNELID).json](https://github.com/edeno/SpectraVis/wiki/spectrogram_%28SUBJECTID%29_%28CHANNELID%29.json)