All data is stored in the file [`places.json`](https://github.com/donatuswolf/Berlin2049/blob/master/places.json)

`id`: the exact name of the photo file in [camelCase](https://en.wikipedia.org/wiki/Camel_case)
photo file needs to be at ./assets/photos in *jpg (600 x 400px)

`label`: the description of the audio which will be displayed on the photo

`link`: the link, which opens when double-clicking a dot

`size`: the size of a dot on a scale from 0 to 1

`x`: Latitude coordinate in a decimal number

`y`: Longitude coordinate in a decimal number

`type`: there are three types right now: `location`, `city`, `event`
types define the colors of the dots. the default should be `location`

mode: should the dot be on light mode or dark mode? the default should be light mode

author: Who created the element
[fist name] [last name]

***

Example:

    {
        "id": "tempelhof",
        "label": "Tempelhofer Wald",
        "googlemaps": "",
        "vol": 0.5,
        "db": 0.7,
        "x": 52.473362,
        "y": 13.403670,
        "type": "location",
        "time": "day",
        "author": "Donatus Wolf"
    }