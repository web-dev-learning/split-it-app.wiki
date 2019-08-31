```
const demoState = {
	trips: [
		{
			tripName: "Trip to New York",
			travellers: [{id: 1, name: "Lucas"}, {id: 2, name: "Mike"}, {id: 3, name: "Will"}, {id: 4, name: "Dustin"}],
			expenses: [
				{
					expnese: "Flights",
					whoPaid: {id: 1, name: "Lucas"},
					forWhom: [{id: 1, name: "Lucas"}, {id: 2, name: "Mike"}, {id: 3, name: "Will"}, {id: 4, name: "Dustin"}],
					howMuch: 150
				},
				{
					expnese: "Hotels",
					whoPaid: {id: 3, name: "Will"},
					forWhom: [{id: 1, name: "Lucas"}, {id: 2, name: "Mike"}, {id: 3, name: "Will"}, {id: 4, name: "Dustin"}],
					howMuch: 120
				}
			]
		},
		{
			tripName: "Trip to StarCourt mall",
			travellers: [
				{id: 1, name: "Lucas"},
				{id: 2, name: "Mike"},
				{id: 3, name: "Will"},
				{id: 4, name: "Dustin"},
				{id: 5, name: "Eleven"},
				{id: 6, name: "Max"}
			],
			expenses: [
				{
					expnese: "Movies",
					travellers: [
						{id: 1, name: "Lucas"},
						{id: 2, name: "Mike"},
						{id: 3, name: "Will"},
						{id: 4, name: "Dustin"},
						{id: 5, name: "Eleven"},
						{id: 6, name: "Max"}
					],
					whoPaid: {id: 1, name: "Lucas"},
					forWhom: [
						{id: 1, name: "Lucas"},
						{id: 2, name: "Mike"},
						{id: 3, name: "Will"},
						{id: 4, name: "Dustin"},
						{id: 5, name: "Eleven"},
						{id: 6, name: "Max"}
					],
					howMuch: 30
				},
				{
					expnese: "Popcorn",
					whoPaid: {id: 4, name: "Dustin"},
					forWhom: [{id: 3, name: "Will"}, {id: 4, name: "Dustin"}, {id: 5, name: "Eleven"}, {id: 6, name: "Max"}],
					howMuch: 5
				}
			]
		}
	]
};
```