Project: Udacity Data Wrangling with MongoDB
Author: Indranil Das
Date: 28.10.2015

Lesson 6
1.	All Lesson 6 problems are solved correctly.  – Completed on 26th October 2015.
2.	Codes are in Annex 2

Project Work
1	Map Area

1.1.1	Choose any area of the world from https://www.openstreetmap.org : Area chosen Winterthur, Switzerland
Reason: I choose thisplace as I have some idea about the place and it is German speaking city so expected to see some difference in english speaking cities. To take more challenges I choose this city.
1.1.2	 Downloaded a XML OSM dataset: The dataset size is 62.2 MB (65,250,792 bytes).
 
2	Process Dataset (Overview of data)

In order to asses the volume following statistics have been extracted…
{'bounds': 1,
<<total members>>
 'member': 30096, 'nd': 300545, '

<< total number of nodes>>

node': 286042, 'osm': 1,
 'relation': 1327, 

<<total number of tags>>
'tag': 236585,
<< total number of ways >>

 'way': 44455}

<< total number of Users>>
263









<< Top contributing user >>
                                                

[{u'_id': u'mdk',
  u'count': 256457}]]        














3	Problems found in the OpenStreet Map

1.	International Langugae’s special alphabet was not downloaded correctly 
Data conversion to umlaut highlighted in Yellow
		<tag k="ele" v="439"/>
		<tag k="name" v="Winterthur"/>
		<tag k="is_in" v="Bezirk Winterthur,ZÃ¼rich,Schweiz,Europe"/>
		<tag k="place" v="city"/>
		<tag k="name:de" v="Winterthur"/>
		<tag k="name:lt" v="VintertÅ«ras"/>
		<tag k="name:ru" v="Ð’Ð¸Ð½Ñ‚ÐµÑ€Ñ‚ÑƒÑ€"/>
		<tag k="name:sr" v="Ð’Ð¸Ð½Ñ‚ÐµÑ€Ñ‚ÑƒÑ€"/>

2.	Street Name
Street names are in German, so as per German language convention “Strasse” trnslation of Street is added in the end of street name without space. Like Ex: - Brühlgartenstrasse, Pflanzschulstrasse

However there are “-“ in between worrds.
Ex:- St.-Georgen-Strasse, Heinrich Bosshard-Strasse, Hermann-Götz-Strasse

Data Cleaning
In order to be consistent with German naming convention, I have removed all the “-“ and make street 
name together 
Output of the program
Heinrich-Bosshard-Strasse => HeinrichBosshardStrasse
Gottfried-Keller-Strasse => GottfriedKellerStrasse
Eduard-Steiner-Strasse => EduardSteinerStrasse
Theodor-Reuter-Weg => TheodorReuterWeg

3.	Name
Node “name” is avaiable for a node in various languages which could not be converted to the respective language during download of the data like
like … 'name:it',  'name:an'

4.	Miscellenious
Found same key with same lower csae and upper case  'fixme' and 'FIXME'
Found 'highway', 'highway_1'
Looks like all amenities are assigned properly as it loosk like only 1 Pizza fas food in the Wintrthur which seems to be data quality issue.
        
                                                
4	Additional Ideas

4.1	Contributers Statistics

1 user contributes almost 90% 
Users	number of times contributed	% of Contribution
mdk	512914	89.66%
Roman Fischer	17376	3.04%
Erdling1957	5658	0.99%
mjulius	4362	0.76%
Nzara	3560	0.62%
Silavon	3488	0.61%
boelkstoff	3458	0.60%
demi	2046	0.36%

Users contribution is highly skewed only one use contributes, so the quality of data can be drasticlly improved if more users contributes. First 5 users contributes 95%. 
Suggestion:  More usage will automatically raise the awareness of the quality of the data and attract many more users to contribute and maintain information.
Ideas to improve:
1.	I would propose cross-referencing – like matching or validating with car navigation (GPS) data. Further analysis needed to find out availability of car navigation data. This would resolve address and street issues. This needs to be taken up as whole for the city, more resources may be required but entire data can be cleaned at once.
2.	Encouraging user participation through incentives: owners of commercials like shop, restaurants, cinemas etc can be motivated to update the missing input this will give them better visibility to outside world. This would in turn add more confidence on OpenStreet map data.
3.	There could be possible to take project at school level to update this map restricted to school district, which would help to reconcile and enhance the quality by adding new items which are missing and correcting existing data.
However there will be always challenge to maintain the consistent changes across various teams or people involved. – Data Governance will be key.
These actions should be undertaken locally which means to correct Winterthur data we have to involve people live in or around Winterthur.
5	Additional Data Exploration
5.1	Type of Keys

Key analysis – Total 436 different types of keys. However there is no German character in Key.

{'alphaneumeric': 15,
 'lower': 179106,
 'lower_colon': 57148,
 'other': 315,
 'problemchars': 0,
 'upper': 1}

1.	Key has neumaric characters like - 
'fuel:octane_91'
 'fuel:octane_95'
 'fuel:octane_98'
2.	Country code has two versions
'is_in:country'
 'is_in:country_code'
 'is_in:iso_3166_2'
3.	There is key called “addr:housename” 



5.2	Types of Amenities
Few top amenities in Wintethur, more number of Parking indicates less public transport ?
[{u'_id': u'parking', u'count': 717},
 {u'_id': u'parking_entrance', u'count': 226},
 {u'_id': u'restaurant', u'count': 153},
 {u'_id': u'bench', u'count': 131},
 {u'_id': u'school', u'count': 102},
 {u'_id': u'bicycle_parking', u'count': 99},
 {u'_id': u'drinking_water', u'count': 89},


 




 
5.3	Type of Cuisines

Few top cuisines no prize for guessing regional food is top however Indian is on 3rd place after Italian cuisines.
{u'_id': u'regional', u'count': 22},
 {u'_id': u'pizza', u'count': 9},
 {u'_id': u'italian', u'count': 7},
 {u'_id': u'indian', u'count': 3},
 {u'_id': u'thai', u'count': 3},
 

5.4	Type of Religons

[{u'_id': u'christian', u'count': 58}, {u'_id': u'muslim', u'count': 2}]



 
6	Conclusion   
Found OpenStreet map is extremely powerful information and quite ready for enterprise usage. Some improvement of quality would dramatically enhance capabilities of it. I am sure it will happen in due course.
After this review of the data it’s obvious that the Winterthur area is incomplete, though I believe it has been well cleaned for the purposes of this exercise. 
Still few enhancements could be made to handle special characters etc. Overall quality of data can be further improved if the more contribution comes from other users, as we see it is one user who contributes almost 90%.  Some suggestions and ideas mentioned above  in chapter 4.1
Next Steps of this solution:
Currently with the  current set of codes we could load once or first time to MongoDB, now this can be further enhanced with capabilities to update the changes to MonogDB.












 
Annex 1
References

1.	MoongoDB - https://docs.mongodb.org/manual/reference/mongo-shell/
2.	PyMongo
3.	JSON - http://www.json.org/ 
4.	Regex
5.	https://www.udacity.com/wiki/ud032#!#installing-mongodb

1	Codes
Attached separately as iPython Notebook.
2	Converted into JSON format  structure and insert into MongoDB

While converting to JSON format few structures are created 
1.	Converted only “node” and “way”
2.	“CREATED” as array with 5 members [ "version", "changeset", "timestamp", "user", "uid"]
3.	Crated array “pos” with latitude and longitude
4.	Created array “address” with street name, post no, and housenumber
5.	Created nd_ref array
6.	There are “-“ in between words of street name. Which has been adjeûsted by removing  “-“
7.	Prepared in JSON format and inserted in MongoDB

3	Query  MongoDB Shell

I have created “OpenStreet” MongoDB and created a collection called “winterthur” and inserted 330444

documents. 
 Below is screenshot of query made through mongo.exe client on my desktop.
 


 
4	Query results from MongoDB

3.1	Query 1:  List of fast food amenities (#31) 
--few lines are shown---
Found amenities : {'amenity': 'fast_food'} 31
{u'_id': ObjectId('563e08806b205900c06b684c'),
 u'amenity': u'fast_food',
 u'created': {u'changeset': u'9366746',
              u'timestamp': u'2011-09-22T20:00:26Z',
              u'uid': u'290680',
              u'user': u'wheelmap_visitor',
              u'version': u'5'},
 u'cuisine': u'kebab',
 u'id': u'272321240',
 u'name': u'Kebab Treff',
 u'pos': [47.4995498, 8.7313714],
 u'type': u'node',
 u'visible': u'true'}
{u'_id': ObjectId('563e08806b205900c06b69ab'),
 u'amenity': u'fast_food',
 u'created': {u'changeset': u'19268258',
              u'timestamp': u'2013-12-04T09:21:36Z',
              u'uid': u'85231',
              u'user': u'L\xf6 T\xfcx!',
              u'version': u'5'},
 u'cuisine': u'kebab',
 u'id': u'282655574',
 u'name': u'Istanbul',
 u'pos': [47.4998692, 8.7318363],
 u'type': u'node',
 u'visible': u'true'}
{u'_id': ObjectId('563e08806b205900c06b69ac'),
 u'amenity': u'fast_food',
 u'created': {u'changeset': u'19280157',
              u'timestamp': u'2013-12-04T22:12:07Z',
              u'uid': u'85231',
              u'user': u'L\xf6 T\xfcx!',
              u'version': u'5'},
 u'cuisine': u'kebab',
 u'id': u'282655575',
 u'name': u'Pit Stop',
 u'pos': [47.4999189, 8.7320182],
 u'type': u'node',
 u'visible': u'true'}
{u'_id': ObjectId('563e08816b205900c06b74b6'),
 u'amenity': u'fast_food',
 u'created': {u'changeset': u'30341810',
              u'timestamp': u'2015-04-19T21:10:09Z',
              u'uid': u'178186',
              u'user': u'mdk',
              u'version': u'8'},
 u'cuisine': u'burger',
 u'id': u'353186982',
 u'name': u"McDonald's",
 u'pos': [47.4990848, 8.7244693],
 u'type': u'node',
 u'visible': u'true'}
{u'_id': ObjectId('563e08836b205900c06b88e4'),

1.4.1	Query 2:  How many types of cuisine available in fast food amenities (#31) 

Used pipeline funcation and aggregation
-result of the program-

[{u'_id': None, u'count': 12},
 {u'_id': u'kebab', u'count': 10},
 {u'_id': u'burger', u'count': 4},
 {u'_id': u'sandwich', u'count': 1},
 {u'_id': u'regional', u'count': 1},
 {u'_id': u'turkish', u'count': 1},
 {u'_id': u'egyptian', u'count': 1},
 {u'_id': u'pizza', u'count': 1}]





















