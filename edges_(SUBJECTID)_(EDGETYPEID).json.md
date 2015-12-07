This `.json` file contains information about each edge for a given subject and edge statistic. An example of an edge statistic might be the correlation between two channels. Each edge file requires information about:
````json
[
	{
		"subjectID": "A",
		"source": "29",
		"target": "35",
		"data": [
			[0.10,0.23,0.50]
		]
	},
	{
		"subjectID": "A",
		"source": "29",
		"target": "38",
		"data": [
			[0.30,0.10,0.22]
		]
	}
]
````
			